# Data Storage

How data is modeled, stored, indexed, and verified on a single node, from data models down to storage engines.

## Contents

| Topic                                                        | Key Concepts                                                                                        |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| [Relational Databases](./01-relational-databases.md)         | Tables/keys/joins, ACID transactions, write-ahead logging, normalize vs denormalize                 |
| [Non-Relational Databases](./02-non-relational-databases.md) | Document/key-value/wide-column/graph stores, BASE vs ACID, secondary indexes                        |
| [SQL vs NoSQL](./03-sql-vs-nosql.md)                         | Decision framework, transaction scope, access patterns, polyglot persistence                        |
| [Database Indexes](./04-database-indexes.md)                 | B-tree, clustered vs secondary, composite/covering indexes, hash/bitmap/LSM                         |
| [LSM Trees](./05-lsm-trees.md)                               | Memtable, SSTables, compaction strategies, write/read/space amplification, B-tree comparison        |
| [Wide-Column Databases](./06-wide-column-databases.md)       | Wide-column vs columnar, sparse rows, access-pattern-first modeling, Cassandra vs HBase vs Bigtable |
| [Bloom Filters](./07-bloom-filters.md)                       | Membership testing, false-positive rate, sizing, cache-penetration protection                       |
| [Checksums](./08-checksums.md)                               | CRC and error detection, data-integrity verification, end-to-end integrity                          |
| [Distributed File Systems](./09-distributed-file-systems.md) | GFS/HDFS model, chunking, metadata, replication                                                     |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
