---
title: "Cassandra internals"
concepts:
  - wide-column-data-model
  - partition-and-clustering-keys
  - leaderless-replication
  - tunable-consistency
  - gossip-and-failure-detection
  - hinted-handoff-and-repair
  - tombstones
  - lightweight-transactions
related:
  - 03-data-storage/07-lsm-trees.md
  - 03-data-storage/08-wide-column-databases.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/05-consistency-models.md
  - 08-deep-dives/02-dynamodb.md
---

# Cassandra internals

Cassandra is a leaderless, wide-column distributed database designed for high write throughput, linear horizontal scalability, and no single point of failure.

This document treats Cassandra as a **case study**, not a configuration manual.

The goal is to understand the problems it was built to solve, why the architecture looks the way it does (in particular leaderless replication, tunable consistency, and the LSM-tree storage engine), and which of those ideas transfer to other systems discussions.

## The problem Cassandra was built to solve

Cassandra was built at Facebook in 2008 to power inbox search, was open-sourced the same year, and became an Apache project. Netflix, Apple, and many others later adopted it for large, write-heavy workloads.

The design constraints were:

- **Write throughput at scale**: Very high write rates across many nodes, with no single write bottleneck
- **No single point of failure**: Losing a node must not stop reads or writes, and there is no primary to promote
- **Linear scale-out**: Adding nodes adds capacity proportionally, without manual resharding or downtime
- **Multi-datacenter replication**: Data is replicated across datacenters for disaster recovery and local read latency

A single relational primary serializes writes and needs manual sharding to grow, which is the wall these constraints were set against.

Cassandra combined two ideas: the **partitioning and replication model from Amazon's Dynamo paper** (consistent hashing, tunable consistency, gossip) and the **data model from Google Bigtable** (wide rows, sorted columns within a row, an LSM storage engine). The result is optimized for append-heavy workloads that can tolerate temporary inconsistency.

## Core abstraction: keyspaces, tables, and the wide-column model

Cassandra's data model sits between a key-value store and a relational table:

- **Keyspace**: The top-level namespace (like a database in an RDBMS). It defines the replication strategy and replication factor
- **Table**: A collection of rows with a declared primary key and typed columns. A row stores only the columns that have values, so sparse rows are cheap
- **Primary key**: A **partition key** plus optional **clustering columns**
- **Partition key**: Decides which nodes hold the row. All rows with the same partition key are stored together, sorted by their clustering columns
- **Clustering columns**: Define the sort order of rows within a partition, which enables range queries inside one partition

```mermaid
graph TD
    KS[Keyspace: messaging] --> T[Table: messages]
    T --> P1["Partition: user_id=alice<br/>sorted by created_at DESC"]
    T --> P2["Partition: user_id=bob<br/>sorted by created_at DESC"]
    P1 --> R1["created_at=2024-02-01, msg_id=m1, text=..."]
    P1 --> R2["created_at=2024-01-15, msg_id=m2, text=..."]
    P2 --> R3["created_at=2024-02-03, msg_id=m3, text=..."]
```

A query like "fetch the 20 most recent messages for user alice" becomes a single-partition range read, with no join and no index lookup. This is the discipline Cassandra enforces: **model around your queries**, not around your entities. The general modeling patterns are in [wide-column databases](../03-data-storage/08-wide-column-databases.md).

**Elsewhere:** this is the same access-pattern-first approach as DynamoDB single-table design (see [DynamoDB internals](./02-dynamodb.md)). The difference is that Cassandra makes ordered clustering columns a first-class part of the schema, while DynamoDB encodes the same idea in a sort key.

## Partitioning and the ring

### Consistent hashing with virtual nodes

Cassandra places partitions with consistent hashing on the partition key. The default `Murmur3Partitioner` maps each partition key to a 64-bit **token**, and the token space forms a ring from -2^63 up to 2^63 minus 1.

Each node owns ranges of that ring. When a request arrives, the **coordinator** (whichever node the client connected to) hashes the partition key, finds the replicas that own that token, and forwards the request.

