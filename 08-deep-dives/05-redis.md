---
title: "Redis internals"
concepts:
  - in-memory-data-structures
  - single-threaded-event-loop
  - rdb-aof-persistence
  - leader-follower-replication
  - sentinel-failover
  - hash-slots-cluster
  - pub-sub
  - redis-streams
  - expiry-eviction
  - distributed-lock
  - lua-scripting
related:
  - 02-scalability-and-reliability/05-caching.md
  - 04-distributed-systems/01-hashing.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/05-cap-and-pacelc-theorems.md
  - 05-messaging-and-processing/01-messaging-patterns.md
  - 02-scalability-and-reliability/09-rate-limiting.md
  - 08-deep-dives/04-cassandra.md
---

# Redis internals

Redis is an in-memory data structure store used as a cache, message broker, and primary database for latency-sensitive workloads.

This document treats Redis as a **case study**, not a command reference.

The goal is to understand why the architecture is built around a single thread and an in-memory model, how durability and replication work on top of that foundation, how the cluster scales out, and which of those decisions transfer to other systems discussions.

## The problem Redis was built to solve

Memcached solved the read-heavy cache problem but stored only opaque byte strings. Every increment, list append, or set union required the application to read the value, mutate it in code, and write it back — wasting round trips and introducing race conditions under concurrent writers.

Salvatore Sanfilippo's insight (2009): **the cache tier should expose the data structures the application already uses**, so a leaderboard stays a sorted set on the server and an operation like "add score and return new rank" is a single atomic command, not a read-modify-write cycle.

The design constraints were:

- **Sub-millisecond latency** for all operations — no disk I/O on the critical path
- **Rich data structures** — not just get/set, but lists, sets, sorted sets, hashes with atomic operations on them
- **Simple operational model** — a single process, no locks visible to the developer, commands queue behind each other
- **Optional durability** — many workloads tolerate data loss on restart; those that do not should be able to persist

## Core abstraction: the keyspace

Everything in Redis is a **key** (a string) mapping to a **typed value**. The type determines which commands apply. The same GET/SET interface does not work on a Hash; using the wrong command type returns an error.

Redis is a process-local dictionary. Every database (numbered 0-15 by default, selectable with `SELECT`) is a separate hash table in memory.

### Data structure types

| Type            | Internal representation                                   | Characteristic operations                            |
| --------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| **String**      | Simple dynamic string (SDS); int encoding for small ints  | GET/SET, INCR/DECR, APPEND, GETSET                   |
| **Hash**        | Listpack (small) → hash table                             | HGET/HSET, HMGET, HINCRBY, HGETALL                   |
| **List**        | Listpack (small) → quicklist (chunked doubly-linked list) | LPUSH/RPUSH, LPOP/RPOP, LRANGE, LLEN                 |
| **Set**         | Listpack (small) → hash table                             | SADD/SMEMBERS, SINTERSTORE, SUNIONSTORE, SRANDMEMBER |
| **Sorted Set**  | Listpack (small) → skip list + hash table                 | ZADD, ZRANK, ZRANGE, ZRANGEBYSCORE, ZINCRBY          |
| **Stream**      | Radix tree of listpacks                                   | XADD, XREAD, XREADGROUP, XACK, XLEN                  |
| **HyperLogLog** | Sparse or dense byte array                                | PFADD, PFCOUNT (approximate cardinality)             |
| **Bitmap**      | String with bit-level operations                          | SETBIT, GETBIT, BITCOUNT, BITOP                      |
| **Geospatial**  | Sorted set with Geohash-encoded scores                    | GEOADD, GEODIST, GEORADIUS                           |

The small-object representations (listpack) reduce memory overhead when a structure has few elements. Redis automatically upgrades to the full representation when thresholds are crossed (`hash-max-listpack-entries`, etc.).

**The sorted set deserves attention**: each member maps to a floating-point score. Members are stored in a skip list (O(log N) rank, range, and score queries) and in a hash table (O(1) score lookup). This dual structure is what makes it suitable for leaderboards, priority queues, rate limiting windows, and range-by-score access patterns simultaneously.

## The single-threaded execution model

Redis processes **all client commands in a single thread**. There are no locks on data structures, no mutex contention, and no context-switch overhead between commands. Each command executes to completion before the next one starts — this is the atomicity guarantee without transactions.

```mermaid
graph LR
    C1[Client 1] --> Q[Event loop<br/>epoll / kqueue]
    C2[Client 2] --> Q
    C3[Client 3] --> Q
    Q --> Exec[Command executor<br/>single thread]
    Exec --> DS[In-memory data structures]
```

