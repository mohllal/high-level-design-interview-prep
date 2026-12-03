---
title: "LSM trees in databases"
concepts:
  - log-structured-merge-tree
  - memtable-and-sstable
  - compaction-strategies
  - write-read-space-amplification
  - b-tree-vs-lsm
related:
  - 03-data-storage/05-b-trees.md
  - 03-data-storage/04-database-indexes.md
  - 03-data-storage/06-bloom-filters.md
  - 03-data-storage/08-wide-column-databases.md
  - 08-deep-dives/04-cassandra.md
---

# LSM trees in databases

The Log-Structured Merge-Tree (LSM tree) is the storage engine architecture behind most write-heavy databases. Cassandra, HBase, Bigtable, RocksDB, LevelDB, ScyllaDB, TiKV, and InfluxDB all use it. It is also the reason these databases handle write-heavy workloads well while traditional relational databases do not.

This note covers the LSM tree as a storage engine: the problem it solves, how it works, the compaction strategies that differ across systems, and the amplification trade-offs that every design decision in this space is navigating.

## The problem: random writes on disk

Both spinning disks and SSDs have a fundamental asymmetry: **sequential I/O is far faster than random I/O**.

On a spinning disk, a random write requires a physical head seek (5-10 ms). One hundred random 4 KB writes cost 0.5 to 1 second of head movement. One hundred sequential 4 KB writes to the same region take a fraction of a millisecond.

SSDs are faster but share the same asymmetry. They write in pages (4-16 KB) and erase in blocks of many pages. Random writes cause write amplification inside the SSD's flash translation layer, wear cells unevenly, and reduce throughput compared to sequential writes.

A B-tree database (Postgres, MySQL, SQLite) performs **in-place updates**. When a row changes, the page containing it is read from disk, modified in memory, and written back. At high write rates, this scatters writes across the file, which is random I/O.

The LSM tree's answer is to **never modify data in place**. Buffer all writes in memory, then flush them to disk sequentially in sorted files. The cost (reading and merging those files later) is paid in the background, not on the write path.

## The core components

### Write-ahead log (WAL)

Before any write touches the in-memory structure, it is appended to a **write-ahead log**, a sequential, append-only file on disk. If the process crashes before the in-memory data is flushed, the WAL is replayed on restart.

The WAL is append-only and never modified, so it is fast and durable. Writes are `fsync`-ed to the WAL based on a durability policy (always, per batch, or never). That is the same RPO trade-off as Postgres's `synchronous_commit`.

### Memtable

The memtable is the active in-memory buffer. Every write is applied here after going to the WAL. It is a **sorted data structure**, usually a skip list or a red-black tree, keyed by the data's natural sort key (the row key in a wide-column store, or the indexed key in a general-purpose engine).

Reads check the memtable first. If the key is there, it is the most recent version and no disk access is needed.

When the memtable exceeds a size threshold (commonly 64-256 MB), it is **frozen** (made read-only) and a new active memtable is started. The frozen memtable is flushed to disk asynchronously.

### SSTable (Sorted String Table)

A flushed memtable becomes an **SSTable**: an **immutable, sorted file on disk**. Once written, an SSTable is never modified. All subsequent writes go to the new active memtable and eventually create new SSTables.

An SSTable is not just a flat sorted list. It contains:

```plaintext
SSTable layout
+-- Data blocks      compressed, sorted key-value pairs
+-- Index block      one entry per data block: (first key, block offset)
+-- Bloom filter     probabilistic membership structure for the whole file
+-- Meta block       compression type, block sizes
+-- Footer           pointers to the index and meta blocks
```

**Bloom filter**: Each SSTable has one. Given a key, the [bloom filter](./06-bloom-filters.md) answers "definitely not in this file" or "maybe in this file" in O(1) with zero disk I/O. It is the primary mechanism for avoiding unnecessary disk seeks during reads. False negatives are impossible, and a false positive only triggers a disk read that finds nothing.

**Index block**: The data blocks are compressed and not individually seekable. The index maps a key to the offset of the block containing it. A read therefore does a bloom filter check, then an index lookup, then one block read.

## Write path

```mermaid
graph LR
    W[Write] --> WAL[WAL<br/>sequential append<br/>fsync on policy]
    W --> MT[Active memtable<br/>sorted, in-memory]
    MT -->|memtable full| Frozen[Frozen memtable]
    Frozen -->|background flush| L0[Level 0 SSTables<br/>one per flush]
    L0 -->|compaction| L1[Level 1 SSTables]
    L1 -->|compaction| L2[Level 2 SSTables]
```

