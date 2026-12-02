---
title: "Cassandra internals"
concepts:
  - wide-column-store
  - partition-key-clustering-columns
  - consistent-hashing-vnodes
  - lsm-tree
  - sstable-memtable
  - bloom-filter
  - tunable-consistency
  - gossip-protocol
  - hinted-handoff
  - compaction
  - tombstones
  - lightweight-transactions
related:
  - 04-distributed-systems/01-hashing.md
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/04-database-indexes.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/06-concurrency-control.md
  - 04-distributed-systems/05-cap-and-pacelc-theorems.md
  - 04-distributed-systems/04-multi-region-replication.md
  - 08-deep-dives/03-dynamodb.md
---

# Cassandra internals

Cassandra is a leaderless, wide-column distributed database designed for high write throughput, linear horizontal scalability, and no single point of failure.

This document treats Cassandra as a **case study**, not a configuration manual.

The goal is to understand the problems it was built to solve, why the architecture looks the way it does — in particular the LSM-tree write path, tunable consistency, and leaderless replication — and which of those ideas transfer to other systems discussions.

## The problem Cassandra was built to solve

Cassandra originated at Facebook (2008) to power the inbox search feature, then became open source and was adopted by Netflix, Apple, and others for massive write-heavy workloads.

The design constraints were:

- **Write throughput at scale**: Millions of writes per second across geographically distributed nodes, with no write bottleneck
- **No single point of failure**: Any node failure must be invisible to the application; no primary/replica promotion required
- **Linear scale-out**: Adding nodes should increase capacity proportionally, without resharding or downtime
- **Multi-datacenter replication**: Data must be replicated across datacenters for disaster recovery and local read latency

Relational databases hit a wall: writes serialize through a primary, schema changes lock tables, and sharding is manual. Even Dynamo-style key-value stores like DynamoDB are managed and constrain the data model.

Cassandra combined two ideas: the **partitioning and replication model from Amazon Dynamo** (consistent hashing, tunable consistency, gossip) with the **data model from Google Bigtable** (wide rows, sorted columns within a row). The result is a system optimized for append-heavy workloads that can tolerate temporary inconsistency.

## Core abstraction: keyspaces, tables, and the wide-column model

Cassandra's data model sits between a key-value store and a relational table:

- **Keyspace**: The top-level namespace (analogous to a database in RDBMS). Defines the replication strategy and factor.
- **Table**: A collection of rows with a fixed primary key schema. Non-key columns are schemaless per row (a column may be absent in some rows).
- **Primary key**: Composed of a **partition key** and optional **clustering columns**.
- **Partition key**: Determines which node(s) hold the row. All rows with the same partition key are stored together, sorted by their clustering columns.
- **Clustering columns**: Define the sort order of rows within a partition. Enable range queries within a partition.

```mermaid
graph TD
    KS[Keyspace: messaging] --> T[Table: messages]
    T --> P1["Partition: user_id=alice<br/>sorted by created_at DESC"]
    T --> P2["Partition: user_id=bob<br/>sorted by created_at DESC"]
    P1 --> R1["created_at=2024-02-01, msg_id=m1, text=..."]
    P1 --> R2["created_at=2024-01-15, msg_id=m2, text=..."]
    P2 --> R3["created_at=2024-02-03, msg_id=m3, text=..."]
```

A query like "fetch the 20 most recent messages for user alice" becomes a single-partition range scan — no cross-partition join, no index lookup. This is the design discipline Cassandra enforces: **model around your queries**, not around your entities.

**Elsewhere:** this is the same access-pattern-first philosophy as DynamoDB single-table design (see [DynamoDB internals](./03-dynamodb.md)). The difference is that Cassandra's wide-column model makes ordered, range-scanned columns a first-class primitive rather than a sort-key encoding trick.

## Partitioning and the ring

### Consistent hashing with virtual nodes

Cassandra distributes partitions across nodes using consistent hashing on the partition key. The hash function maps each partition key to a **token** (a 64-bit integer in the default Murmur3Partitioner). The token space is a ring from `MIN_LONG` to `MAX_LONG`.

Each node is responsible for a range of that ring. When a write arrives, the coordinator hashes the partition key, identifies the node(s) responsible for that token range, and forwards the write.

Cassandra uses **virtual nodes (vnodes)**: instead of each physical node owning one large arc, it owns 128 (or 256) small, randomly scattered arcs. This gives:

- Better load balance without manual token assignment
- Faster rebalancing when nodes join or leave (many small moves instead of one large one)
- Natural accommodation of heterogeneous hardware (more vnodes → more load)

See [hashing](../04-distributed-systems/01-hashing.md) for the general consistent hashing mechanism.

### Replication

The **replication factor (RF)** determines how many nodes store each partition. With RF=3, a write goes to three nodes: the primary (owner of the token) and two additional replicas, chosen by the **replication strategy**:

- **SimpleStrategy**: Next N-1 nodes clockwise on the ring. Used only for single-datacenter clusters.
- **NetworkTopologyStrategy**: Configures RF per datacenter. Replicas are spread across distinct racks within each DC. The standard choice for any production or multi-DC deployment.

```mermaid
graph LR
    Ring((Token Ring)) --> N1["Node A<br/>tokens 0..10"]
    Ring --> N2["Node B<br/>tokens 11..20"]
    Ring --> N3["Node C<br/>tokens 21..30"]
    Ring --> N4["Node D<br/>tokens 31..40"]
    Write["Write PK=X<br/>token=15"] --> N2
    N2 -->|replica| N3
    N2 -->|replica| N4
```

All replicas are peers — there is no primary/leader for a partition. Any replica can serve reads and accept writes independently. This is what makes Cassandra **leaderless**.

**Elsewhere:** DynamoDB uses a Paxos leader per partition shard; Kafka uses a designated partition leader; Postgres uses a single primary. Cassandra's leaderless model avoids the leader bottleneck but requires the application to handle eventual consistency explicitly.

## Gossip protocol and failure detection

Cassandra has no external coordination service (no ZooKeeper, no etcd). Cluster membership and topology are maintained via **gossip**.

Every second, each node initiates a gossip exchange with one to three randomly selected peers. Each exchange propagates:

- The node's own state (load, schema version, datacenter/rack membership)
- The states of other nodes it has heard from, with a generation counter and version number

State spreads exponentially: within O(log N) rounds, all nodes converge to the same view of the cluster. Each node maintains a local view of every other node's state and timestamp.

Failure detection uses the **Phi Accrual Failure Detector**: instead of a binary alive/dead judgment, each node computes a continuous suspicion score (φ) for every peer based on the observed inter-arrival time of gossip heartbeats. When φ exceeds a configured threshold, the node is marked down. This adapts to network jitter without false positives from momentary pauses.

## Write path: the LSM tree

Cassandra writes are designed to be fast: every write is a sequential append, never an in-place update.

```mermaid
graph LR
    Client --> Coord[Coordinator node]
    Coord --> Rep1[Replica 1]
    Coord --> Rep2[Replica 2]
    Coord --> Rep3[Replica 3]
    Rep1 --> CL1[Commit Log<br/>sequential append]
    Rep1 --> MT1[Memtable<br/>in-memory, sorted]
    MT1 -->|flush when full| SST1[SSTable<br/>immutable on disk]
```

On each replica that receives a write:

1. **Commit log**: The mutation is appended to the commit log — a sequential, append-only file for durability. If the node crashes before the memtable flushes, the commit log is replayed on restart.
2. **Memtable**: The mutation is applied to the in-memory memtable — a sorted, mutable data structure (a skip list or red-black tree keyed by partition key and clustering columns).
3. **Acknowledgment**: Once both are written, the replica acks the coordinator.

The coordinator waits for `CONSISTENCY_LEVEL` replicas to ack before returning success to the client.

When a memtable grows beyond a threshold, it is **flushed** to disk as an **SSTable** (Sorted String Table) — an immutable, sorted file. The SSTable is permanent; Cassandra never modifies it in place.

This write path is an **LSM tree (Log-Structured Merge-Tree)**:

- Writes are always sequential (memtable in memory, commit log on disk) → no random I/O on write
- SSTables are immutable → no write amplification on individual writes
- Multiple SSTables accumulate per partition over time → compaction merges them back into one

**Elsewhere:** RocksDB, LevelDB, BigTable, and HBase all use LSM trees for the same reason: sequential write performance on spinning or flash storage. The trade-off with Postgres's B-tree and heap is explicit: Cassandra optimizes for write throughput; Postgres optimizes for read-your-writes and predictable read latency.

## Read path: memtable, bloom filter, SSTables