The event loop uses I/O multiplexing (`epoll` on Linux, `kqueue` on macOS) to handle thousands of concurrent connections without a thread per connection. The thread is never blocked waiting for disk I/O on the command path — that is why the model works.

Since Redis 6.0, **I/O threads** handle reading from sockets and writing responses in parallel, while command execution itself remains single-threaded. This addresses the network bandwidth ceiling without introducing per-command concurrency.

**What this means in practice:**

- O(N) commands (`KEYS *`, `SMEMBERS` on a large set, `LRANGE 0 -1`) block the entire server for their duration. Never run them in production against large keyspaces; use `SCAN` (cursor-based iteration) instead.
- Long-running Lua scripts block the server. Scripts must be bounded and fast.
- A single CPU core is the throughput ceiling for a standalone instance. At very high throughput, horizontal sharding (Cluster) is the answer.

**Elsewhere:** this is the same reactor pattern as Node.js, nginx's worker processes, and Nginx. The alternative — thread-per-connection with locking — is what most relational databases use. Redis chose the simpler model and relied on the data being in memory to make it fast enough.

## Persistence

Redis is in-memory but offers two durability mechanisms, combinable:

### RDB (Redis Database) snapshots

A point-in-time snapshot of the entire dataset, written to a compact binary file (`dump.rdb`).

The key mechanism: `BGSAVE` forks a child process. The child serializes the in-memory state to disk while the parent continues serving commands. Linux copy-on-write means the fork is cheap — the child and parent share physical memory pages until the parent writes to them.

```plaintext
Parent process (serving commands)
  |
  |-- fork() ───→ Child process (writing RDB to disk)
  |                   no locks, copy-on-write
  |
continues accepting commands
```

Trade-off: snapshots happen at configured intervals (e.g., every 60 seconds if 1000 keys changed). Between snapshots, data written since the last snapshot is lost on a crash — **RPO equals the snapshot interval**.

RDB is fast to restore on startup (a single file read) and compact on disk. It is the right choice for backups and when a few minutes of data loss is acceptable.

### AOF (Append-Only File)

Every write command is appended to a log file (`appendonly.aof`). On restart, Redis replays the log to reconstruct state.

Three fsync policies:

- `always`: fsync after every command. Durable, slow (one disk write per command).
- `everysec` (default): fsync once per second. At most 1 second of data loss. Best trade-off for most workloads.
- `no`: let the OS decide when to flush. Fastest, least durable.

AOF files grow without bound. **AOF rewrite** (triggered by `BGREWRITEAOF` or automatically) forks a child process to produce a compact AOF representing only the current state — equivalent to replaying the full history but compressed into the minimal set of SET commands.

### RDB + AOF hybrid

Both can be enabled together. On startup, Redis uses the AOF (more complete) for recovery. RDB provides faster startup when the AOF is large. The hybrid mode writes an RDB snapshot at the start of the AOF rewrite, then appends subsequent commands — a good default for production.

**Elsewhere:** this is the same durability trade-off as Postgres WAL vs. checkpoints, or Kafka's log segments. The commit log (AOF) provides fine-grained durability; the snapshot (RDB) provides fast startup. Redis just makes the choice explicit and configurable.

## Replication

Redis replication is **asynchronous, leader-follower** (called primary-replica in modern Redis). The primary accepts writes; replicas replicate the primary's command stream.

```mermaid
graph LR
    P[Primary] -->|async command stream| R1[Replica 1]
    P -->|async command stream| R2[Replica 2]
    R1 -->|reads OK| Client1[Client]
    R2 -->|reads OK| Client2[Client]
```

Initial sync: when a replica connects, the primary runs `BGSAVE` and sends the RDB snapshot to the replica, then streams buffered commands from a **replication backlog** (a fixed-size circular buffer). After the initial sync, the replica receives a continuous stream of commands.

**Partial resync**: if a replica disconnects briefly and reconnects, Redis uses the replication backlog to send only the commands missed. If the missed commands have scrolled out of the backlog, a full resync is required.

Replication is **asynchronous**: the primary does not wait for replicas to confirm writes before acknowledging the client. This means replicas may lag, and promoting a replica after a primary crash can lose the most recent writes.

`WAIT N TIMEOUT` forces synchronous replication to N replicas before returning, trading latency for durability. It is not used in the default path.

**Elsewhere:** this is the same async leader-follower model as Postgres streaming replication without synchronous_commit. The trade-off — lower write latency vs. potential data loss on failover — is identical.

## Sentinel: high availability without cluster

