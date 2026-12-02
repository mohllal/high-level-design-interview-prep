---
title: "Wide-column databases"
concepts:
  - wide-column-vs-columnar
  - partition-key-clustering-columns
  - column-family
  - lsm-tree-storage
  - access-pattern-first-modeling
  - denormalization
  - sparse-rows
  - single-table-design-nosql
related:
  - 03-data-storage/01-relational-databases.md
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/04-database-indexes.md
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/05-cap-and-pacelc-theorems.md
  - 08-deep-dives/04-cassandra.md
  - 08-deep-dives/03-dynamodb.md
---

# Wide-column databases

A wide-column database stores data in tables where each row can have a different set of columns, and rows are grouped and sorted by a key. The result is a structure that behaves like a sorted map of maps: each row is a key pointing to a collection of named, typed cells.

The name is a constant source of confusion. This note begins by drawing the distinction that matters most, then works through the data model, the storage mechanics, the modeling discipline, and the decision of when to reach for one.

## The naming problem: wide-column vs columnar

These two terms are often conflated. They describe fundamentally different things.

| Dimension              | Wide-column store                                            | Columnar / column-oriented store                               |
| ---------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| Examples               | Cassandra, HBase, Google Bigtable, ScyllaDB                  | Amazon Redshift, Google BigQuery, Apache Parquet, DuckDB       |
| Primary workload       | OLTP: high-throughput point reads and writes by key          | OLAP: analytical scans aggregating many rows over few columns  |
| Storage layout on disk | Row-oriented (LSM tree with sorted, sparse rows)             | Column-oriented (values for one column stored contiguously)    |
| Access pattern         | Give me the row for key K, or the rows with keys from A to B | Give me the SUM of `revenue` for all rows where `region=APAC`  |
| Compression            | Per-cell or per-block                                        | Aggressive, per-column (similar values compress well together) |
| Joins                  | None — data must be pre-joined at write time                 | Possible in-engine for analytical queries                      |

A wide-column store groups data by row for fast key lookup. A columnar store groups data by column for fast analytical aggregation. They solve different problems and are rarely interchangeable.

This note covers wide-column stores only.

## The data model

Wide-column databases are built on three nested concepts: the **table** (or column family), the **row key** (or partition key), and the **columns**.

### Rows and row keys

Every row is identified by a **row key** — a string that uniquely addresses it within the table. The row key is the primary (and usually only) first-class index. All queries that do not use the row key scan the entire table, which is expensive.

Rows are stored in **sorted order by row key**. This is not incidental — it is what makes range scans possible. A query for all rows with keys between `user:00100` and `user:00200` becomes a sequential read on disk, not a scatter-gather.

### Columns and column families

Within a row, data is stored as named **columns**. Unlike a relational table, columns are not fixed across rows — each row can have a completely different set. A row with 1 column and a row with 10,000 columns can coexist in the same table. This sparsity is a first-class feature, not a quirk.

In HBase and Bigtable, columns are grouped into **column families** — named groups defined at table creation time. All columns within a family are stored together on disk. A typical table has one or two column families; more than three is considered a design smell.

In Cassandra, the concept is surfaced differently: columns within a partition are sorted by **clustering columns** — typed, ordered fields that form the second part of the primary key. The "column" is just an attribute; the clustering key determines how rows within a partition are ordered and accessed.

### Versioning (HBase/Bigtable)

HBase and Bigtable add a third dimension: each cell (the intersection of a row key and a column name) can store **multiple versions**, keyed by timestamp. Reading a cell returns the most recent version by default. Applications can explicitly request a specific timestamp or a range of historical values.

This is built into the storage model, not an application layer — the timestamp is part of the cell's on-disk key.

Cassandra surfaces the same concept via its LWW (last-write-wins) conflict resolution: each write carries a client-side timestamp, and the cell with the highest timestamp wins during a read-time merge.

### A mental model

```mermaid
graph TD
    Table[Table: user_activity] --> R1["Row key: user:1001"]
    Table --> R2["Row key: user:1002"]
    R1 --> C1["profile:name = 'Alice'"]
    R1 --> C2["profile:email = 'alice@example.com'"]
    R1 --> C3["events:2024-01-01T10:00 = 'login'"]
    R1 --> C4["events:2024-01-02T14:30 = 'purchase'"]
    R1 --> C5["events:2024-01-03T09:00 = 'logout'"]
    R2 --> C6["profile:name = 'Bob'"]
    R2 --> C7["events:2024-02-01T08:00 = 'login'"]
```

