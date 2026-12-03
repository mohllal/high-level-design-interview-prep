---
title: "Redis internals"
concepts:
  - in-memory-data-structures
  - single-threaded-event-loop
  - rdb-and-aof-persistence
  - sentinel-failover
  - hash-slot-cluster
  - redis-streams
  - eviction-policies
related:
  - 02-scalability-and-reliability/03-caching.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/10-leader-election.md
  - 08-deep-dives/05-kafka.md
---

# Redis internals

Redis is an in-memory data structure store used as a cache, message broker, and primary database for latency-sensitive workloads.

This document treats Redis as a **case study**, not a command reference.

The goal is to understand why the architecture is built around a single thread and an in-memory model, how durability and replication work on top of that foundation, how the cluster scales out, and which of those decisions transfer to other systems discussions.

## The problem Redis was built to solve

Memcached solved the read-heavy cache problem but stored only opaque byte strings. Every increment, list append, or set union required the application to read the value, change it in code, and write it back. That wastes round trips and introduces race conditions under concurrent writers.

Redis, created by Salvatore Sanfilippo in 2009, took a different premise: **the server should expose the data structures the application already uses**. A leaderboard stays a sorted set on the server, and an operation like "add score and return new rank" is a single atomic command, not a read-modify-write cycle.

The design constraints were:

- **Sub-millisecond latency** for all operations, with no disk I/O on the critical path
- **Rich data structures**: Not just get and set, but lists, sets, sorted sets, and hashes with atomic operations on them
- **Simple operational model**: A single process, no locks visible to the developer, and commands that queue behind each other
- **Optional durability**: Many workloads tolerate data loss on restart, and those that do not should be able to persist

## Core abstraction: the keyspace

Everything in Redis is a **key** (a string) mapping to a **typed value**. The type determines which commands apply. A string command on a hash returns a `WRONGTYPE` error.

Redis is a process-local dictionary. A standalone server has 16 logical databases by default (numbered 0 to 15, selected with `SELECT`), each a separate hash table in memory. Redis Cluster supports only database 0.

### Data structure types

| Type            | Internal representation                                      | Characteristic operations                             |
| --------------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| **String**      | Simple dynamic string (SDS), integer encoding for small ints | GET, SET, INCR, DECR, APPEND                          |
| **Hash**        | Listpack (small), then hash table                            | HGET, HSET, HMGET, HINCRBY, HGETALL                   |
| **List**        | Listpack (small), then quicklist (linked list of listpacks)  | LPUSH, RPUSH, LPOP, RPOP, LRANGE, LLEN                |
| **Set**         | Intset (all integers) or listpack (small), then hash table   | SADD, SMEMBERS, SINTERSTORE, SUNIONSTORE, SRANDMEMBER |
| **Sorted set**  | Listpack (small), then skip list plus hash table             | ZADD, ZRANK, ZRANGE, ZRANGEBYSCORE, ZINCRBY           |
| **Stream**      | Radix tree of listpacks                                      | XADD, XREAD, XREADGROUP, XACK, XLEN                   |
| **HyperLogLog** | Sparse or dense register array, at most 12 KB                | PFADD, PFCOUNT (approximate cardinality)              |
| **Bitmap**      | String with bit-level operations                             | SETBIT, GETBIT, BITCOUNT, BITOP                       |
| **Geospatial**  | Sorted set with geohash-encoded scores                       | GEOADD, GEODIST, GEOSEARCH                            |

The compact encodings (listpack, which replaced ziplist in Redis 7, and intset) save memory when a structure is small. Redis converts to the full representation automatically when thresholds such as `hash-max-listpack-entries` are crossed.

**The sorted set deserves attention**: each member maps to a floating-point score. Members are stored in a skip list (O(log N) rank, range, and score queries) and in a hash table (O(1) score lookup). This dual structure is what makes it suitable for leaderboards, priority queues, rate limiting windows, and range-by-score access at the same time.

## The single-threaded execution model

Redis executes **all client commands on a single thread**. There are no locks on data structures and no mutex contention between commands. Each command runs to completion before the next one starts, which is the atomicity guarantee without transactions.

```mermaid
graph LR
    C1[Client 1] --> Q[Event loop<br/>epoll / kqueue]
    C2[Client 2] --> Q
    C3[Client 3] --> Q
    Q --> Exec[Command executor<br/>single thread]
    Exec --> DS[In-memory data structures]
```

The event loop uses I/O multiplexing (`epoll` on Linux, `kqueue` on macOS) to handle thousands of concurrent connections without a thread per connection. The command thread never blocks on disk I/O, which is why the model works. Slow work such as fsync and freeing large values runs on background threads.

