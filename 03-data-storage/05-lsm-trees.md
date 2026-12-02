---
title: "LSM trees in databases"
concepts:
  - log-structured-merge-tree
  - memtable-wal
  - sstable
  - compaction
  - write-read-space-amplification
  - bloom-filter
  - leveled-compaction
  - size-tiered-compaction
  - b-tree-vs-lsm
related:
  - 03-data-storage/01-relational-databases.md
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/04-database-indexes.md
  - 03-data-storage/06-wide-column-databases.md
  - 08-deep-dives/04-cassandra.md
  - 08-deep-dives/02-postgres.md
---

# LSM trees in databases

The Log-Structured Merge-Tree (LSM tree) is the storage engine architecture behind most write-heavy databases: Cassandra, HBase, Bigtable, RocksDB, LevelDB, ScyllaDB, TiKV, and InfluxDB all use it. It is also the reason these databases handle write-heavy workloads well while traditional relational databases do not.

This note covers the LSM tree as a storage engine — the problem it solves, how it works, the compaction strategies that differ across systems, and the amplification trade-offs that every design decision in this space is navigating.

## The problem: random writes on disk

Both spinning disks and SSDs have a fundamental asymmetry: **sequential I/O is far faster than random I/O**.

On a spinning disk, a random write requires a physical head seek (5–10ms). One hundred random 4KB writes is 500ms–1s of head movement. One hundred sequential 4KB writes to the same region is a fraction of a millisecond.

SSDs are faster but share the same asymmetry: they write in pages (4–16KB) and erase in blocks (many pages). Random writes cause write amplification inside the SSD's flash translation layer, wear cells unevenly, and reduce throughput compared to sequential writes.

A B-tree database (Postgres, MySQL, SQLite) performs **in-place updates**: when a row changes, the page containing it is read from disk, modified in memory, and written back. At high write rates, this scatters writes across the file — random I/O.

The LSM tree's answer: **never modify data in place**. Buffer all writes in memory, then flush them to disk sequentially in sorted files. The cost (reading and merging those files later) is paid in the background, not on the write path.

## The core components

### Write-ahead log (WAL)

Before any write touches the in-memory structure, it is appended to a **write-ahead log** — a sequential, append-only file on disk. If the process crashes before the in-memory data is flushed, the WAL is replayed on restart.

