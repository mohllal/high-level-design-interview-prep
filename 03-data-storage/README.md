# Data Storage

How data is modeled, indexed, and stored: from choosing a data model, through the engines and structures that make reads and writes fast, to search, blobs, and files.

## Contents

### Data models

| Topic                                                        | Key Concepts                                                                                    |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [Relational Databases](./01-relational-databases.md)         | Tables, keys, and joins, ACID transactions, normalization and denormalization, how a query runs |
| [Non-Relational Databases](./02-non-relational-databases.md) | Document, key-value, wide-column, graph, and time-series stores, BASE, embedding vs referencing |
| [SQL vs NoSQL](./03-sql-vs-nosql.md)                         | Decision sequence, transaction scope, access patterns, polyglot persistence, migration cost     |

### Indexes and storage engines

| Topic                                                  | Key Concepts                                                                                                          |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| [Database Indexes](./04-database-indexes.md)           | Clustered vs secondary, composite indexes, hash, bitmap, and inverted indexes, cost model, planner choices            |
| [B-Trees](./05-b-trees.md)                             | Pages and fanout, B vs B+tree, page splits and merges, index bloat, key ordering, WAL and torn pages, latch coupling  |
| [Bloom Filters](./06-bloom-filters.md)                 | Membership testing, false-positive rate, sizing, cache penetration, storage engine read path                          |
| [LSM Trees](./07-lsm-trees.md)                         | Memtable and SSTables, compaction strategies, write, read, and space amplification, B-tree comparison                 |
| [Wide-Column Databases](./08-wide-column-databases.md) | Wide-column vs columnar, partition and clustering keys, access-pattern-first modeling, Cassandra vs HBase vs Bigtable |

### Search, blobs, and files

| Topic                                                        | Key Concepts                                                                                                      |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| [Search Engines](./09-search-engines.md)                     | Inverted index, text analysis, BM25 relevance, shards and segments, near-real-time refresh, syncing via CDC       |
| [Checksums](./10-checksums.md)                               | CRC and error detection, checksum vs hash vs MAC, end-to-end integrity                                            |
| [Object Storage](./11-object-storage.md)                     | Block vs file vs object, erasure coding, presigned and multipart uploads, storage classes, metadata in a database |
| [Distributed File Systems](./12-distributed-file-systems.md) | GFS and HDFS model, chunks, metadata server, pipelined replication, rack awareness, erasure coding                |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