A read must merge data from the memtable and all on-disk SSTables that may contain the requested partition:

```mermaid
graph LR
    Client --> RNode[Read node]
    RNode --> MT[Memtable]
    RNode --> BF["Bloom filters<br/>(per SSTable)"]
    BF -->|maybe present| SI["Partition index<br/>(SSTable summary)"]
    SI --> SST[SSTable data files]
    MT --> Merge[Merge & reconcile]
    SST --> Merge
    Merge --> Client
```

1. **Memtable**: Check the current in-memory table. If the partition is there, its rows are the most recent.
2. **Bloom filters**: Each SSTable has a bloom filter (a probabilistic membership structure). The node checks the filter before touching the SSTable file. A false negative is impossible; a false positive means an unnecessary disk read. Without bloom filters, every SSTable would require a disk seek per read.
3. **Partition index / summary**: SSTables are sorted. Each SSTable has an index mapping partition keys to file offsets. A two-level index (summary + index) avoids loading the full index into memory.
4. **SSTable data files**: Seek to the partition's offset, read the relevant rows.
5. **Merge and reconcile**: Results from multiple SSTables are merged. For the same cell, the version with the highest timestamp wins. This is the **last-write-wins (LWW)** conflict resolution strategy — the same cell written at different times always resolves to the latest timestamp.

The read amplification cost is proportional to the number of SSTables: a table with many unflushed writes (or slow compaction) requires touching many files per read. Compaction reduces this.

## Tombstones and deletions

Cassandra never deletes data in place. Deleting a row inserts a **tombstone** — a marker with a timestamp. Tombstones propagate like any other write.

Tombstones are physically removed during compaction, but only after the **gc_grace_seconds** period (default: 10 days). The reason: a node that was down during the delete must come back up and receive the tombstone before it is purged, or it would resurrect the deleted row (read the SSTable, see the row, see no tombstone, return it). The gc_grace window must be longer than the longest expected node downtime.

Tombstone accumulation is an operational hazard: a query that scans a large range containing many tombstones is slow and can hit a tombstone warning or abort threshold. TTL-heavy workloads (session stores, time-series with expiry) must be managed with appropriate compaction strategies and gc_grace settings.

## Tunable consistency

Cassandra does not make a single global consistency choice. Each read and write specifies a **consistency level (CL)** that determines how many replica acknowledgments are required:

| Consistency level | Write requirement           | Read requirement        | Notes                                      |
| ----------------- | --------------------------- | ----------------------- | ------------------------------------------ |
| `ONE`             | 1 replica acks              | 1 replica responds      | Fastest; misses recent writes on down node |
| `QUORUM`          | majority of RF acks         | majority of RF responds | Strong if RF ≥ 3 and CL matches for R+W    |
| `LOCAL_QUORUM`    | majority in local DC        | majority in local DC    | Multi-DC standard; isolates local latency  |
| `EACH_QUORUM`     | majority in every DC        | —                       | Write to all DCs; rarely used for reads    |
| `ALL`             | all RF replicas ack         | all RF replicas respond | Maximum consistency; any failure blocks    |
| `ANY`             | at least 1 (including hint) | —                       | Write survives even if all replicas down   |

**Strong consistency**: a read is guaranteed to see the most recent write if `R + W > RF` (read quorum + write quorum exceeds replication factor). With RF=3, `QUORUM` write (2) + `QUORUM` read (2) = 4 > 3: the read must intersect at least one node that saw the write.

This is the core PACELC trade-off: by default Cassandra prefers **availability and low latency** over strict consistency. `LOCAL_QUORUM` is the production default for multi-DC deployments — it tolerates a full datacenter failure while still providing quorum consistency within the surviving DC.

**Elsewhere:** DynamoDB's binary eventually/strongly consistent choice is a simplified version of this. Cassandra exposes the tuning knob explicitly to the application. See [CAP and PACELC](../04-distributed-systems/05-cap-and-pacelc-theorems.md).

## Hinted handoff and read repair

Two mechanisms keep replicas eventually consistent without requiring a strict quorum on every operation:

### Hinted handoff

When a replica is down during a write, the coordinator stores a **hint** — a copy of the write payload with the target replica's address. When the target node comes back up and gossip marks it available, the coordinator (or a background thread) replays the hint. The downed node catches up without a full repair.

Hints expire after a configurable window (`max_hint_window`, default 3 hours). If a node is down longer than that, hints are discarded and a full anti-entropy repair is required.