Since Redis 6.0, optional **I/O threads** can handle socket reads and writes in parallel (they are off by default), while command execution stays single-threaded. This raises the network throughput ceiling without introducing per-command concurrency.

**What this means in practice:**

- O(N) commands (`KEYS *`, `SMEMBERS` on a large set, `LRANGE 0 -1`) block the entire server for their duration. Do not run them against large keyspaces in production. Use `SCAN` (cursor-based iteration) instead.
- Long-running Lua scripts block the server, so scripts must be short and bounded.
- One CPU core is the throughput ceiling for a standalone instance. At very high throughput, horizontal sharding (Cluster) is the answer.

**Elsewhere:** this is the same reactor pattern as Node.js and each nginx worker process. The alternative, a thread per connection with locking, is what most relational databases use. Redis chose the simpler model and relied on the data being in memory to make it fast enough.

## Persistence

Redis is in-memory but offers two durability mechanisms, which can be combined.

### RDB snapshots

An RDB file is a point-in-time snapshot of the entire dataset in a compact binary format (`dump.rdb`).

The key mechanism: `BGSAVE` forks a child process. The child writes the in-memory state to disk while the parent keeps serving commands. Copy-on-write makes the fork cheap at first, because parent and child share physical memory pages. Every page the parent modifies during the snapshot gets copied, so a write-heavy instance can need far more memory while a snapshot runs.

```plaintext
Parent process (serving commands)
  |
  |-- fork() ---> Child process (writing RDB to disk)
  |                 shares memory pages, copied only when the parent writes
  |
continues accepting commands
```

Snapshots are triggered by save rules (for example, every 60 seconds if at least 10,000 keys changed). Writes made since the last snapshot are lost on a crash, so **the RPO equals the snapshot interval**.

RDB is fast to restore on startup (one file read) and compact on disk. It is the right choice for backups and when a few minutes of data loss is acceptable.

### AOF (append-only file)

Every write command is appended to a log. On restart, Redis replays the log to rebuild the dataset. Since Redis 7 the AOF is a directory of files (a base file plus incremental files) rather than one `appendonly.aof`.

Three fsync policies:

- `always`: fsync after every write. Most durable, and slowest.
- `everysec` (the default): fsync once per second. A crash loses about the last second of writes. The usual trade-off.
- `no`: let the operating system decide when to flush. Fastest, least durable.

The log grows without bound, so Redis periodically **rewrites** it (automatically, or with `BGREWRITEAOF`). A forked child writes a compact base representing only the current state, and new writes go to a fresh incremental file.

### RDB and AOF together

Both can be enabled at once. On startup, Redis loads the AOF when it is enabled, because it is the more complete record. With `aof-use-rdb-preamble` (on by default), the rewritten AOF base is stored in RDB format, so it loads as fast as a snapshot, and only the commands after it are replayed. Running both is a common production setup.

**Elsewhere:** this is the same trade-off as a write-ahead log plus checkpoints in Postgres. The command log gives fine-grained durability, and the snapshot gives a fast restart. Redis makes the choice explicit and configurable.

## Replication

Redis replication is **asynchronous and single-leader** (primary and replicas). The primary accepts writes and streams its command stream to the replicas. The general model is covered in [database replication](../04-distributed-systems/02-database-replication.md).

```mermaid
graph LR
    P[Primary] -->|async command stream| R1[Replica 1]
    P -->|async command stream| R2[Replica 2]
    R1 -->|reads OK| Client1[Client]
    R2 -->|reads OK| Client2[Client]
```

A replica connects with `PSYNC`, sending the replication ID and offset it last saw. If the primary still has those bytes in its **replication backlog** (a fixed-size circular buffer of recent writes), it sends only what the replica missed. This is a **partial resync**.

If the replica is too far behind, or is new, the primary does a **full resync**: it produces an RDB snapshot, sends it, and then streams the writes that arrived while the snapshot was being produced.

Replication is asynchronous, so the primary acknowledges a write before any replica has it. Replicas can lag, and promoting a replica after a primary crash can lose the most recent acknowledged writes.

`WAIT numreplicas timeout` blocks the client until that many replicas have acknowledged its earlier writes. It reduces the loss window, but it does not make Redis strongly consistent: a failover can still promote a replica that did not receive the write.

**Elsewhere:** this is the same model as Postgres streaming replication without synchronous standbys, with the same trade-off of lower write latency against possible loss on failover.

## Sentinel: high availability without cluster

Redis Sentinel is a separate process, run alongside Redis, that monitors a primary and its replicas and performs automatic failover.