Row `user:1001` has two column families (`profile` and `events`) with different column counts. Row `user:1002` has no `profile:email` — the column simply does not exist for that row. The table is sparse: only cells that exist take storage.

## Storage under the hood: the LSM tree

Wide-column databases use a **Log-Structured Merge-Tree (LSM tree)** as their storage engine. This is the defining choice that makes them well-suited for write-heavy workloads.

### Why LSM and not a B-tree

A B-tree (used by Postgres, MySQL InnoDB, SQLite) stores data in sorted pages on disk and updates those pages in place. Random writes scatter across the file system. For write-heavy workloads on spinning disk — and even on SSDs, which have limited write cycles — this is expensive.

An LSM tree converts random writes into sequential writes by never modifying data in place. The cost shifts to background compaction (merge) rather than per-write I/O.

### The write path

```mermaid
graph LR
    Write[Write] --> CL[Commit log<br/>sequential append]
    Write --> MT[Memtable<br/>in-memory, sorted]
    MT -->|flush when full| SST[SSTable on disk<br/>immutable, sorted]
    SST -->|periodic merge| SST2[Compacted SSTable]
```

1. **Commit log**: The write is appended to a sequential log for durability. If the process crashes before the memtable is flushed, the log is replayed on restart.
2. **Memtable**: The write is applied to the in-memory table — a sorted structure (usually a skip list or red-black tree) keyed by row key (and clustering key in Cassandra).
3. **SSTable flush**: When the memtable exceeds a size threshold, it is written to disk as an **SSTable** (Sorted String Table) — an immutable, sorted, compressed file. The commit log segment can then be dropped.
4. **Compaction**: Background threads merge multiple SSTables into fewer, larger ones — removing obsolete versions and tombstones, and maintaining the sorted order needed for efficient reads.

Writes are always sequential: the commit log is an append, the memtable is in-memory, and the SSTable flush is a sequential file write. This is what gives LSM-tree stores their write throughput advantage.

### The read path

A read must check the memtable (most recent data) and all SSTables that might contain the row key:

```mermaid
graph LR
    Read[Read row K] --> MT[Memtable]
    Read --> BF["Bloom filter<br/>(per SSTable)"]
    BF -->|maybe present| PI[Partition / row index]
    PI --> SST[SSTable data]
    MT --> Merge[Merge & pick latest timestamp]
    SST --> Merge
```

**Bloom filters** are essential: each SSTable has a bloom filter that answers "does this row key probably exist in this file?" A false negative is impossible; a false positive means an unnecessary disk read. Without bloom filters, every read would require seeking into every SSTable.

**Read amplification** is the LSM tree's cost: the more SSTables have accumulated without compaction, the more files must be checked for each read. Compaction is the mechanism that keeps read amplification bounded.

### Tombstones

Deletes are not in-place removals. A delete writes a **tombstone** — a marker with a timestamp indicating the cell or row is gone. During compaction, tombstones suppress older versions of the data. After a grace period (to allow replicas that were down to receive the tombstone), the tombstone itself is physically removed.

A heavy delete workload without adequate compaction leads to **tombstone accumulation**: reads must scan through many tombstones before finding or confirming absence of data, increasing read latency significantly.

## The data modeling discipline

The central constraint of a wide-column database is: **you can only query efficiently along dimensions encoded in the row key or clustering columns**. Everything else requires a full table scan.

This inverts the design process from relational modeling:

| Relational approach                               | Wide-column approach                                     |
| ------------------------------------------------- | -------------------------------------------------------- |
| Model your entities and relationships first       | Model your access patterns first                         |
| Normalize to eliminate redundancy                 | Denormalize; redundancy is expected and planned for      |
| Add indexes later when queries are known          | The key schema IS the index; add it at design time       |
| Joins let you query any relationship at read time | No joins; relationships must be pre-joined at write time |

**The core question for every table is: "What query does this table serve?"** A single relational table with 10 indexes becomes 10 wide-column tables, each optimized for one query shape.

### Partition key design