Writes are acknowledged as soon as the WAL `fsync` succeeds (or according to whatever durability policy is configured). The memtable write and all subsequent steps happen in memory or in the background, so the client does not wait for them.

**Key property**: Write latency is bounded by the WAL append and the memtable insert. The insert is O(log N) in the memtable size (small and fast), plus the WAL fsync time. Write throughput scales with how fast you can append to a file, not how fast you can seek across one.

**Deletes** are not removals. A delete writes a **tombstone**, a special marker for the key, into the memtable and WAL. The tombstone propagates into SSTables and suppresses the key's value during reads and compaction until the tombstone itself is eventually purged.

## Read path

A read must check every place a key might exist: the active memtable, frozen memtables, and all SSTables at every level.

```mermaid
graph LR
    R[Read key K] --> MT[Memtable<br/>most recent]
    R --> BF["Bloom filter check<br/>(each SSTable, cheap)"]
    BF -->|maybe| IDX[Index block<br/>offset lookup]
    IDX --> DB[Data block<br/>one disk read]
    MT --> Merge[Merge results<br/>highest timestamp wins]
    DB --> Merge
```

For each SSTable, the bloom filter is checked first (in memory, O(1)). If it says no, that SSTable is skipped. If it says maybe, the engine does the index lookup and one block read. Results from all sources are merged, and the version with the highest timestamp (or sequence number) wins.

**Read amplification** is the LSM tree's main cost. With many SSTables at multiple levels, a read in the worst case touches:

- 1 memtable (in memory)
- N SSTables across all levels (disk reads for those that pass the bloom filter)

Compaction is the mechanism that keeps this bounded, by merging SSTables into fewer, larger ones. The read cost is directly tied to how well compaction keeps up with writes.

## Compaction

Compaction is the background process that merges SSTables, removes obsolete versions, and enforces the invariants that make reads efficient.

Without compaction, every flush creates a new SSTable, reads must check every file ever written, deleted data is never reclaimed, and duplicate versions accumulate for every updated key.

With compaction, stale versions are removed, tombstones past their grace period are purged, and files are merged into a structure where reads touch a bounded number of files.

Compaction strategies differ in how they arrange SSTables and what they optimize for.

### The amplification triad

Every compaction strategy is navigating three amplification factors at the same time:

| Factor                  | Definition                                           | Who pays the price             |
| ----------------------- | ---------------------------------------------------- | ------------------------------ |
| **Write amplification** | Bytes written to disk / bytes written by application | Disk write bandwidth, SSD life |
| **Read amplification**  | Disk reads required for one logical read             | Read latency, IOPS             |
| **Space amplification** | Bytes on disk / bytes of live data                   | Storage cost                   |

No strategy wins on all three. The choice is which amplification to minimize for the target workload.

### Size-Tiered Compaction (STCS)

The simplest strategy. SSTables are grouped by size, and when enough SSTables of similar size accumulate, they are merged into one larger SSTable.

```plaintext
Tier 0: [4MB] [4MB] [4MB] [4MB]   ->  compact into one 16MB
Tier 1: [16MB] [16MB] ...         ->  compact into one 64MB
Tier 2: [64MB] ...
```

- **Write amplification is low**: Each byte is rewritten roughly once per tier
- **Read amplification is high**: Before compaction, many same-size files overlap in key range, so a read may check all of them
- **Space amplification is high**: During compaction, both the input files and the new output exist at once. With a large compaction, transient disk usage can reach 2x the data size

STCS is Cassandra's default and the best fit for **write-heavy workloads where read latency is not the primary concern**.

### Leveled Compaction (LCS / LevelDB)

This is RocksDB's default strategy. SSTables are organized into levels (L0, L1, L2, and so on), each with a size budget and a fixed ratio between levels (commonly 10x). The key invariant is that **at L1 and above, SSTables within the same level have non-overlapping key ranges**. A read at any level from L1 down therefore checks at most one file.

```plaintext
key range:   a ................................................. z

L0     [a......m]   [c.........q]   [f....k]   [b...........x]     flushed memtables, ranges overlap
                                                                   (a read may check all of them)

L1     [a....e][f....j][k....o][p....t][u....z]                    10 MB, no overlap
                                                                   (a read checks one file)

L2     [a.b][c.d][e.f][g.h][i.j] ... [w.x][y.z]                    100 MB, no overlap
                                                                   (a read checks one file)

L3     ... 1 GB, no overlap ...
```

