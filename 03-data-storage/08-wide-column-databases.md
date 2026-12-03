---
title: "Wide-column databases"
concepts:
  - wide-column-vs-columnar
  - partition-key-and-clustering-columns
  - sparse-rows-and-column-families
  - access-pattern-first-modeling
  - denormalization
related:
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/07-lsm-trees.md
  - 04-distributed-systems/03-database-partitioning.md
  - 08-deep-dives/04-cassandra.md
  - 08-deep-dives/03-dynamodb.md
---

# Wide-column databases

A wide-column database stores data in tables where each row can have a different set of columns, and rows are grouped and sorted by a key. The result behaves like a sorted map of maps: each row is a key pointing to a collection of named, typed cells.

The name is a constant source of confusion. This note begins by drawing the distinction that matters most, then works through the data model, the storage engine, the modeling discipline, and when to reach for one.

## The naming problem: wide-column vs columnar

These two terms are often conflated. They describe fundamentally different things.

| Dimension              | Wide-column store                                            | Columnar / column-oriented store                               |
| ---------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| Examples               | Cassandra, HBase, Google Bigtable, ScyllaDB                  | Amazon Redshift, Google BigQuery, Apache Parquet, DuckDB       |
| Primary workload       | OLTP: high-throughput point reads and writes by key          | OLAP: analytical scans aggregating many rows over few columns  |
| Storage layout on disk | Row-oriented (LSM tree with sorted, sparse rows)             | Column-oriented (values for one column stored contiguously)    |
| Access pattern         | Give me the row for key K, or the rows with keys from A to B | Give me the SUM of `revenue` for all rows where `region=APAC`  |
| Compression            | Per-cell or per-block                                        | Aggressive, per-column (similar values compress well together) |
| Joins                  | None, so data must be pre-joined at write time               | Possible in-engine for analytical queries                      |

A wide-column store groups data by row for fast key lookup. A columnar store groups data by column for fast analytical aggregation. They solve different problems and are rarely interchangeable.

This note covers wide-column stores only.

## The data model

Wide-column databases are built on three nested concepts: the **table** (or column family), the **row key** (or partition key), and the **columns**.

### Rows and row keys

Every row is identified by a **row key**, a string that uniquely addresses it within the table. The row key is the primary, and usually the only, first-class index. Any query that does not use the row key scans the entire table, which is expensive.

Rows are stored in **sorted order by row key**. This is not incidental. It is what makes range scans possible: a query for all rows with keys between `user:00100` and `user:00200` becomes a sequential read on disk, not a scatter-gather.

### Columns and column families

Within a row, data is stored as named **columns**. Unlike a relational table, columns are not fixed across rows, so each row can have a completely different set. A row with 1 column and a row with 10,000 columns can coexist in the same table. This sparsity is a first-class feature, not a quirk.

In HBase and Bigtable, columns are grouped into **column families**, named groups defined at table creation time. All columns within a family are stored together on disk. A typical table has one or two column families, and more than three is considered a design smell.

Cassandra surfaces the idea differently. Rows within a partition are sorted by **clustering columns**, typed and ordered fields that form the second part of the primary key. The partition key decides where the data lives, and the clustering key decides how rows inside the partition are ordered and accessed.

### Versioning (HBase/Bigtable)

HBase and Bigtable add a third dimension. Each cell (the intersection of a row key and a column name) can store **multiple versions**, keyed by timestamp. Reading a cell returns the most recent version by default, and applications can request a specific timestamp or a range of historical values.

This is built into the storage model, not layered on by the application. The timestamp is part of the cell's on-disk key.

Cassandra surfaces the same concept through last-write-wins (LWW) conflict resolution. Each write carries a timestamp, and the cell with the highest timestamp wins during a read-time merge.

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

Row `user:1001` has two column families (`profile` and `events`) with different column counts. Row `user:1002` has no `profile:email`, because that column simply does not exist for that row. The table is sparse: only cells that exist take storage.

## Storage under the hood: the LSM tree

Wide-column databases sit on a **Log-Structured Merge-Tree (LSM tree)**, and that choice explains most of their behavior:

- **Write throughput**: Every write is a sequential append to a commit log plus an in-memory insert. Nothing is updated in place, so the write path never waits on a random disk seek
- **Sorted files per partition**: Memtables are flushed as immutable SSTables sorted by row key and clustering key. That sort order is what makes a partition's range scan a sequential read
- **Tombstones**: A delete writes a marker instead of removing data. Tombstones are purged only by compaction after a grace period, so delete-heavy tables pay for it in read latency until then
- **Compaction is the background tax**: Reads must merge the memtable and every SSTable that may hold the key, and compaction keeps that number bounded