The WAL is append-only and never modified, so it is fast and durable. Writes are `fsync`-ed to the WAL based on a durability policy (always, per batch, or never — matching the same RPO trade-off as Postgres's `synchronous_commit`).

### Memtable

The active in-memory buffer. Every write is applied here after going to the WAL. The memtable is a **sorted data structure** — usually a skip list or a red-black tree — keyed by the data's natural sort key (row key in a wide-column store, or the indexed key in a general-purpose engine).

Reads check the memtable first: if the key is there, it is the most recent version and no disk access is needed.

When the memtable exceeds a size threshold (commonly 64–256MB), it is **frozen** — made read-only — and a new active memtable is started. The frozen memtable is flushed to disk asynchronously.

### SSTable (Sorted String Table)

A flushed memtable becomes an **SSTable**: an **immutable, sorted file on disk**. Once written, an SSTable is never modified. All subsequent writes go to the new active memtable and eventually create new SSTables.

An SSTable is not just a flat sorted list. It contains:

```plaintext
SSTable layout
├── Data blocks      — compressed, sorted key-value pairs
├── Index block      — one entry per data block: (first key, block offset)
├── Bloom filter     — probabilistic membership structure for the whole file
├── Meta block       — compression type, block sizes
└── Footer           — pointers to index and meta blocks
```

**Bloom filter**: each SSTable has one. Given a key, the bloom filter answers "definitely not in this file" or "maybe in this file" in O(1) with zero disk I/O. It is the primary mechanism for avoiding unnecessary disk seeks during reads. False negatives are impossible; false positives trigger a disk read that finds nothing.

**Index block**: the data blocks are compressed and not individually seekable. The index maps from a key to the offset of the block containing it. A read does: bloom filter check → index lookup → one block read.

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

Writes are acknowledged as soon as the WAL `fsync` succeeds (or on whatever durability policy is configured). The memtable write and all subsequent steps are in-memory or background — the client does not wait for them.

**Key property**: the write latency is bounded by the WAL append and memtable insert. Both are O(log N) in the memtable size (small and fast) plus the WAL fsync time. Write throughput scales with how fast you can append to a file, not how fast you can seek across one.

**Deletes** are not removals. A delete writes a **tombstone** — a special marker for the key — into the memtable and WAL. The tombstone propagates into SSTables and suppresses the key's value during reads and compaction until the tombstone itself is eventually purged.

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

For each SSTable, the bloom filter is checked first (in memory, O(1)). If negative, skip that SSTable. If positive, do the index lookup and one block read. Results from all sources are merged: the version with the highest timestamp (or sequence number) wins.

**Read amplification** is the LSM tree's main cost. With many SSTables at multiple levels, a read in the worst case touches:

- 1 memtable (in memory)
- N SSTables across all levels (disk reads for those that pass the bloom filter)

Compaction is the mechanism that keeps this bounded — by merging SSTables into fewer, larger ones. The read cost is directly tied to how well compaction keeps up with writes.

## Compaction

Compaction is the background process that merges SSTables, removes obsolete versions, and enforces the invariants that make reads efficient.

Without compaction: every write creates a new SSTable, reads must check every file ever written, deleted data is never reclaimed, and duplicate versions accumulate for every updated key.

With compaction: stale versions are removed, tombstones past their grace period are purged, and files are merged into a structure where reads touch a bounded number of files.

Compaction strategies differ in how they arrange SSTables and what they optimize for.

### The amplification triad

Every compaction strategy is navigating three amplification factors simultaneously:

| Factor                  | Definition                                           | Who pays the price             |
| ----------------------- | ---------------------------------------------------- | ------------------------------ |
| **Write amplification** | Bytes written to disk / bytes written by application | Disk write bandwidth, SSD life |
| **Read amplification**  | Disk reads required for one logical read             | Read latency, IOPS             |
| **Space amplification** | Bytes on disk / bytes of live data                   | Storage cost                   |

No strategy wins on all three. The choice is which amplification to minimize for the target workload.

### Size-Tiered Compaction (STCS)

The simplest strategy. SSTables are grouped by size; when enough SSTables of similar size accumulate, they are merged into one larger SSTable.

```plaintext
Level 0: [4MB] [4MB] [4MB] [4MB]  →  compact into one 16MB
Level 1: [16MB] [16MB] ...        →  compact into one 64MB
Level 2: [64MB] ...
```

- **Write amplification: low** — each byte is rewritten on average once per level.
- **Read amplification: high** — before compaction, many same-size files overlap; a read may check all of them. After compaction, only the merged file matters for that level.
- **Space amplification: high** — during compaction, both input files and the new output exist simultaneously. With a large compaction, transient disk usage can be 2× the data size.

STCS is Cassandra's default and the best fit for **write-heavy workloads where read latency is not the primary concern**.

### Leveled Compaction (LCS / LevelDB)

RocksDB's default strategy. SSTables are organized into levels (L0, L1, L2, ...), with a fixed size per level and a size ratio between levels (commonly 10×). The key invariant: **at L1 and above, SSTables within the same level have non-overlapping key ranges**. A read at Ln needs to check at most one file at that level.

```plaintext
L0: 4 SSTables (can overlap — flushed directly from memtable)
L1: 10 non-overlapping SSTables, total 10MB
L2: 100 non-overlapping SSTables, total 100MB
L3: 1000 non-overlapping SSTables, total 1GB
```

When L0 reaches a threshold, files are compacted down into L1, maintaining the non-overlap invariant. When L1 exceeds its size budget, the oldest/most-compacted file is merged with the overlapping files at L2, and so on.

- **Write amplification: high** — a byte written to L0 may be rewritten O(levels) times as it migrates down.
- **Read amplification: low** — a read checks at most one file per level plus all L0 files. Total: O(levels), typically 5–7 files maximum.
- **Space amplification: low** — at any level, files do not overlap, so there is minimal duplication of live data.

LCS is the right choice for **read-heavy workloads** where consistent read latency matters more than write throughput. Cassandra's LCS mirrors this design.

### Time-Window Compaction (TWCS)

Designed for **time-series workloads** with monotonically increasing write timestamps and TTL-based data expiry. Data is segmented into time windows; writes within the same window compact together using STCS, and windows are never merged across time boundaries.

```plaintext
Window: 2024-01-01 → [SST-1] [SST-2] [SST-3]  →  compact to [SST-merged-jan01]
Window: 2024-01-02 → [SST-4] [SST-5]           →  compact to [SST-merged-jan02]
Window: 2024-01-03 → still accumulating...
```

When all data in a window has passed its TTL, the entire SSTable is dropped — no tombstone scanning, no partial compaction, just a file delete.

- **Write amplification: very low** — data is compacted once within its window, then never touched again.
- **Read amplification: low for recent data, higher for historical** — recent windows are small and compact; older windows are merged.
- **Space amplification: low** — expired data is reclaimed at window granularity.

TWCS is catastrophic if writes are out of order across windows (a late-arriving event goes into an old window, triggering cross-window compaction). It assumes monotonically increasing timestamps.

### FIFO Compaction

The simplest strategy for caches or logs with bounded retention: SSTables are kept in arrival order. When total size exceeds the configured limit, the oldest SSTable is deleted. No merging, no tombstone handling.

Appropriate only when the full dataset is expendable and the data is naturally time-ordered.

## B-tree vs LSM tree

The two dominant storage engine architectures each optimize for different workloads:

| Dimension         | B-tree (Postgres, MySQL InnoDB, SQLite)                          | LSM tree (Cassandra, RocksDB, HBase)                                   |
| ----------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Write path        | In-place update of disk pages; random I/O                        | Sequential append to WAL + memtable; random I/O deferred to compaction |
| Read path         | O(log N) tree traversal; one or few disk reads for a key         | Memtable + bloom filter + SSTable(s); amplified by SSTable count       |
| Write throughput  | Limited by random I/O on the write path                          | High; bounded by WAL fsync rate and memtable size                      |
| Read latency      | Predictable; stable B-tree height                                | Variable; depends on compaction health                                 |
| Space usage       | Roughly 1× live data (some fragmentation/bloat from dead tuples) | 1.1–2× depending on compaction strategy and in-flight compaction       |
| Delete cost       | Mark row as dead; VACUUM reclaims space                          | Tombstone on write; purged at compaction after grace period            |
| Update semantics  | In-place; old version replaced                                   | New version appended; old version visible until compaction             |
| Secondary indexes | B-tree indexes are updated synchronously on write                | Secondary indexes are async or application-managed                     |
| Transactions      | Native; MVCC with undo/redo logs                                 | Varies by system; typically single-key atomic or external 2PC          |
| Best workload     | Mixed read-write OLTP, complex queries, joins                    | Write-heavy, append-mostly, time-series, key-routed reads              |

A key observation: for **read-heavy OLTP with predictable access patterns**, a B-tree with a warm buffer pool often beats an LSM tree. The B-tree's main read costs (tree traversal and disk I/O) are largely eliminated by the page cache when the working set fits in memory. An LSM tree's bloom filters and multi-level read must still check each level on a cache miss.

For **write-heavy workloads** at scale — where the write rate saturates the B-tree's random I/O capacity — the LSM tree wins decisively.

## Operational considerations

### Compaction lag

If writes outpace compaction, L0 files accumulate faster than they compact into L1. The system may **stall writes** (rate-limit the write path) or trigger an emergency compaction. Monitoring compaction throughput relative to write throughput is a primary health signal for LSM-tree databases.

### Tombstone accumulation

A workload with heavy deletes or frequent updates to the same key creates many tombstones and stale versions. If compaction does not keep up, reads must traverse these before finding the live value. In Cassandra, a query across a partition with millions of tombstones can hit configurable thresholds and return an error.

The design fix: match the compaction strategy to the workload's deletion and update pattern. TWCS avoids tombstone accumulation for time-series; LCS reduces it for general workloads; application-side TTLs can be preferred over explicit deletes.

### Space amplification during compaction

Compaction is an I/O-intensive operation. During a size-tiered compaction of large files, the temporary disk usage can reach 2× the files being compacted. Capacity planning must account for this. Some systems (RocksDB) support compaction throttling to limit the impact on foreground reads and writes.

### Tuning bloom filters

Bloom filter false positive rate is controlled by the number of hash functions and the bits per key. A typical setting is 10 bits per key, giving roughly a 1% false positive rate. Reducing false positives to 0.1% requires about 14 bits per key — a 40% memory increase in the filter. The right trade-off depends on the read-miss ratio for the workload.

## Real-world systems

| System        | Compaction strategy (default) | Built on                    | Key use cases                                               |
| ------------- | ----------------------------- | --------------------------- | ----------------------------------------------------------- |
| **RocksDB**   | Leveled (LCS)                 | Purpose-built LSM library   | Embedded storage engine; used by TiKV, MyRocks, CockroachDB |
| **LevelDB**   | Leveled                       | Purpose-built LSM library   | Predecessor to RocksDB; embedded use cases                  |
| **Cassandra** | STCS (default) / LCS / TWCS   | Custom LSM per node         | Wide-column; high-write distributed store                   |
| **HBase**     | STCS-style                    | HDFS-backed SSTables        | Wide-column; Hadoop ecosystem                               |
| **Bigtable**  | Custom (not public)           | Colossus (GFS)              | Google's managed wide-column store                          |
| **ScyllaDB**  | STCS / ICS (Incremental)      | Custom C++ LSM              | Cassandra-compatible; lower GC latency                      |
| **TiKV**      | Leveled (via RocksDB)         | RocksDB                     | Distributed KV layer under TiDB                             |
| **InfluxDB**  | TWCS-inspired                 | Custom TSM (Time-Struct.)   | Time-series; metrics and observability                      |
| **Pebble**    | Leveled                       | Purpose-built (CockroachDB) | CockroachDB's storage engine                                |

RocksDB deserves special attention: it is the most widely deployed LSM tree implementation, used as the storage engine for dozens of databases rather than as an end-user product. If a system says "we built on RocksDB," the LSM internals described here apply directly.

## Interview talking points

- LSM trees convert **random writes to sequential writes** by buffering in memory (memtable) and flushing immutable sorted files (SSTables) to disk. The cost is paid in background compaction, not on the write path.
- The three amplifications — **write, read, and space** — are the trade-off space. No strategy wins all three. STCS minimizes write amplification; LCS minimizes read and space amplification; TWCS minimizes both for monotonic time-series. Know which workload needs which.
- **Bloom filters** are what make reads viable on many SSTables: check the filter before touching the file. A false negative is impossible; a false positive causes one wasted disk read.
- **Tombstones** are the delete tax: they accumulate until compaction runs past the grace period. Heavy-delete workloads must be matched to the right compaction strategy.
- **Compaction lag** is the operational health metric for LSM-tree databases. If writes outrun compaction, reads degrade and the system may stall.
- When comparing with B-trees: B-tree wins for **read-heavy OLTP with a warm cache** (the working set fits in memory, so tree traversal is in-memory). LSM wins for **write-heavy, append-mostly** workloads where the write rate saturates random I/O.
- Name concrete systems: RocksDB (most widely embedded), Cassandra (wide-column production use), InfluxDB (time-series), TiKV (distributed KV). Knowing which system uses which strategy (LCS vs STCS) demonstrates understanding beyond the textbook.

## Reference materials

- [The Log-Structured Merge-Tree (LSM-Tree) — O'Neil et al. (1996)](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [LevelDB Implementation Notes](https://github.com/google/leveldb/blob/main/doc/impl.md)
- [RocksDB Documentation — Compaction](https://github.com/facebook/rocksdb/wiki/Compaction)
- [Designing Data-Intensive Applications — Martin Kleppmann (Chapter 3: Storage and Retrieval)](https://dataintensive.net/)
- [Bigtable: A Distributed Storage System for Structured Data (OSDI 2006)](https://research.google.com/archive/bigtable-osdi06.pdf)