### Read repair

During a read with CL > ONE, the coordinator may contact more replicas than strictly required (digest reads), compare their responses, and push the most recent version to replicas that returned stale data — all in the background, without blocking the client. This is **read repair**: reads double as consistency probes.

Read repair can be `GLOBAL` (triggered probabilistically on every read) or `BLOCKING` (waits for the repair before returning). Blocking read repair strengthens consistency but increases read latency.

### Anti-entropy repair

`nodetool repair` runs a Merkle tree comparison between replicas to identify and synchronize divergent data. This is the full anti-entropy process. It is mandatory: Cassandra's recommendation is to run repair on every node at least once per gc_grace period to prevent zombie data from resurrecting.

Incremental repair and sub-range repair reduce the operational burden of full table repairs on large clusters.

## Compaction

Compaction merges SSTables, removes tombstones past gc_grace, and re-sorts data into fewer files. It is mandatory for read performance and disk reclamation. Three strategies:

| Strategy                                   | When to use                                      | Trade-off                                                                 |
| ------------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------- |
| **STCS** (Size-Tiered Compaction Strategy) | Write-heavy; default                             | High read amplification before compaction; temporary disk space spike     |
| **LCS** (Leveled Compaction Strategy)      | Read-heavy; known partition access patterns      | Lower read amplification; higher write amplification (more I/O per write) |
| **TWCS** (Time Window Compaction Strategy) | Time-series with monotonically increasing writes | Optimal for TTL workloads; each time window compacts in isolation         |

STCS: when multiple SSTables of similar size exist, compact them into one larger SSTable. Simple but produces large files and high read amplification before compaction runs.

LCS: organizes SSTables into levels. Level 0 is STCS-like; levels 1+ guarantee no overlap between SSTables (like LevelDB). A read needs to check at most one SSTable per level → lower read amplification. The cost: more compaction I/O to maintain the invariant.

TWCS: designed for time-series. Each write falls into a time window (e.g., 1 hour). SSTables within the same window compact together and are never merged across windows. When the entire window's data is past its TTL, the whole SSTable is dropped — no tombstone scanning required. Low write and read amplification for the target workload; catastrophic for out-of-order writes.

## Lightweight transactions

Cassandra's leaderless model normally has no compare-and-swap: two concurrent writes to the same cell resolve by LWW timestamp with no coordination. For cases requiring atomic read-modify-write (unique username registration, inventory decrement), Cassandra offers **Lightweight Transactions (LWTs)**.

```sql
INSERT INTO users (id, email) VALUES (uuid(), 'alice@example.com')
IF NOT EXISTS;
```

LWTs use a **single-round Paxos** protocol among the replicas for the affected partition:

1. **Prepare**: Coordinator sends a prepare message to all replicas (or quorum). Replicas promise not to accept lower-ballot proposals.
2. **Read**: Coordinator reads the current state.
3. **Propose**: If the condition is satisfied, coordinator sends the write as a proposal.
4. **Commit**: Replicas accept and apply.

LWTs have **4× the latency** of a regular write (multiple round trips) and require `SERIAL` or `LOCAL_SERIAL` consistency. They are not a general transaction mechanism — each LWT is scoped to a single partition. For multi-partition atomicity, Cassandra has no native solution; application-level saga patterns or external coordination are required.

**Elsewhere:** this is the same compare-and-swap pattern as DynamoDB's `ConditionExpression`, but DynamoDB uses a simpler server-side check without a full Paxos round. For true distributed transactions across partitions, see [two-phase commit](../06-architecture-patterns/08-two-phase-commit.md) and [saga pattern](../06-architecture-patterns/09-saga.md).

## Pattern catalog

