---
title: "Database replication"
concepts:
  - log-shipping
  - sync-vs-async-replication
  - single-leader-multi-leader-leaderless
  - quorum-reads-writes
  - failover-and-fencing
  - replica-lag
related:
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/04-multi-region-replication.md
  - 04-distributed-systems/05-consistency-models.md
  - 04-distributed-systems/11-consensus.md
---

# Database replication

Replication and partitioning solve different problems. Mixing them up is the usual design-interview miss.

- **Replication** puts the *same* rows on more than one node. That is how you survive a disk death, serve more **reads**, and choose an RPO.
- **Partitioning** (sharding when each partition has its own servers) puts *different* rows on different nodes. That is how you scale **writes, storage, and working set**. See [partitioning](./03-database-partitioning.md).

Concretely, copies buy a durability choice, a failover candidate, extra read capacity with lag, and a place to hang backups, analytics, and CDC. They do not buy write capacity, and that is the whole reason the other axis exists.

A production database almost always does both: each **shard** is its own replica set, with its own primary, its own log, and its own failover. Everything below describes one replica set: how the log moves, who you wait for, who may write, and what happens when a node lies or dies. In a sharded cluster the same machinery runs once per shard.

## What you are choosing

Three knobs:

1. How many copies must exist before the client gets an ack (RPO vs write latency)
2. How many nodes may accept writes (conflicts vs write availability)
3. What a replica read is allowed to return (lag vs load on the primary)

If you cannot name those for a design, "we will add replicas" is not a design.

## How the bytes move

Most single-primary systems ship a **log of changes**, not "the database file" on a timer.

- **Physical / WAL shipping** (Postgres streaming, MySQL binlog in row format as a close cousin): the replica replays the same bytes the primary wrote.
- **Logical / row-level**: the replica applies row-level changes (or SQL statements). This lets you subscribe to a subset of the data, cross versions more easily, and feed CDC, which is the app-level version of a durable log of facts.

Statement-based replication (sending the raw `UPDATE` text) breaks on non-deterministic SQL (`NOW()`, `RAND()`, triggers), so it is rare in production.

If a replica disconnects, the primary must **retain** WAL until that replica consumes it (replication slots, binlog retention). A dead replica with a slot held open fills the primary disk and takes the cluster down. Put a limit on the slot or drop the replica. Do not assume infinite retention.

Useful variants of "a replica":

- **Streaming hot standby**: can be promoted and often can serve reads.
- **Delayed replica** (hours behind): useful for recovery from a `DROP TABLE` or bad deploy that has already replicated everywhere else.
- **Cascading replica**: primary to a hub replica to many tails, so the primary is not fan-out bound.

## Durability: who you wait for

The product decision is when the **client** is told the write is done.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica

    Note over C,R: Asynchronous replication
    C->>P: write
    P->>P: commit to local log
    P-->>C: ack
    P->>R: ship log entry (later)
    Note over P,R: primary dies before shipping: the write is lost

    Note over C,R: Synchronous (or semi-sync) replication
    C->>P: write
    P->>P: commit to local log
    P->>R: ship log entry
    R-->>P: flushed
    P-->>C: ack
    Note over P,R: the ack waited one network round trip, but a second copy exists
```

```plaintext
async          client is acked immediately   replica gets the bytes later
                                             primary dies: the unshipped tail is lost (RPO > 0)

wait for one   client waits until at least one replica has flushed it
                                             one extra copy, not "every replica in the AZ"

sync to all    client waits for every replica
                                             write latency is the slowest replica, and a dead replica stalls writes
```

Semi-sync ("wait for one") is the usual compromise: the ack is not local-only, and a single slow or far replica does not freeze the primary. Fully sync to all replicas is for a small, critical set of writes, not the whole OLTP path.

Any sync mode is a CAP choice in miniature: if the replica you wait on is partitioned away, you either stall writes (choose consistency) or ack without that copy (choose availability, RPO > 0). See [CAP and PACELC](./06-cap-and-pacelc.md).

## Who accepts writes

### One primary

The default, and the only shape that needs no merge rules:

1. All writes go to one primary node
2. Replicas pull or receive the log
3. You get a single order of commits and no merge math

```plaintext
           writes
             |
             v
          primary  ------ log ------>  replica
             ^                            |
             +---------- reads -----------+   (lag if you read the replica)
```

Writes serialize here. Replicas scale **reads** and give you a promotion candidate, but they do not scale writes.

This is MySQL and Postgres streaming replication, MongoDB replica sets, and Kafka's partition leader.

Clients must find the current primary after failover: a proxy (ProxySQL, PgBouncer with a pause), a VIP, or a driver that watches the replica set.

### More than one primary

Two nodes (often two regions) both take writes so users are not shipped across an ocean for every `UPDATE`. Concurrent updates to the same row **conflict**.

Merge rules, in increasing honesty:

- **Last-write-wins**: The last timestamp wins. Clock skew silently drops a write (see [clocks and ordering](./07-clocks-and-ordering.md)). Fine for "last profile save," bad for inventory.
- **Version vectors / causality**: These detect concurrent writes, but you still need a rule or a human for the concurrent case.
- **Application merge**: Union of tags, max(`last_login`), newest shipping address. You state the rule per entity.
- **Conflict-Free Replicated Data Types (CRDTs)**: Counters, sets, and some text types designed to commute. Not your order table.

Add-only logs (append events, never update in place) conflict less than "update the same row from two regions." That is why event logs and CRDT-style counters show up in multi-primary designs.

Use this when local writes are a product requirement and you can state the merge rule. Do not use it as "HA, so no primary." You traded a failover problem for a **conflict** problem. The multi-region version of this trade-off is covered in [multi-region replication](./04-multi-region-replication.md).

### Leaderless (quorum)

The client (or coordinator) writes to several nodes and waits for **W** acks while reads wait for **R**.

If `R + W > N`, a read quorum overlaps the last write quorum, so you can see the latest value *if you also pick the newest version among the responses*. Overlap alone is not enough. See [consensus](./11-consensus.md).

```plaintext
N = 3 replicas of the same key