The partition key determines **which node holds the data** (via consistent hashing) and **the ceiling for per-partition throughput**. All items with the same partition key reside on the same node — that node's capacity is the limit.

Two failure modes to avoid:

- **Hot partition**: A single key receives a disproportionate share of traffic. Example: using `created_date` as a partition key for an event log — all writes for today land on one partition. Fix: add entropy (user ID, bucket hash).
- **Oversized partition**: A partition grows without bound. Example: storing all tweets for a user under `user_id` — a user with 10 million tweets has an unbounded partition. Fix: add a time-bucket to the key (`user_id#year-month`).

### Clustering key design

Clustering columns within a partition are sorted and enable range queries: `WHERE partition_key = X AND clustering_key BETWEEN A AND B`. This is the only range query available without a secondary index.

The sort order is defined at table creation time and is fixed. The order of clustering columns matters: `(year, month, day)` supports queries by year, by year+month, and by year+month+day — but not by day alone without filtering.

## Common data modeling patterns

### Time-series: row per entity, column per time bucket

**Use case**: sensor readings, event logs, metrics per device.

```plaintext
Row key: sensor:s1001#2024-01
Columns:
  ts:2024-01-01T00:00 → 23.4
  ts:2024-01-01T00:05 → 23.5
  ts:2024-01-01T00:10 → 23.1
  ...
```

The row key includes a time bucket so no single row grows without bound. Queries fetch one row per bucket. The column key (timestamp) is the natural sort within the bucket. This maps directly to Cassandra's partition key + clustering column model.

### Entity + relationships: heterogeneous rows in one partition

**Use case**: user profile + orders + preferences in one round trip.

```plaintext
Row key: user:u1001
Columns:
  profile:name    → Alice
  profile:email   → alice@example.com
  order:o001:date → 2024-01-01
  order:o001:amt  → 49.99
  order:o002:date → 2024-02-15
  order:o002:amt  → 12.00
  pref:theme      → dark
```

All data for one user is co-located under one row key — a single read fetches the full entity graph with no joins. The column prefix (`profile:`, `order:`, `pref:`) acts as a namespace and enables fetching only a column family if needed.

### Inverted index (application-managed)

Wide-column databases have no secondary indexes in the relational sense. For "find all users in city X", you maintain a separate table:

```plaintext
Table: users_by_city
Row key: city:seattle
Columns:
  user:u1001 → ""
  user:u1042 → ""
  user:u1105 → ""
```

This table is written alongside the primary write — dual-write in the application or a materialized view. The cost is write amplification and consistency management (the index can lag or diverge if writes are not atomic). Cassandra's materialized views automate this but add their own complexity and consistency caveats.

### Wide rows as sets or counters

A set membership check: "is item X in the set for key Y?" Write `SET:users_who_clicked_ad:ad123` with one column per user. The column's existence is the membership answer; `COLUMN EXISTS` is O(log N) on a sorted structure. No value needed in the column — the name itself carries the information.

Cassandra has first-class counter columns (`INCR`/`DECR`) stored as CRDT-style deltas across replicas, designed for high-concurrency increment operations without lock contention.

## When to use a wide-column database

Wide-column databases are the right choice when:

- **Write throughput is the dominant constraint.** The LSM write path is append-only and sequential; a Cassandra cluster routinely sustains millions of writes per second.
- **The access patterns are well-known and stable.** The key schema is a contract — changing it means migrating data or maintaining both schemas. If access patterns will evolve frequently, the fixed schema is a liability.
- **Data is naturally key-routed.** The query is always "give me everything for entity X" or "give me the range of entity X's events between T1 and T2." There is no need to filter on arbitrary attributes.
- **The dataset is large and must scale horizontally.** Wide-column stores add nodes without downtime and shard automatically via consistent hashing.
- **Time-series or IoT workloads with append-heavy patterns.** Writes are monotonically increasing by timestamp; older data is rarely updated; compaction strategies (TWCS in Cassandra) are optimized for this shape.
- **Availability and partition tolerance take priority over strong consistency.** Cassandra sacrifices consistency for availability by default; the application must tolerate eventual consistency or explicitly request quorum reads.

## When not to use a wide-column database

Wide-column databases are the wrong choice when:

- **Queries require filtering on non-key attributes.** "Find all orders with status = 'pending' and total > $100" requires a full table scan or a secondary index — both are expensive or limited. Use a relational database or a search engine.
- **The data model is relational.** If your queries naturally express as joins (customers, orders, products, inventory), a relational database handles this correctly and efficiently. Remodeling the joins as denormalized wide-column tables is tedious and error-prone.
- **You need ad hoc analytics.** Analytical queries that aggregate across many rows and few columns are served far better by a columnar store (BigQuery, Redshift, DuckDB).
- **Strong consistency is required globally.** If concurrent writes to the same key must be serialized and no staleness is acceptable, a CP datastore (Postgres, Spanner, etcd) is safer.
- **The access patterns are unknown or will change frequently.** Building a wide-column schema before knowing the queries means rebuilding the schema when new access patterns emerge. Start with a relational database; migrate selectively when a specific access pattern proves to need it.
- **The team is small and operational complexity must stay low.** Self-managed Cassandra or HBase requires expertise in compaction tuning, repair scheduling, and capacity planning. Use a managed service (Keyspaces, Bigtable) or a simpler datastore until the need is proven.

## The main systems compared

| Dimension            | Apache Cassandra                            | Apache HBase / Google Bigtable                          |
| -------------------- | ------------------------------------------- | ------------------------------------------------------- |
| Topology             | Leaderless; all nodes are peers             | Master-based; one RegionServer per region               |
| CAP                  | AP by default; tunable toward CP            | CP (strong consistency within a region)                 |
| Storage backend      | Local disk per node (LSM)                   | HBase: HDFS; Bigtable: Colossus (GFS)                   |
| Column versioning    | LWW by client timestamp                     | Explicit cell timestamps; multi-version reads           |
| Cluster coordination | Gossip only (no ZooKeeper for Cassandra 4+) | ZooKeeper for HBase; Chubby / internal for Bigtable     |
| Operational model    | Self-managed or managed (Keyspaces, Astra)  | Managed (Bigtable); self-managed (HBase on HDFS)        |
| Best fit             | High-throughput write workloads, AP-first   | Strong-consistency workloads needing Hadoop integration |

Bigtable is the original — Google published the paper in 2006 and it became the reference architecture. HBase is the open-source reimplementation on top of HDFS. Cassandra borrowed the data model from Bigtable and the partitioning and replication model from Amazon Dynamo, then removed the need for a master by making all nodes equal.

For a deep walk through Cassandra's internals — the LSM write path, compaction strategies, tunable consistency levels, gossip, and lightweight transactions — see [Cassandra internals](../08-deep-dives/04-cassandra.md).

## Interview talking points

- Name the **confusion between wide-column and columnar immediately**: wide-column = key-routed rows with sparse columns (Cassandra, HBase), good for OLTP writes; columnar = column-per-file storage (BigQuery, Redshift), good for OLAP aggregation. They are unrelated.
- The **access-pattern-first discipline** is the key shift from relational modeling. Every table serves exactly one query. Explain what that means: no joins, explicit denormalization, key schema designed around the query, not the entity.
- The **partition key is both a routing key and a throughput ceiling**. A hot partition cannot be fixed by adding capacity — it requires redesigning the key to distribute load.
- The **LSM write path** is why wide-column stores are write-fast: append-only commit log, in-memory memtable, sequential SSTable flush, background compaction. Contrast with the B-tree's random in-place writes.
- **Tombstones are the delete tax**: heavy deletes accumulate tombstones that are only removed after compaction past the grace period. A TWCS time-bucket table avoids this by expiring entire SSTables.
- **Bloom filters** make reads viable on many SSTables: probabilistic membership check, O(1), reduces disk seeks to only the SSTables that might contain the row.
- When asked to compare: Cassandra (AP, leaderless, Dynamo + Bigtable) vs HBase/Bigtable (CP, master-based, pure Bigtable model).

## Reference materials

- [Bigtable: A Distributed Storage System for Structured Data (OSDI 2006)](https://research.google.com/archive/bigtable-osdi06.pdf)
- [Cassandra: A Decentralized Structured Storage System (LADIS 2009)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
- [Apache Cassandra Documentation — Data Modeling](https://cassandra.apache.org/doc/stable/cassandra/data_modeling/)
- [Designing Data-Intensive Applications — Martin Kleppmann (Chapter 3: Storage and Retrieval)](https://dataintensive.net/)