Redis Sentinel is a separate process (run alongside Redis) that monitors primaries and replicas, and performs automatic failover.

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

When Sentinels detect the primary is down (through periodic `PING` and timeout), a quorum of Sentinels (at least `quorum` configured instances) must agree before initiating failover. One Sentinel is elected leader and promotes the most up-to-date replica to primary.

Clients do not connect directly to the Redis primary address. They connect to Sentinel and ask for the current primary (`SENTINEL get-master-addr-by-name`). After failover, Sentinel notifies clients to reconnect to the new primary.

**Sentinel is not a data proxy**: every client must implement Sentinel-aware connection logic (most Redis client libraries do this). A failover requires client reconnection.

Minimum deployment: 3 Sentinel instances in separate failure domains (AZs), plus 1 primary and at least 1 replica. With 2 Sentinels, the quorum cannot be met when one Sentinel is down.

## Redis Cluster: horizontal sharding

A single Redis primary is bounded by one machine's memory and one CPU core's throughput. Redis Cluster shards data across multiple primary nodes, each responsible for a subset of the **16,384 hash slots**.

Slot assignment: `CRC16(key) % 16384`. Each node owns a range of slots. A write to a key on the wrong node gets a `MOVED` redirect to the correct node.

```mermaid
graph LR
    K["Key: user:1001"] --> H["CRC16('user:1001') % 16384 = slot 7638"]
    H --> N2["Node B<br/>slots 5461-10922"]
```

**Hash tags**: `{user:1001}:profile` and `{user:1001}:orders` both hash on `user:1001` (the content inside `{}`), landing on the same slot. This is how multi-key operations (MGET, pipelines, Lua scripts) can be guaranteed to target one node.

Each primary has one or more replicas for HA. With RF=2 (one primary, one replica), the minimum Cluster is 6 nodes (3 primaries + 3 replicas). Cluster uses gossip for membership and health.

**Cross-slot limitations**: commands touching multiple keys across different slots (`MSET`, `SUNIONSTORE`, transactions with keys on different nodes) return a `CROSSSLOT` error. The application must co-locate related keys using hash tags or perform multi-key operations client-side.

**Resharding**: as nodes are added or removed, slots migrate between nodes. Clients receive `ASK` redirects during migration (slot is moving) vs. `MOVED` for completed moves.

**Elsewhere:** this is consistent hashing over a fixed 16,384-slot space, similar in spirit to DynamoDB's consistent hashing and Cassandra's vnodes, but with a fixed slot count and explicit client-side routing rather than a transparent request router.

## Pub/Sub

Redis Pub/Sub is a simple fire-and-forget message bus built into the keyspace.

- **Publishers** send messages to named channels (`PUBLISH channel message`).
- **Subscribers** listen on channels (`SUBSCRIBE channel`) and receive messages in real time.
- **Pattern subscriptions** (`PSUBSCRIBE h?llo`) match channels by glob.

Messages are not persisted. If no subscriber is listening when a message is published, the message is lost. Subscribers that disconnect miss all messages sent while they were offline.

Pub/Sub is appropriate for lightweight fan-out where message loss is acceptable (presence notifications, live dashboards, invalidation signals). It is **not** appropriate for durable event delivery — use Streams for that.

**Elsewhere:** this is a weaker version of a message queue. Kafka retains messages on disk with consumer offsets. SQS durably queues messages until acked. Redis Pub/Sub is stateless and ephemeral.

## Redis Streams

Streams are Redis's durable, append-only log — a lightweight alternative to Kafka for smaller-scale event processing.

```plaintext
Stream: events
  1696000000001-0  {type: "click", user: "u1", page: "/home"}
  1696000000002-0  {type: "purchase", user: "u2", item: "i99"}
  1696000000003-0  {type: "click", user: "u1", page: "/cart"}
```

Each entry has an auto-generated ID (millisecond timestamp + sequence number) and a set of field-value pairs. Entries are immutable; the stream only appends.

**Consumer groups** bring Kafka-style fan-out and at-least-once delivery:

- Multiple consumer groups can independently read the same stream.
- Within a group, each message is delivered to exactly one consumer.
- Consumers explicitly acknowledge messages (`XACK`). Unacked messages are tracked in the **pending entries list (PEL)**.
- If a consumer fails, another can claim its pending messages (`XCLAIM`).