W = 2, R = 2     write hits 2, read hits 2, so they intersect in at least one node
W = 1, R = 1     write and read can miss each other, so stale reads are allowed on purpose
```

You bought write availability without a single leader. You paid for the repair path:

- **Read repair**: A read that sees mixed versions writes the newest value back to the stale nodes.
- **Hinted handoff**: A node that missed a write is told later (the hint).
- **Anti-entropy / repair jobs**: Background Merkle-tree comparisons so silent drift does not last forever.
- **Sloppy quorum**: During a partition you write to whoever is reachable, not the "home" replicas, then hand off later. Availability goes up, and more repair happens later.

The consistency story is a pair `(R, W)`, not "the database is strongly consistent". This is the Cassandra and Dynamo style. An odd `N` (3, 5) is about how many node failures you tolerate.

Replica-set **elections** (MongoDB, etcd, Kafka KRaft) are a different quorum: a majority picks a **leader**, then that leader orders writes. Dynamo `R/W` is per-request agreement on a value. Do not mix them in one sentence.

## Failover is the hard part

A replica existing is not failover. Failover is: decide the primary is gone, pick a successor that has the **needed log**, **stop the old primary from writing** (fencing), and point clients at the new one.

Skip the fencing step and a paused-then-resumed old primary keeps accepting writes: two primaries, two divergent logs, split brain. See [leader election](./10-leader-election.md) for fencing tokens.

Promote the replica that is **most caught up**, not a random one. An async replica promoted to primary **loses** whatever was not replicated, which is the RPO you already chose. Promoting a far-behind replica because it is the only one left is unclean leader election under another name.

After promotion, replicas that were ahead of the new primary on some fork must **rewind** or be rebuilt.

## Reading from replicas

Replica lag is seconds **and** bytes (or LSN delta), not a boolean. Reading from a replica weakens what the client is promised, and the three guarantees that come up most are:

- **Read-your-writes**: A user saves a profile, and the next GET hits a replica 2s behind, so they see the old row. Fix it by reading from the primary after a write, sticking the session to the primary, or waiting until the replica's apply LSN is at least the write's LSN.
- **Monotonic reads**: Do not bounce a user between a caught-up replica and a stale one, or time appears to go backwards. Pin the session to one replica or to the primary.
- **Linearizable reads**: The read must see the latest committed write cluster-wide. That means the primary, a sync replica, or a quorum read, not a random async replica.

The full ladder of these guarantees, from linearizable down to eventual, is in [consistency models](./05-consistency-models.md).

None of this is an isolation-level problem. A replica serves a perfectly consistent snapshot that is simply old, so `SERIALIZABLE` on the replica does not help. The fix is routing (primary, pinned session, or wait-for-LSN).

The anomalies in [concurrency control](./09-concurrency-control.md) are transactions racing on **one** node. These are a session moving **between** nodes. Interviews reward telling the two apart.

Analytics, backups, and CDC are what replicas are *for* more often than "2x OLTP read QPS."

## Backups are not replicas

A replica is live: the same `DROP`, ransomware, or schema bug replicates. Backups and PITR (WAL archive) are a **point in time** you can restore that is not following the primary.

CDC consumers (Kafka, Debezium) are replicas of the log in another system. They have the same lag and "what is committed" questions. Use the [outbox](../06-architecture-patterns/12-transactional-outbox.md) when the app must not dual-write.

## What replication does not do

- Fix a hot key. Copies of the same primary still serialize those writes.
- Replace backups (see above).
- Give you multi-region for free. 100 to 400 ms of synchronous cross-region latency is a product decision.
- Remove the primary as a write bottleneck unless you change **who accepts writes**.
- Provide isolation. Two transactions racing on the same row is a [concurrency control](./09-concurrency-control.md) problem on one primary, and adding copies does not touch it.

## Order of moves

1. One primary, streaming replicas, WAL retention and slots bounded
2. State the ack policy (async or wait-for-one) as an RPO number, and put the waited-on replica in another AZ
3. Replica reads only where lag is acceptable, and pin the rest to the primary
4. Delayed replica or PITR before you need to undo a replicated `DROP`
5. Rehearse failover, including fencing and client routing, before you need it
6. Second writable region or leaderless quorums only with an explicit conflict or `(R, W)` story
7. [Shard](./03-database-partitioning.md) when the primary cannot take the writes, because copies will not save you

## Interview talking points

- Name the **axis**: replication is copies, partitioning is split. Replica set per shard.
- Ack policy is **RPO vs write latency**. Async means you can lose the tail.
- Single primary is the default. Extra primaries mean conflicts. Leaderless means `(R, W)` and repair. An election quorum is not a Dynamo quorum.
- Failover without **fencing** is split brain. Promote the most caught-up replica.
- Replica reads need a **lag** sentence (read-your-writes), not "reads scale." Lag is not an isolation level.
- Slots and retention: a dead replica can fill the primary.

## Reference materials

- [Master-replica replication](https://arpitbhayani.me/blogs/master-replica-replication)
- [Multi-master replication](https://arpitbhayani.me/blogs/multi-master-replication/)
- [Leaderless replication](https://arpitbhayani.me/blogs/leaderless-replication)