| Capability             | Cassandra mechanism                                     | Equivalent elsewhere                                    |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| Data distribution      | Consistent hashing + vnodes (Murmur3 partitioner)       | DynamoDB consistent hashing, Kafka partition assignment |
| Replication topology   | Leaderless; all replicas equal; NetworkTopologyStrategy | Kafka leader-follower, Postgres primary-standby         |
| Cluster membership     | Gossip + Phi Accrual failure detector                   | etcd/ZooKeeper (leader-based), Redis Cluster gossip     |
| Write path             | Commit log → memtable → SSTable (LSM tree)              | RocksDB LSM, HBase, BigTable; vs. Postgres B-tree heap  |
| Delete semantics       | Tombstones with gc_grace expiry                         | Postgres MVCC vacuum, LSM compaction                    |
| Read optimization      | Bloom filters + partition index + SSTable summary       | Postgres buffer cache + B-tree index                    |
| Consistency tuning     | Per-operation CL (ONE/QUORUM/LOCAL_QUORUM/ALL)          | DynamoDB eventually/strongly consistent                 |
| Conflict resolution    | Last-write-wins by wall-clock timestamp                 | DynamoDB LWW (Global Tables), Riak vector clocks        |
| Stale replica catch-up | Hinted handoff + read repair + `nodetool repair`        | Kafka follower catch-up, Postgres WAL streaming         |
| Compaction             | STCS / LCS / TWCS per table                             | RocksDB STCS/LCS, BigTable minor/major compaction       |
| Conditional writes     | Lightweight transactions (Paxos per partition)          | DynamoDB ConditionExpression, Redis WATCH/MULTI         |
| Secondary indexes      | Local secondary index (per-node) or SASI/SAI            | DynamoDB GSI (async replica), Postgres B-tree index     |

## What Cassandra is not

- Not a relational engine: no joins, no foreign keys, no arbitrary WHERE clauses. Every access pattern must be a primary key or secondary index lookup.
- Not strongly consistent by default: LWW resolution and eventual consistency are the default; applications must opt into quorum consistency and understand its cost.
- Not a good fit for random-access reads across many partitions: a Scan touches every partition sequentially — expensive at scale. If your access pattern is "find all items matching X across all users," Cassandra is the wrong choice without a secondary index designed for it.
- Not a document store with flexible querying: unlike MongoDB, the query planner cannot choose access paths. The schema encodes the access pattern.
- Not a multi-partition transaction engine: LWTs work within one partition. Cross-partition atomicity requires external coordination.
- Not operationally simple: repair, compaction, tombstone management, and vnode rebalancing require active operational discipline. Managed Cassandra services (Amazon Keyspaces, Datastax Astra) absorb much of this.

## Interview talking points

- Cassandra is a **leaderless, AP system by default**. Every node is a peer; there is no primary to elect, no single point of failure, and no network partition that blocks all writes. The cost is that consistency is eventual unless explicitly raised to quorum.
- The write path is an **LSM tree**: commit log for durability, memtable for speed, SSTable for persistence. The system never does in-place writes. Compaction is the mandatory background tax.
- **Tunable consistency** is the design lever: `R + W > RF` gives strong consistency; anything less is eventually consistent. `LOCAL_QUORUM` is the multi-DC production default.
- **Tombstones** are not free: they accumulate until compaction runs after gc_grace expires. High-delete or high-TTL workloads must choose the right compaction strategy (TWCS for time-series) and monitor tombstone counts.
- The **partition key determines co-location and the ceiling for throughput**: a hot partition cannot be healed by more nodes — the design fix is adding entropy to the key. Same hot-shard problem as DynamoDB, Kafka, and every consistent-hash system.
- **Gossip, not a consensus service**: Cassandra does not use ZooKeeper or etcd. Cluster state propagates by epidemic gossip, and failure detection is probabilistic (Phi Accrual). Name the alternative: Kafka's KRaft uses Raft; etcd is the consensus substrate for Kubernetes.
- **LWTs are expensive** (Paxos, 4× latency) and scoped to one partition. For multi-partition transactions, Cassandra has no built-in answer — use saga or external coordination.
- **Conflict resolution is last-write-wins by wall-clock time**. Concurrent writes to the same cell with the same timestamp are non-deterministic. If clocks drift, old data can silently overwrite new. Applications with concurrent mutation semantics must add application-level versioning.
- Contrast with DynamoDB out loud: both use consistent hashing and partition-key-first design; DynamoDB is managed and uses Paxos-based leaders per shard; Cassandra is leaderless and self-managed with tunable consistency.

## Reference materials

- [Cassandra: A Decentralized Structured Storage System (LADIS 2009)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
- [Dynamo: Amazon's Highly Available Key-Value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Apache Cassandra Documentation — Architecture](https://cassandra.apache.org/doc/stable/cassandra/architecture/)
- [Designing Data-Intensive Applications — Martin Kleppmann (Chapter 3: Storage and Retrieval, Chapter 5: Replication)](https://dataintensive.net/)