```mermaid
graph TD
    S1[Sentinel 1] --- S2[Sentinel 2]
    S2 --- S3[Sentinel 3]
    S1 --- S3
    S1 --> P[Primary]
    S1 --> R1[Replica 1]
    S2 --> P
    S3 --> P
    Client --> S1
    Client -->|on failover: new primary addr| R1
```

Each Sentinel pings the primary. When a Sentinel stops getting replies, it marks the primary as subjectively down. Once the configured **quorum** of Sentinels agree, the primary is objectively down. A failover then also needs a **majority** of all Sentinels to elect one Sentinel as leader, and the leader promotes the best replica (by priority, then replication offset).

Clients do not hard-code the primary address. They ask a Sentinel for it (`SENTINEL get-master-addr-by-name`) and reconnect when Sentinel announces a switch.

**Sentinel is not a proxy**: clients must use Sentinel-aware connection logic, which most Redis client libraries provide. A failover requires clients to reconnect.

The minimum sensible deployment is three Sentinels in separate failure domains, plus a primary and at least one replica. With only two Sentinels, losing one leaves no majority, so no failover can happen.

## Redis Cluster: horizontal sharding

A single Redis primary is bounded by one machine's memory and one CPU core. Redis Cluster shards data across several primaries, each owning a subset of the **16,384 hash slots**.

Each key maps to a slot with `CRC16(key) mod 16384`, and each primary owns ranges of slots. A request sent to the wrong node gets a `MOVED` redirect naming the right one, and cluster-aware clients cache the slot map so most requests go straight to the owner.

```mermaid
graph LR
    K["Key: user:1001"] --> H["slot = CRC16('user:1001') mod 16384"]
    H --> N1["Node A<br/>slots 0-5460"]
    H --> N2["Node B<br/>slots 5461-10922"]
    H --> N3["Node C<br/>slots 10923-16383"]
```

**Hash tags**: when a key contains `{...}`, only the part inside the braces is hashed. `{user:1001}:profile` and `{user:1001}:orders` land in the same slot. This is how multi-key commands, transactions, and Lua scripts can touch several keys in a cluster.

A cluster needs at least three primaries. Each primary usually has a replica for failover, so the common minimum is six nodes. Nodes share membership and failure information over a gossip-based cluster bus.

**Cross-slot limitations**: commands that touch keys in different slots (`MSET`, `SUNIONSTORE`, a transaction over unrelated keys) fail with a `CROSSSLOT` error. Related keys must share a hash tag, or the application must split the work.

**Resharding**: when slots move between nodes, clients get `ASK` redirects for keys in a slot that is mid-migration, and `MOVED` once the move is complete.