Streams support `MAXLEN` to cap size (like Kafka's retention by count or size). Unlike Kafka, Redis Streams are stored in memory and optionally persisted via AOF/RDB; a single stream cannot exceed one node's memory.

**Elsewhere:** Redis Streams are operationally simpler than Kafka but far less scalable. Kafka partitions across a cluster, persists to disk with configurable retention, and handles millions of events per second per topic. Streams are the right choice when Kafka is operational overkill and event durability within a single Redis instance is sufficient. See [Kafka internals](./01-kafka.md).

## Expiry and eviction

### Key expiry

Every key can have a **TTL** (time-to-live), set with `EXPIRE` (seconds), `PEXPIRE` (milliseconds), or at write time with `SET key value EX seconds`. Expired keys are removed lazily (on next access) and actively (a background task periodically samples and removes expired keys from random buckets).

### Eviction policies

When memory reaches `maxmemory`, Redis must either refuse new writes or evict existing keys. The policy is configurable:

| Policy           | What it evicts                                    |
| ---------------- | ------------------------------------------------- |
| `noeviction`     | Returns error; no keys removed (default)          |
| `allkeys-lru`    | Least recently used key across all keys           |
| `allkeys-lfu`    | Least frequently used key across all keys         |
| `volatile-lru`   | LRU among keys with a TTL set                     |
| `volatile-lfu`   | LFU among keys with a TTL set                     |
| `volatile-ttl`   | Evicts keys with the shortest remaining TTL first |
| `allkeys-random` | Random key across all keys                        |

For a pure cache (every key is expendable), `allkeys-lru` or `allkeys-lfu` is standard. For a cache-aside store where some keys must persist, `volatile-lru` evicts only keys that were given a TTL, leaving the rest untouched.

LFU (Least Frequently Used, available since Redis 4.0) is better than LRU for workloads with skewed access patterns — it distinguishes a key accessed 10,000 times from one accessed once recently.

## Transactions and atomic operations

### MULTI/EXEC

`MULTI` opens a transaction block; subsequent commands are queued. `EXEC` sends all queued commands to the server atomically. No other client's commands interleave.

Important limitations:

- Commands are queued without execution, so responses inside the block are always `QUEUED`.
- If a command fails at runtime (e.g., wrong type), other commands in the transaction still execute — there is no rollback.
- `DISCARD` aborts the queued transaction.

### WATCH: optimistic locking

`WATCH key [key ...]` monitors keys before a `MULTI/EXEC` block. If any watched key is modified by another client before `EXEC`, the transaction aborts and `EXEC` returns `nil`. The client retries.

```plaintext
WATCH balance
val = GET balance
MULTI
  SET balance (val - 100)
EXEC   -- nil if balance changed since WATCH
```

This is the Redis equivalent of an optimistic compare-and-swap.

### Lua scripting

Lua scripts run atomically on the server (`EVAL script numkeys key [key ...]`). The script can read and write multiple keys, perform conditional logic, and return computed values — all as a single atomic operation. Scripts are preferable to `MULTI/EXEC` when logic depends on the read result, and to multiple round trips when network latency matters.

Scripts must be deterministic (no random, no time-dependent logic) and bounded in execution time — a long-running script blocks the server.

## Common patterns

### Distributed lock (Redlock)

A distributed lock using `SET key value NX PX milliseconds`:

- `NX` — only set if the key does not exist (the lock is free)
- `PX` — set an expiry so the lock auto-releases if the holder crashes

The **Redlock algorithm** acquires the lock on a majority (3 of 5) of independent Redis instances and measures elapsed time to ensure the acquired lock has sufficient remaining TTL. Releasing: use a Lua script to atomically check the value (ownership token) and delete only if it matches, preventing another process's lock from being released.

Distributed locks are hard — clock drift, GC pauses, and network delays all threaten the safety guarantees. For critical sections with hard safety requirements, prefer a consensus-based lock service (etcd, ZooKeeper).

### Rate limiting

Sorted sets implement a sliding window rate limiter:

```plaintext
ZADD user:1001:requests <now_ms> <request_id>
ZREMRANGEBYSCORE user:1001:requests -inf <now_ms - window_ms>
count = ZCARD user:1001:requests
if count > limit: reject
EXPIRE user:1001:requests <window_seconds + 1>
```

Each request is a member scored by its timestamp. Old requests outside the window are removed. The count of remaining members is the request count in the sliding window. See [rate limiting](../02-scalability-and-reliability/09-rate-limiting.md) for the broader pattern space.

### Leaderboard

Sorted sets map user IDs to scores. `ZADD leaderboard score user_id` adds or updates a score in O(log N). `ZREVRANK leaderboard user_id` returns rank in O(log N). `ZREVRANGE leaderboard 0 9` returns the top 10 in O(log N + 10).

### Session store

Hashes store session fields (`HSET session:token user_id 42 expiry 1700000000`). The hash TTL (`EXPIRE session:token 3600`) handles expiry. This is the standard pattern for stateless applications needing shared session state.

## Pattern catalog

| Capability              | Redis mechanism                                     | Equivalent elsewhere                                       |
| ----------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| Primary storage         | In-memory hash table per database                   | Memcached (strings only), DynamoDB (disk-backed)           |
| Persistence             | RDB snapshots + AOF command log                     | Postgres WAL + checkpoints, Kafka log segments             |
| Durability trade-off    | everysec fsync → ≤1s RPO; always → 0 RPO            | Postgres synchronous_commit, Kafka acks=all                |
| Concurrency model       | Single-threaded event loop, I/O threads             | Node.js reactor, nginx workers                             |
| Replication             | Async leader-follower with replication backlog      | Postgres streaming replication, Kafka leader-follower      |
| Failover                | Sentinel (3+ instances, quorum election)            | Postgres Patroni, Kafka controller election                |
| Sharding                | Hash-slot cluster (16,384 slots, gossip membership) | DynamoDB consistent hashing, Cassandra vnodes              |
| Pub/Sub                 | Channel-based, fire-and-forget                      | SNS topics, ephemeral Kafka consumer (no offset retention) |
| Durable messaging       | Streams with consumer groups + PEL                  | Kafka partitions, SQS queues                               |
| Atomic CAS              | WATCH + MULTI/EXEC or Lua script                    | DynamoDB ConditionExpression, Cassandra LWT                |
| Approximate counting    | HyperLogLog (12KB, ±0.81% error)                    | Count-Min Sketch, Flajolet-Martin                          |
| Eviction under pressure | LRU/LFU/TTL-based policies on maxmemory             | Memcached LRU eviction, OS page cache replacement          |

## What this case study is not

- Not a durable primary store for critical data without careful persistence configuration: default Redis has no persistence and loses all data on restart. Even with AOF `everysec`, the last second of writes is lost on a crash.
- Not a strongly consistent distributed system: replication is asynchronous; a primary crash can lose writes not yet replicated. Redis Cluster has no cross-slot transactions.
- Not a large-scale streaming platform: Redis Streams are bounded by memory and one shard. For millions of events per second with weeks of retention and replay, Kafka is the right tool.
- Not a relational engine: no secondary indexes on arbitrary fields, no joins, no schema-enforced constraints.
- Not a Raft/Paxos-based lock service: Redlock is controversial and can violate safety under clock drift or long GC pauses. For strong distributed locking guarantees, use etcd or ZooKeeper.
- Not horizontally scalable per key: a single key (a giant sorted set, a hot string) is bounded by one shard's memory and CPU. Cluster shards at the key level, not within a key.

## Interview talking points

- Redis is an **in-memory data structure server**, not just a cache. The data structure types (sorted set, stream, HyperLogLog) are what make it useful beyond simple get/set.
- The **single-threaded event loop** is the atomicity guarantee: every command runs to completion without preemption. The implication: O(N) commands block everything. Use `SCAN`, not `KEYS *`.
- **Persistence is a spectrum**: no persistence (pure cache), RDB snapshots (RPO = snapshot interval), AOF everysec (RPO ≤ 1s), AOF always (RPO ≈ 0, slow). Know these explicitly.
- **Replication is async by default**: a primary crash before replicas catch up loses those writes. `WAIT N T` can enforce synchronous replication but is not the default.
- **Sentinel is HA for a single shard**: 3+ Sentinel processes, quorum, automatic failover, client reconnect required. It does not shard data.
- **Cluster shards at the key level via hash slots**: 16,384 slots, `CRC16(key) % 16384`. Cross-slot operations are forbidden without hash tags.
- **Pub/Sub is not a message queue**: no persistence, no consumer groups, no replay. Use Streams for durability.
- Name the **distributed lock caveat** proactively: `SET NX PX` works for advisory locks; Redlock's safety guarantees are weaker than consensus under clock skew. For hard guarantees, use etcd.
- Translate CAP position: Redis within a single instance or Sentinel setup is effectively CP (consistency within one primary, partition kills writes). Redis Cluster with async replication leans AP (writes accepted on partition, may lose data).

## Reference materials

- [Redis Architecture (antirez blog)](http://oldblog.antirez.com/post/redis-persistence-demystified.html)
- [Redis Documentation — Architecture](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis in Action — Josiah L. Carlson](https://www.manning.com/books/redis-in-action)
- [Designing Data-Intensive Applications — Martin Kleppmann (Chapter 5: Replication)](https://dataintensive.net/)