The write path, read path, bloom filters, and the compaction strategies (size-tiered, leveled, time-window) are covered in [LSM trees in databases](./07-lsm-trees.md). For how one real system puts this together with replication and tunable consistency, see [Cassandra internals](../08-deep-dives/04-cassandra.md).

## The data modeling discipline

The central constraint of a wide-column database is that **you can only query efficiently along dimensions encoded in the row key or clustering columns**. Everything else requires a full table scan.

This inverts the design process from relational modeling:

| Relational approach                               | Wide-column approach                                  |
| ------------------------------------------------- | ----------------------------------------------------- |
| Model your entities and relationships first       | Model your access patterns first                      |
| Normalize to eliminate redundancy                 | Denormalize, with redundancy expected and planned for |
| Add indexes later when queries are known          | The key schema is the index, chosen at design time    |
| Joins let you query any relationship at read time | No joins, so relationships are pre-joined at write    |

**The core question for every table is: "What query does this table serve?"** A single relational table with 10 indexes becomes 10 wide-column tables, each optimized for one query shape.

### Partition key design

The partition key determines **which node holds the data** (via consistent hashing) and **the ceiling for per-partition throughput**. All items with the same partition key live on the same node, so that node's capacity is the limit.

Two failure modes to avoid:

- **Hot partition**: A single key receives a disproportionate share of traffic. Using `created_date` as the partition key for an event log sends every write for today to one partition. The fix is to add entropy, such as a user ID or a bucket hash
- **Oversized partition**: A partition grows without bound. Storing all posts for a user under `user_id` gives a user with 10 million posts one enormous partition. The fix is to add a time bucket to the key (`user_id#year-month`)

### Clustering key design

Clustering columns within a partition are sorted and enable range queries: `WHERE partition_key = X AND clustering_key BETWEEN A AND B`. This is the only range query available without a secondary index.

The sort order is defined at table creation time and is fixed. The order of clustering columns matters. `(year, month, day)` supports queries by year, by year and month, and by year, month, and day, but not by day alone without filtering.

## Common data modeling patterns

### Time-series: row per entity, column per time bucket

**Use case**: sensor readings, event logs, metrics per device.

```plaintext
Row key: sensor:s1001#2024-01
Columns:
  ts:2024-01-01T00:00 -> 23.4
  ts:2024-01-01T00:05 -> 23.5
  ts:2024-01-01T00:10 -> 23.1
  ...
```

The row key includes a time bucket so no single row grows without bound. Queries fetch one row per bucket, and the column key (the timestamp) is the natural sort within the bucket. This maps directly onto Cassandra's partition key plus clustering column model.

### Entity + relationships: heterogeneous rows in one partition

**Use case**: user profile, orders, and preferences in one round trip.

```plaintext
Row key: user:u1001
Columns:
  profile:name    -> Alice
  profile:email   -> alice@example.com
  order:o001:date -> 2024-01-01
  order:o001:amt  -> 49.99
  order:o002:date -> 2024-02-15
  order:o002:amt  -> 12.00
  pref:theme      -> dark
```

All data for one user is co-located under one row key, so a single read fetches the full entity graph with no joins. The column prefix (`profile:`, `order:`, `pref:`) acts as a namespace and allows fetching one group of columns at a time.

### Inverted index (application-managed)

Wide-column databases have no secondary indexes in the relational sense. For "find all users in city X", you maintain a separate table:

```plaintext
Table: users_by_city
Row key: city:seattle
Columns:
  user:u1001 -> ""
  user:u1042 -> ""
  user:u1105 -> ""
```

This table is written alongside the primary write, either as a dual write in the application or through a materialized view. The cost is write amplification and consistency management, since the index can lag or diverge if the two writes are not atomic. Cassandra's materialized views automate this but bring their own complexity and consistency caveats.

### Wide rows as sets or counters

A row can act as a set. To answer "is item X in the set for key Y?", write one column per member under the row (for example, a row `clicked:ad123` with one column per user ID). The column's existence is the answer, and because columns are sorted, the lookup is a cheap seek within the row. The column name carries the information, so no value is needed.

Cassandra also has dedicated counter columns that merge increments from different replicas. They avoid read-modify-write races, but a counter update is not idempotent, so a retried increment can be applied twice.

## When to use a wide-column database

Wide-column databases are the right choice when:

- **Write throughput is the dominant constraint.** The LSM write path is append-only and sequential, and a large Cassandra cluster can sustain millions of writes per second.
- **The access patterns are well-known and stable.** The key schema is a contract. Changing it means migrating data or maintaining both schemas, so frequently evolving access patterns make it a liability.
- **Data is naturally key-routed.** The query is always "give me everything for entity X" or "give me entity X's events between T1 and T2", with no need to filter on arbitrary attributes.
- **The dataset is large and must scale horizontally.** Wide-column stores add nodes without downtime and shard automatically via consistent hashing.
- **The workload is time-series or IoT with append-heavy writes.** Writes arrive in timestamp order, older data is rarely updated, and compaction strategies such as TWCS are built for this shape.
- **Availability and partition tolerance matter more than strong consistency.** Cassandra favors availability by default, so the application must tolerate eventual consistency or explicitly request quorum reads.

## When not to use a wide-column database

Wide-column databases are the wrong choice when:

- **Queries filter on non-key attributes.** "Find all orders with status pending and total over $100" needs a full table scan or a secondary index, and both are expensive or limited. Use a relational database or a [search engine](./09-search-engines.md).
- **The data model is relational.** If queries naturally express as joins (customers, orders, products, inventory), a relational database handles them correctly and efficiently. Remodeling joins as denormalized wide-column tables is tedious and error-prone.
- **You need ad hoc analytics.** Analytical queries that aggregate across many rows and few columns are served far better by a columnar store (BigQuery, Redshift, DuckDB).
- **Strong consistency is required globally.** If concurrent writes to the same key must be serialized and no staleness is acceptable, a CP datastore (Postgres, Spanner, etcd) is safer.
- **The access patterns are unknown or will change often.** A wide-column schema built before the queries are known has to be rebuilt when new access patterns appear. Start with a relational database and migrate selectively when one access pattern proves it needs this.
- **The team is small and operational complexity must stay low.** Self-managed Cassandra or HBase needs expertise in compaction tuning, repair scheduling, and capacity planning. Use a managed service (Keyspaces, Bigtable) or a simpler datastore until the need is proven.

## The main systems compared

| Dimension            | Apache Cassandra                           | Apache HBase / Google Bigtable                          |
| -------------------- | ------------------------------------------ | ------------------------------------------------------- |
| Topology             | Leaderless, all nodes are peers            | Master-based, each region served by one server          |
| CAP                  | AP by default, tunable toward CP           | CP (strong consistency within a region)                 |
| Storage backend      | Local disk per node (LSM)                  | HBase on HDFS, Bigtable on Colossus                     |
| Column versioning    | LWW by write timestamp                     | Explicit cell timestamps, multi-version reads           |
| Cluster coordination | Gossip, no external coordinator            | ZooKeeper for HBase, Chubby for Bigtable                |
| Operational model    | Self-managed or managed (Keyspaces, Astra) | Managed (Bigtable) or self-managed (HBase on HDFS)      |
| Best fit             | High-throughput write workloads, AP-first  | Strong-consistency workloads needing Hadoop integration |

Bigtable is the original. Google published the paper in 2006 and it became the reference architecture. HBase is the open-source reimplementation on top of HDFS. Cassandra borrowed the data model from Bigtable and the partitioning and replication model from Amazon Dynamo, then removed the master by making all nodes equal.

For a deep walk through Cassandra's internals (compaction strategies, tunable consistency levels, gossip, and lightweight transactions), see [Cassandra internals](../08-deep-dives/04-cassandra.md).

## Interview talking points

- Name the **confusion between wide-column and columnar** immediately. Wide-column means key-routed rows with sparse columns (Cassandra, HBase), good for OLTP writes. Columnar means column-per-file storage (BigQuery, Redshift), good for OLAP aggregation. They are unrelated.
- The **access-pattern-first discipline** is the key shift from relational modeling. Every table serves one query, which means no joins, explicit denormalization, and a key schema designed around the query rather than the entity.
- The **partition key is both a routing key and a throughput ceiling**. A hot partition cannot be fixed by adding capacity. It requires redesigning the key to spread load.
- The **LSM storage engine** is why wide-column stores are write-fast: an append-only commit log, an in-memory memtable, sequential SSTable flushes, and background compaction. Contrast it with the B-tree's random in-place writes.
- **Tombstones are the delete tax**. They are removed only by compaction after the grace period. A time-bucketed table with time-window compaction avoids this by expiring whole SSTables.
- When asked to compare: Cassandra (AP, leaderless, Dynamo plus Bigtable) versus HBase and Bigtable (CP, master-based, pure Bigtable model).

## Reference materials

- [Bigtable: A Distributed Storage System for Structured Data (OSDI 2006)](https://research.google.com/archive/bigtable-osdi06.pdf)
- [Cassandra: A Decentralized Structured Storage System (LADIS 2009)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
- [Apache Cassandra Documentation: Data Modeling](https://cassandra.apache.org/doc/stable/cassandra/data_modeling/)
- [Designing Data-Intensive Applications by Martin Kleppmann (Chapter 3: Storage and Retrieval)](https://dataintensive.net/)