When L0 reaches a file-count threshold, its files are merged into L1 while keeping L1 non-overlapping. When L1 exceeds its size budget, one of its files is merged with the overlapping files at L2, and so on down the levels.

- **Write amplification is high**: A byte written to L0 may be rewritten once per level as it migrates down, and each merge into the next level rewrites the overlapping files there too
- **Read amplification is low**: A read checks all L0 files plus at most one file per level below, typically 5-7 files in total
- **Space amplification is low**: Files within a level do not overlap, so there is little duplication of live data

LCS is the right choice for **read-heavy workloads** where consistent read latency matters more than write throughput. Cassandra's LCS mirrors this design.

### Time-Window Compaction (TWCS)

TWCS is designed for **time-series workloads** with monotonically increasing write timestamps and TTL-based expiry. Data is segmented into time windows. Writes within the same window are compacted together using STCS, and windows are never merged across time boundaries.

```plaintext
Window 2024-01-01:  [SST-1] [SST-2] [SST-3]   ->  compact to [SST-merged-jan01]
Window 2024-01-02:  [SST-4] [SST-5]           ->  compact to [SST-merged-jan02]
Window 2024-01-03:  still accumulating ...
```

When all data in a window has passed its TTL, the entire SSTable is dropped. There is no tombstone scanning and no partial compaction, just a file delete.

- **Write amplification is very low**: Data is compacted once within its window, then never touched again
- **Read amplification is low for recent data**: Recent windows are small and compact, while reads that span many windows touch more files
- **Space amplification is low**: Expired data is reclaimed a whole window at a time

TWCS is catastrophic if writes arrive out of order across windows. A late-arriving event lands in an old window and forces cross-window compaction, because the strategy assumes timestamps only move forward.

### FIFO Compaction

The simplest strategy, for caches or logs with bounded retention. SSTables are kept in arrival order, and when total size exceeds the configured limit, the oldest SSTable is deleted. There is no merging and no tombstone handling.

It is appropriate only when the whole dataset is expendable and naturally time-ordered.

## B-tree vs LSM tree

The two dominant storage engine architectures each optimize for different workloads:

| Dimension         | B-tree (Postgres, MySQL InnoDB, SQLite)                  | LSM tree (Cassandra, RocksDB, HBase)                                  |
| ----------------- | -------------------------------------------------------- | --------------------------------------------------------------------- |
| Write path        | In-place update of disk pages, so random I/O             | Sequential append to WAL and memtable, random I/O deferred            |
| Read path         | O(log N) tree traversal, one or a few disk reads per key | Memtable, bloom filters, then SSTables, amplified by SSTable count    |
| Write throughput  | Limited by random I/O on the write path                  | High, bounded by WAL fsync rate and memtable size                     |
| Read latency      | Predictable, since the tree height is stable             | Variable, depends on compaction health                                |
| Space usage       | Roughly 1x live data, plus fragmentation and dead tuples | 1.1x to 2x, depending on compaction strategy and in-flight compaction |
| Delete cost       | Mark the row dead, and VACUUM reclaims space             | Tombstone on write, purged at compaction after a grace period         |
| Update semantics  | In place, old version replaced                           | New version appended, old version kept until compaction               |
| Secondary indexes | Updated synchronously on write                           | Asynchronous or application-managed                                   |
| Transactions      | Native, MVCC with undo or redo logs                      | Varies by system, typically single-key atomic or external 2PC         |
| Best workload     | Mixed read-write OLTP, complex queries, joins            | Write-heavy, append-mostly, time-series, key-routed reads             |

For **read-heavy OLTP with predictable access patterns**, a B-tree with a warm buffer pool often beats an LSM tree. The B-tree's read costs (tree traversal and disk I/O) mostly disappear when the working set fits in memory. An LSM tree must still consult bloom filters and possibly several levels on every cache miss.

For **write-heavy workloads at scale**, where the write rate saturates a B-tree's random I/O capacity, the LSM tree wins decisively. See [B-trees](./05-b-trees.md) for the B-tree side in detail.

## Operational considerations

### Compaction lag

If writes outpace compaction, L0 files accumulate faster than they are merged into L1. The engine may then **stall writes** (rate-limit the write path) or trigger an emergency compaction. Compaction throughput relative to write throughput is a primary health signal for LSM-tree databases.