**Elsewhere:** this is a fixed number of virtual slots mapped to nodes, close in spirit to virtual nodes in [consistent hashing](../04-distributed-systems/01-hashing.md#consistent-hashing). The difference is a fixed slot count and client-side routing instead of a transparent request router.

## Pub/Sub

Redis Pub/Sub is a fire-and-forget message bus.

- **Publishers** send messages to named channels (`PUBLISH channel message`).
- **Subscribers** listen on channels (`SUBSCRIBE channel`) and receive messages in real time.
- **Pattern subscriptions** (`PSUBSCRIBE news.*`) match channels by glob.

Messages are not stored. If no subscriber is listening when a message is published, it is gone. A subscriber that disconnects misses everything sent while it was away.

Pub/Sub fits lightweight fan-out where loss is acceptable: presence updates, live dashboards, cache invalidation signals. It does not fit durable event delivery. Use Streams for that.

**Elsewhere:** compared with a real message broker, Pub/Sub has no retention, no acknowledgements, and no replay. See [messaging patterns](../05-messaging-and-processing/01-messaging-patterns.md).

## Redis Streams

Streams are Redis's persistent, append-only log, a lightweight alternative to Kafka for smaller-scale event processing.

```plaintext
Stream: events
  1696000000001-0  {type: "click", user: "u1", page: "/home"}
  1696000000002-0  {type: "purchase", user: "u2", item: "i99"}
  1696000000003-0  {type: "click", user: "u1", page: "/cart"}
```

Each entry has an ID (a millisecond timestamp and a sequence number) and a set of field-value pairs. Entries are appended at the end and keep their order.

**Consumer groups** add Kafka-style fan-out and at-least-once delivery:

- Several consumer groups can read the same stream independently.
- Within a group, each entry is delivered to one consumer.
- Consumers acknowledge entries with `XACK`. Delivered but unacknowledged entries are tracked in the group's **pending entries list (PEL)**.
- If a consumer dies, another can take over its pending entries with `XCLAIM`, or `XAUTOCLAIM` to claim entries idle longer than a threshold.

Streams can be capped with `MAXLEN` or `MINID` when adding entries, which plays the role of retention. Unlike Kafka, a stream lives in memory (persisted through RDB or AOF), and one stream key lives on one node, so it is bounded by that node's memory.

**Elsewhere:** Streams are much simpler to operate than Kafka, and much less scalable. Kafka partitions a topic across many brokers and keeps data on disk for days or weeks. Streams fit when Kafka is operational overkill. See [Kafka internals](./05-kafka.md).

## Expiry and eviction

### Key expiry

Any key can have a **TTL**, set with `EXPIRE` (seconds), `PEXPIRE` (milliseconds), or at write time with `SET key value EX seconds`. Expired keys are removed in two ways: lazily, when a client touches them, and actively, by a background cycle that samples keys with a TTL and deletes the expired ones.

### Eviction policies

When memory reaches `maxmemory`, Redis either refuses writes or evicts keys, according to `maxmemory-policy`:

| Policy            | What it evicts                                   |
| ----------------- | ------------------------------------------------ |
| `noeviction`      | Nothing. Writes return an error (the default)    |
| `allkeys-lru`     | Least recently used key, among all keys          |
| `allkeys-lfu`     | Least frequently used key, among all keys        |
| `allkeys-random`  | A random key, among all keys                     |
| `volatile-lru`    | Least recently used key, among keys with a TTL   |
| `volatile-lfu`    | Least frequently used key, among keys with a TTL |
| `volatile-random` | A random key, among keys with a TTL              |
| `volatile-ttl`    | The key with the shortest remaining TTL          |

LRU and LFU are approximations: Redis samples a few keys and evicts the best candidate, rather than tracking a perfect ordering.

For a pure cache, where every key is expendable, `allkeys-lru` or `allkeys-lfu` is the usual choice. When the same instance also holds keys that must never be evicted, a `volatile-*` policy evicts only keys that have a TTL.

LFU (available since Redis 4.0) suits skewed access better than LRU. It keeps a key read thousands of times over a key read once a moment ago. Cache design in general is covered in [caching](../02-scalability-and-reliability/03-caching.md).

## Transactions and atomic operations

### MULTI and EXEC

`MULTI` starts a transaction. The commands that follow are queued by the server instead of executed, and each returns `QUEUED`. `EXEC` then runs the whole queue in one go, with no other client's commands in between.

Important limitations:

- A command with an error detected while queuing (for example a syntax error) makes `EXEC` refuse the whole transaction.
- A command that fails at execution time (for example a wrong-type error) does not roll anything back. The other commands still run.
- `DISCARD` drops the queued transaction.

### WATCH: optimistic locking

`WATCH key [key ...]` before `MULTI` turns the transaction into a check-and-set. If another client modifies a watched key before `EXEC`, the transaction is not run and `EXEC` returns a null reply. The client then retries.

```plaintext
WATCH balance
val = GET balance
MULTI
  SET balance (val - 100)
EXEC        (null reply if balance changed since WATCH)
```

This is Redis's form of optimistic compare-and-swap.

### Lua scripting

Lua scripts run atomically on the server (`EVAL script numkeys key [key ...]`). A script can read and write several keys, branch on what it reads, and return a computed value, all as one atomic step. Scripts beat `MULTI`/`EXEC` when the logic depends on a value read inside the transaction, and they save round trips.

A running script blocks the server like any other command, so keep scripts short. In a cluster, all keys a script touches must be in the same slot.

## Common patterns

### Distributed lock (Redlock)

The single-instance lock is `SET key token NX PX milliseconds`:

- `NX`: set only if the key does not exist, so only one client gets the lock
- `PX`: an expiry, so the lock is released if the holder crashes

Release it with a Lua script that deletes the key only if it still holds your token, so you never release a lock that expired and was taken by someone else.

The **Redlock** algorithm extends this to N independent Redis primaries (typically five). The client tries to take the lock on all of them, and holds it only if it got a majority within a time well below the lock's TTL.

Redlock is controversial. Its safety depends on timing assumptions (bounded clock drift, bounded pauses), and a client paused by garbage collection can wake up still believing it holds an expired lock. It also provides no fencing token. For locks where correctness matters, use a consensus-based service (etcd, ZooKeeper) and fencing tokens, as covered in [leader election](../04-distributed-systems/10-leader-election.md).

### Rate limiting

A sorted set gives a sliding window log:

```plaintext
ZREMRANGEBYSCORE user:1001:requests -inf (now_ms - window_ms)
count = ZCARD user:1001:requests
if count >= limit: reject
ZADD user:1001:requests now_ms request_id
EXPIRE user:1001:requests window_seconds
```

Each allowed request is a member scored by its timestamp. Old members are trimmed, and the remaining count is the number of requests in the window. Run the steps as one Lua script so two concurrent requests cannot both see room. See [rate limiting](../02-scalability-and-reliability/07-rate-limiting.md) for the other algorithms.

### Leaderboard

A sorted set maps user IDs to scores. `ZADD leaderboard score user_id` adds or updates a score in O(log N). `ZREVRANK leaderboard user_id` returns a rank in O(log N). `ZRANGE leaderboard 0 9 REV WITHSCORES` returns the top 10 in O(log N + 10).

### Session store

A hash holds a session's fields (`HSET session:abc123 user_id 42 role admin`), and the key's TTL (`EXPIRE session:abc123 3600`) handles expiry. This is the standard way to share sessions across stateless application servers.

## Pattern catalog

| Capability              | Redis mechanism                                    | Equivalent elsewhere                               |
| ----------------------- | -------------------------------------------------- | -------------------------------------------------- |
| Primary storage         | In-memory hash table per database                  | Memcached (strings only), DynamoDB (disk-backed)   |
| Persistence             | RDB snapshots plus AOF command log                 | Postgres WAL plus checkpoints                      |
| Durability trade-off    | AOF everysec (about 1s RPO), always (near 0 RPO)   | Postgres synchronous_commit, Kafka acks=all        |
| Concurrency model       | Single-threaded command loop, optional I/O threads | Node.js event loop, nginx workers                  |
| Replication             | Async single leader with a replication backlog     | Postgres streaming replication                     |
| Failover                | Sentinel (quorum to detect, majority to fail over) | Patroni for Postgres, Kafka controller election    |
| Sharding                | 16,384 hash slots, gossip cluster bus              | Virtual nodes in Cassandra, partitions in DynamoDB |
| Pub/Sub                 | Channels, fire-and-forget                          | SNS topics without durable subscribers             |
| Durable messaging       | Streams with consumer groups and a PEL             | Kafka partitions, SQS queues                       |
| Atomic check-and-set    | WATCH plus MULTI/EXEC, or a Lua script             | DynamoDB ConditionExpression, Cassandra LWT        |
| Approximate counting    | HyperLogLog (12 KB, 0.81% standard error)          | HyperLogLog in analytics engines                   |
| Eviction under pressure | LRU, LFU, random, or TTL policies at maxmemory     | Memcached LRU eviction                             |

## What this case study is not

- Not a durable primary store without deliberate configuration. Out of the box, persistence is periodic RDB snapshots, so a crash loses everything since the last one. Even with AOF `everysec`, about the last second of writes is lost.
- Not strongly consistent. Replication is asynchronous in every mode, so a failover can lose acknowledged writes.
- Not a large-scale streaming platform. A stream is bounded by one node's memory. For high-volume events with long retention and replay, use Kafka.
- Not a relational engine. Core Redis has no secondary indexes, joins, or schema constraints.
- Not a consensus-based lock service. Redlock depends on timing assumptions and has no fencing tokens.
- Not scalable within a single key. A huge sorted set or a hot key is bounded by one shard's memory and CPU, because Cluster shards by key.

## Interview talking points

- Redis is an **in-memory data structure server**, not just a cache. Sorted sets, streams, and HyperLogLog are what make it useful beyond get and set.
- The **single-threaded command loop** is the atomicity guarantee. Every command runs to completion, so O(N) commands block everything. Use `SCAN`, not `KEYS *`.
- **Persistence is a spectrum**: none (pure cache), RDB snapshots (RPO is the snapshot interval), AOF everysec (about one second), AOF always (near zero, slow).
- **Replication is asynchronous**. A primary crash before replicas catch up loses those writes, and `WAIT` narrows the window without closing it.
- **Sentinel is high availability for one shard**: a quorum to detect failure, a majority to fail over, and clients that reconnect. It does not shard data.
- **Cluster shards keys into 16,384 slots** with `CRC16(key) mod 16384`. Multi-key operations need keys in one slot, which is what hash tags are for.
- **Pub/Sub is not a queue**: no storage, no acknowledgements, no replay. Use Streams when messages must survive.
- For locks, name the caveat: `SET NX PX` is fine for efficiency locks, but Redlock's safety depends on timing. Use a consensus service with fencing tokens when correctness matters.
- Redis does not offer strong consistency in any mode, so state the loss window your design accepts.

## Reference materials

- [Redis persistence (official docs)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Redis persistence demystified (antirez)](http://oldblog.antirez.com/post/redis-persistence-demystified.html)
- [How to do distributed locking (Martin Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