Cassandra uses **virtual nodes (vnodes)**: each physical node owns many small token ranges instead of one large one. The `num_tokens` default was 256 before Cassandra 4.0 and is 16 from 4.0 onward, paired with a token allocation algorithm that keeps ownership balanced with fewer tokens. Vnodes give:

- Better load balance without manual token assignment
- Faster rebuilds and rebalancing, because many nodes share the streaming work when a node joins or leaves
- A way to give larger machines more load by assigning them more tokens

See [hashing](../04-distributed-systems/01-hashing.md#consistent-hashing) for the general mechanism.

### Replication

The **replication factor (RF)** sets how many nodes store each partition. With RF=3, every write goes to three replicas chosen by the keyspace's **replication strategy**:

- **SimpleStrategy**: Places replicas on the next nodes clockwise on the ring. Only suitable for a single datacenter and for testing
- **NetworkTopologyStrategy**: Sets RF per datacenter and spreads replicas across racks within each one. The standard choice for production

```mermaid
graph LR
    Ring((Token ring)) --> N1["Node A<br/>tokens 0..10"]
    Ring --> N2["Node B<br/>tokens 11..20"]
    Ring --> N3["Node C<br/>tokens 21..30"]
    Ring --> N4["Node D<br/>tokens 31..40"]
    Write["Write PK=X<br/>token=15"] --> N2
    N2 -->|replica| N3
    N2 -->|replica| N4
```

All replicas are peers. There is no leader per partition, and any replica can accept a write for its range. This is what makes Cassandra **leaderless**. The general model and its trade-offs are in [database replication](../04-distributed-systems/02-database-replication.md).

**Elsewhere:** DynamoDB elects a Paxos leader per partition, Kafka has a leader per partition, and Postgres has a single primary. Leaderless replication removes the leader bottleneck and the failover step, but the application has to choose its consistency level and live with conflicting writes.

## Gossip protocol and failure detection

Cassandra has no external coordination service such as ZooKeeper or etcd. Cluster membership, node state, and schema versions spread through **gossip** (see [gossip protocol](../01-communication/08-peer-to-peer-networks.md#gossip-protocol)).

Every second, each node gossips with a randomly chosen live peer, and may also contact a seed node or a node currently marked down. Each exchange carries:

- The node's own state (load, schema version, datacenter and rack, status)
- What it knows about other nodes, tagged with a generation number and a version number so newer information always wins

State spreads exponentially, so every node converges on the same view of the cluster within a few rounds.

Failure detection uses the **phi accrual failure detector**. Instead of a binary alive or dead decision, each node computes a continuous suspicion level (phi) for every peer from the observed arrival times of gossip heartbeats. When phi crosses a configured threshold, the peer is marked down. This adapts to network jitter and avoids false alarms from short pauses.

## Write path

Every Cassandra write is an append. Nothing on disk is updated in place. This is the LSM-tree design described in [LSM trees](../03-data-storage/07-lsm-trees.md), and the Cassandra-specific parts are these:

```mermaid
graph LR
    Client --> Coord[Coordinator node]
    Coord --> Rep1[Replica 1]
    Coord --> Rep2[Replica 2]
    Coord --> Rep3[Replica 3]
    Rep1 --> CL1[Commit log<br/>sequential append]
    Rep1 --> MT1[Memtable<br/>in memory, sorted]
    MT1 -->|flush when full| SST1[SSTable<br/>immutable on disk]
```

1. The coordinator sends the mutation to every replica that owns the partition, regardless of the consistency level
2. Each replica appends the mutation to its **commit log** for durability, then applies it to the **memtable**, a sorted in-memory structure (a concurrent skip list by default)
3. Each replica acknowledges, and the coordinator returns success once as many replicas as the **consistency level** requires have acknowledged. Slower replicas still receive the write
4. When a memtable fills, it is flushed to an immutable **SSTable** on disk, and the matching commit log segments can be discarded

Every cell carries a **write timestamp**, set by the client or the coordinator. That timestamp is what later decides which version wins.

**Elsewhere:** RocksDB, HBase, and Bigtable use the same LSM structure for the same reason, sequential writes. Postgres makes the opposite choice, a B-tree and heap updated in place, which favors predictable reads over write throughput.

## Read path

A read for a partition must combine the memtable with every SSTable that might hold that partition.

```mermaid
graph LR
    Client --> Coord[Coordinator]
    Coord --> MT[Memtable]
    Coord --> BF["Bloom filter<br/>(per SSTable)"]
    BF -->|maybe present| PI["Partition index"]
    PI --> SST[SSTable data]
    MT --> Merge[Merge by timestamp]
    SST --> Merge
    Merge --> Client
```

1. **Memtable**: The newest data is in memory
2. **Bloom filter**: Each SSTable has a [bloom filter](../03-data-storage/06-bloom-filters.md) that rules out files that cannot contain the partition, without touching disk
3. **Partition index**: For SSTables that might contain it, an on-disk index locates the partition inside the data file
4. **Merge**: Versions from the memtable and the SSTables are merged cell by cell, and the version with the highest write timestamp wins

That merge rule is **last-write-wins (LWW)** on timestamps. It needs no coordination, but it silently drops a concurrent write whose timestamp happens to be lower, and clock skew between clients or coordinators can make an older write win (see [clocks and ordering](../04-distributed-systems/07-clocks-and-ordering.md)).

Read cost grows with the number of SSTables a partition is spread across, which is why compaction matters.

## Tombstones and deletions

Cassandra never deletes data in place. A delete writes a **tombstone**, a marker with a timestamp that hides older values, and the tombstone replicates like any other write. Expiring data with a TTL produces tombstones too.

Tombstones are only purged by compaction after **`gc_grace_seconds`** (default 10 days). The delay exists because a replica that was down during the delete must receive the tombstone first. If the tombstone were purged before that replica caught up, the replica's old copy of the row would come back to life during the next repair. So every node must be repaired within the `gc_grace_seconds` window.

Tombstones are an operational hazard. A query that scans past many tombstones is slow, and Cassandra warns and then aborts the query when it reads more tombstones than configured thresholds allow. Delete-heavy and TTL-heavy tables need a matching compaction strategy and a data model that avoids scanning over deleted rows.

## Tunable consistency

Cassandra does not pick one consistency level for the whole system. Every read and write states a **consistency level (CL)**: how many replicas must respond before the coordinator answers.

| Consistency level | Write requirement                 | Read requirement           | Notes                                               |
| ----------------- | --------------------------------- | -------------------------- | --------------------------------------------------- |
| `ONE`             | 1 replica acknowledges            | 1 replica responds         | Fastest. A read may miss a recent write             |
| `LOCAL_ONE`       | 1 replica in the local DC         | 1 replica in the local DC  | Like `ONE`, without crossing datacenters            |
| `QUORUM`          | A majority of all replicas        | A majority of all replicas | Quorum writes plus quorum reads always overlap      |
| `LOCAL_QUORUM`    | A majority in the local DC        | A majority in the local DC | The usual multi-DC choice, with no cross-DC latency |
| `EACH_QUORUM`     | A majority in every DC            | Rarely used for reads      | Strongest multi-DC write, and slowest               |
| `ALL`             | Every replica acknowledges        | Every replica responds     | Any single replica being down fails the request     |
| `ANY`             | Any node, even only a stored hint | Not valid for reads        | The write survives even if every replica is down    |

A read is guaranteed to see the latest acknowledged write when `R + W > RF`, where `R` and `W` are the replica counts for the read and write. With RF=3, a `QUORUM` write (2) and a `QUORUM` read (2) give 4 > 3, so the read set and the write set always share at least one replica.

Even then this is not linearizability, because LWW timestamps and concurrent writes can still produce surprises. See [consistency models](../04-distributed-systems/05-consistency-models.md).

Cassandra's defaults lean toward availability and low latency. `LOCAL_QUORUM` is the common production choice across datacenters: each datacenter answers on its own, so losing a whole datacenter does not block the others.

**Elsewhere:** DynamoDB exposes a two-way choice per read (eventually or strongly consistent), while Cassandra exposes the replica counts directly. See [CAP and PACELC](../04-distributed-systems/06-cap-and-pacelc.md).

## Hinted handoff and repair

Three mechanisms bring replicas back into agreement after they miss writes.

### Hinted handoff

When a replica is down during a write, the coordinator stores a **hint**, a copy of the mutation addressed to that replica. When gossip reports the replica is back up, the coordinator replays its hints, and the replica catches up without a full repair.

Hints are only kept for nodes that have been down less than `max_hint_window` (default 3 hours). A node down longer than that needs a full repair.

### Read repair

When a read uses a consistency level above `ONE`, the coordinator asks one replica for the full data and the others for digests. If the digests disagree, it fetches the full data, merges it, and sends the newest version back to the out-of-date replicas it contacted.

Since Cassandra 4.0 the table-level `read_repair` option is either `BLOCKING` (the default) or `NONE`:

- **`BLOCKING`**: The coordinator waits for the repair writes before answering, so a quorum read is followed by quorum reads that see the same data (monotonic quorum reads)
- **`NONE`**: No repair happens on reads. Divergence is left to hints and anti-entropy repair

The older probabilistic options (`read_repair_chance` and `dclocal_read_repair_chance`), which repaired a random fraction of reads in the background, were removed in 4.0.

### Anti-entropy repair

`nodetool repair` compares replicas using Merkle trees and streams only the ranges that differ. It is the only mechanism that eventually fixes every divergence, including data that was never read. Run it on every node at least once per `gc_grace_seconds` window, so tombstones reach all replicas before they are purged. Incremental and subrange repair keep this manageable on large clusters.

## Compaction

Compaction merges SSTables, keeps the newest version of each cell, and drops tombstones older than `gc_grace_seconds`. It keeps reads fast and reclaims disk space. The general strategies and their write, read, and space amplification trade-offs are in [LSM trees](../03-data-storage/07-lsm-trees.md#compaction). Cassandra configures the strategy per table:

| Strategy                            | When to use                                       | Trade-off                                                                             |
| ----------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **STCS** (Size-Tiered, the default) | Write-heavy tables                                | Low write amplification, but reads may touch many SSTables and merges need spare disk |
| **LCS** (Leveled)                   | Read-heavy tables, frequently updated rows        | Few SSTables per read, but much more compaction I/O                                   |
| **TWCS** (Time Window)              | Time-series data written in time order, with TTLs | Whole expired windows are dropped as files. Out-of-order writes break it              |

Cassandra 5.0 added the **Unified Compaction Strategy (UCS)**, which can be tuned to behave like size-tiered or leveled compaction and is intended to replace choosing between them.

## Lightweight transactions

Normally Cassandra has no compare-and-swap. Two concurrent writes to the same cell are resolved by LWW timestamps, with no coordination. For the cases that need an atomic check-then-write, such as registering a unique username, Cassandra offers **lightweight transactions (LWTs)**.

```sql
INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com')
IF NOT EXISTS;

UPDATE accounts SET balance = 80 WHERE id = 42
IF balance = 100;
```

An LWT runs Paxos among the replicas of that one partition, which costs four round trips:

1. **Prepare and promise**: The coordinator proposes a ballot, and a quorum of replicas promise not to accept older ballots
2. **Read**: The coordinator reads the current value from a quorum to evaluate the `IF` condition
3. **Propose and accept**: If the condition holds, the coordinator proposes the new value, and a quorum accepts it
4. **Commit**: The accepted value is committed and applied on the replicas

LWTs use the serial consistency levels `SERIAL` or `LOCAL_SERIAL` for the Paxos phase. Four round trips instead of one make them several times slower than a normal write, and contention on one partition makes it worse, so they are reserved for the few operations that truly need them.

Each LWT covers a single partition. Cassandra has no general multi-partition transaction, so cross-partition atomicity needs an application-level pattern such as a [saga](../06-architecture-patterns/11-saga.md).

**Elsewhere:** DynamoDB offers the same compare-and-set through a `ConditionExpression`, evaluated by the partition's leader as part of an ordinary write, so it costs no extra round trips. That is a benefit of having a leader per partition, which Cassandra deliberately does not have.

## Pattern catalog

| Capability             | Cassandra mechanism                                     | Equivalent elsewhere                                          |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| Data distribution      | Consistent hashing with vnodes (Murmur3 partitioner)    | DynamoDB partitioning, Kafka partition assignment             |
| Replication topology   | Leaderless, all replicas equal, NetworkTopologyStrategy | Kafka leader and followers, Postgres primary and standbys     |
| Cluster membership     | Gossip plus the phi accrual failure detector            | etcd or ZooKeeper (consensus based), Redis Cluster gossip     |
| Write path             | Commit log, memtable, SSTable (LSM tree)                | RocksDB, HBase, Bigtable (vs. the Postgres B-tree and heap)   |
| Delete semantics       | Tombstones purged after `gc_grace_seconds`              | Postgres VACUUM, LSM compaction                               |
| Read optimization      | Bloom filters plus a per-SSTable partition index        | Postgres buffer cache plus B-tree index                       |
| Consistency tuning     | Per-request consistency level                           | DynamoDB eventually or strongly consistent reads              |
| Conflict resolution    | Last-write-wins by write timestamp                      | DynamoDB Global Tables (LWW), Riak vector clocks              |
| Stale replica catch-up | Hinted handoff, read repair, `nodetool repair`          | Kafka follower catch-up, Postgres WAL streaming               |
| Compaction             | STCS, LCS, TWCS, and UCS in 5.0, chosen per table       | RocksDB leveled and universal compaction, Bigtable compaction |
| Conditional writes     | Lightweight transactions (Paxos per partition)          | DynamoDB `ConditionExpression`, Redis WATCH and MULTI         |
| Secondary indexes      | Node-local secondary indexes, SASI, SAI (5.0)           | DynamoDB GSI (async copy), Postgres B-tree index              |

## What Cassandra is not

- **Not a relational engine**: No joins, no foreign keys, and no arbitrary `WHERE` clauses. Every access pattern must follow the primary key or an index designed for it
- **Not strongly consistent by default**: LWW and lower consistency levels are the default behavior. Applications opt into quorum reads and writes, and pay for them in latency
- **Not built for queries across partitions**: A query that does not name the partition key has to touch every node (`ALLOW FILTERING`), which does not scale. A query like "find every item matching X across all users" needs its own table designed for it
- **Not a document store with flexible queries**: There is no planner choosing access paths. The schema encodes the access pattern
- **Not a multi-partition transaction engine**: LWTs cover one partition. Atomicity across partitions needs coordination outside Cassandra
- **Not operationally simple**: Repair, compaction tuning, tombstone management, and capacity planning need active attention. Managed services such as Amazon Keyspaces and DataStax Astra absorb much of this

## Interview talking points

- Cassandra is **leaderless** and leans AP. Every replica is a peer, so there is no failover step and no single node whose loss blocks writes. The price is that consistency is a per-request choice
- **Tunable consistency** is the design lever: `R + W > RF` makes reads see the latest acknowledged write, and `LOCAL_QUORUM` is the usual multi-datacenter choice
- **Conflicts resolve by last-write-wins on timestamps**. Concurrent writes to the same cell lose data silently, and clock skew can let an older write win. Workloads with concurrent updates need versioning or LWTs
- The storage engine is an **LSM tree**: commit log, memtable, and immutable SSTables, with compaction as the ongoing cost
- **Tombstones** are deletes that cost something. They are purged only after `gc_grace_seconds`, repair must run within that window, and scanning many of them slows or aborts queries
- **Hinted handoff, read repair, and anti-entropy repair** are how replicas converge after missing writes. Name all three and when each applies
- **LWTs** give compare-and-set through Paxos on one partition, at four round trips per operation. Use them for the rare check-then-write, not for every update
- **Gossip, not a consensus service**: membership and failure detection are probabilistic and decentralized, with no ZooKeeper or etcd involved
- Contrast with DynamoDB: both partition on a hash of the key (Cassandra with a consistent hashing ring, DynamoDB with hashed key ranges), but DynamoDB is managed with a Paxos leader per partition, while Cassandra is self-managed and leaderless with tunable consistency

## Reference materials

- [Cassandra: A Decentralized Structured Storage System (LADIS 2009)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
- [Dynamo: Amazon's Highly Available Key-Value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Apache Cassandra documentation](https://cassandra.apache.org/doc/latest/)