### Tombstone accumulation

A workload with heavy deletes or frequent updates to the same key creates many tombstones and stale versions. If compaction does not keep up, reads must step over them before finding the live value. In Cassandra, a query across a partition with millions of tombstones can hit configurable thresholds and return an error.

The design fix is to match the compaction strategy to the workload's delete and update pattern. TWCS avoids tombstone accumulation for time-series, LCS reduces it for general workloads, and application-side TTLs are often better than explicit deletes.

### Space amplification during compaction

Compaction is I/O-intensive. During a size-tiered compaction of large files, temporary disk usage can reach 2x the files being compacted, and capacity planning must account for it. Some systems (RocksDB among them) can throttle compaction to limit the impact on foreground reads and writes.

### Tuning bloom filters

The false positive rate is controlled by the bits per key and the number of hash functions. A typical setting is 10 bits per key, which gives roughly a 1% false positive rate. Reducing it to 0.1% needs about 14-15 bits per key, roughly 40-50% more filter memory. The right trade-off depends on how many reads look up keys that are not there. See [bloom filters](./06-bloom-filters.md) for the sizing math.

## Real-world systems

| System        | Default compaction          | Built on                      | Key use cases                                         |
| ------------- | --------------------------- | ----------------------------- | ----------------------------------------------------- |
| **RocksDB**   | Leveled                     | Purpose-built LSM library     | Embedded storage engine for TiKV, MyRocks, and others |
| **LevelDB**   | Leveled                     | Purpose-built LSM library     | Predecessor to RocksDB, embedded use cases            |
| **Cassandra** | Size-tiered (LCS, TWCS too) | Custom LSM per node           | Wide-column, high-write distributed store             |
| **HBase**     | Size-tiered style           | SSTable-like files on HDFS    | Wide-column, Hadoop ecosystem                         |
| **Bigtable**  | Not publicly documented     | Colossus (successor to GFS)   | Google's managed wide-column store                    |
| **ScyllaDB**  | Size-tiered or incremental  | Custom C++ LSM                | Cassandra-compatible, lower GC latency                |
| **TiKV**      | Leveled (via RocksDB)       | RocksDB                       | Distributed key-value layer under TiDB                |
| **InfluxDB**  | Time-structured merge tree  | Custom TSM engine             | Time-series metrics and observability                 |
| **Pebble**    | Leveled                     | Purpose-built for CockroachDB | CockroachDB's storage engine                          |

RocksDB deserves special attention. It is the most widely deployed LSM tree implementation, used as the storage engine inside many databases rather than as an end-user product. If a system says "we built on RocksDB," the internals described here apply directly.

## Interview talking points

- LSM trees convert **random writes into sequential writes** by buffering in memory (the memtable) and flushing immutable sorted files (SSTables). The cost is paid in background compaction, not on the write path.
- The three amplifications (**write, read, and space**) are the trade-off space, and no strategy wins all three. STCS minimizes write amplification, LCS minimizes read and space amplification, and TWCS keeps all three low for monotonic time-series. Say which workload needs which.
- **Bloom filters** make reads viable across many SSTables. Check the filter before touching the file. A false negative is impossible, and a false positive costs one wasted disk read.
- **Tombstones** are the delete tax. They accumulate until compaction runs past the grace period, so heavy-delete workloads must be matched to the right compaction strategy.
- **Compaction lag** is the operational health metric. If writes outrun compaction, reads degrade and the engine may stall writes.
- Against B-trees: a B-tree wins for **read-heavy OLTP with a warm cache**, and an LSM tree wins for **write-heavy, append-mostly** workloads where the write rate saturates random I/O.
- Name concrete systems: RocksDB (most widely embedded), Cassandra (wide-column), InfluxDB (time-series), TiKV (distributed key-value). Knowing which uses which compaction strategy shows understanding beyond the textbook.

## Reference materials

- [The Log-Structured Merge-Tree (LSM-Tree), O'Neil et al. (1996)](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [LevelDB Implementation Notes](https://github.com/google/leveldb/blob/main/doc/impl.md)
- [RocksDB Documentation: Compaction](https://github.com/facebook/rocksdb/wiki/Compaction)
- [Designing Data-Intensive Applications by Martin Kleppmann (Chapter 3: Storage and Retrieval)](https://dataintensive.net/)
- [Bigtable: A Distributed Storage System for Structured Data (OSDI 2006)](https://research.google.com/archive/bigtable-osdi06.pdf)
