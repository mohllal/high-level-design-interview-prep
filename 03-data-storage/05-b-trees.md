---
title: "B-trees"
concepts:
  - b-tree-vs-b-plus-tree
  - fanout-and-tree-height
  - page-splits-and-merges
  - index-bloat-and-fillfactor
  - key-ordering-and-insert-patterns
  - write-ahead-logging-for-pages
  - latch-coupling
related:
  - 03-data-storage/04-database-indexes.md
  - 03-data-storage/07-lsm-trees.md
  - 03-data-storage/01-relational-databases.md
  - 08-deep-dives/01-postgres.md
---

# B-trees

The B-tree is the data structure behind almost every relational database index, and behind the table itself in engines like InnoDB and SQLite. It has been the default for decades because it does one thing extremely well: it keeps keys sorted on disk while answering lookups, range scans, and ordered reads in a handful of page reads, no matter how large the table grows.

This note covers how a B-tree is laid out, why it stays so shallow, what happens on insert and delete, how it survives crashes and concurrent writers, and where it loses to the alternative, the [LSM tree](./07-lsm-trees.md). How indexes are used by queries (composite keys, covering indexes, the planner) is covered in [database indexes](./04-database-indexes.md).

## The problem: sorted data on a block device

A binary search tree is the textbook answer to "keep keys sorted and find one quickly". It is a poor answer on disk.

- **Each node holds one key**, so a tree of a billion keys is about 30 levels deep
- **Each level is a separate read**, and on disk a read is a whole page (4 to 16 KB), not one key
- **30 random page reads per lookup** is far too slow, even on an SSD

The B-tree fixes this by matching the node to the unit of I/O. **Each node is one page**, and a page holds hundreds of keys. The tree becomes very wide and very short, so a lookup touches only a few pages.

```plaintext
binary tree (fanout 2)                 B-tree (fanout ~500)

        [k]                             [ k1 | k2 | k3 | ... | k499 ]
       /   \                           /    |    |    |         \
     [k]   [k]                      (500 children, each a full page)
     / \   / \
   ...30 levels deep...             3 to 4 levels for a billion keys
```

## B-tree vs B+tree

The original B-tree stores keys and their values (or row pointers) in every node, internal and leaf. Almost every database actually uses the **B+tree** variant, and "B-tree index" in everyday usage means a B+tree.

- **Internal nodes hold only separator keys and child pointers.** No values. That makes them smaller, so more of them fit in a page, which raises fanout
- **All values live in the leaves.** Every lookup ends at a leaf, so lookup cost is uniform
- **Leaves are linked in key order.** A range scan finds its starting leaf once and then walks sideways along the chain, never going back up the tree

```plaintext
                 [Root page: 50 | 90]
                  /      |         \
            [20 | 40]  [70]    [100 | 120]
              /          |            \
    [10,20,30,40] --> [50,60,70] --> [90,100,110,120]
         leaf             leaf              leaf
    (leaves hold the keys and row pointers, and link to the next leaf)
```

## Lookups and range scans

A lookup for key `65` walks the root `[50 | 90]` and picks the middle child (50 <= 65 < 90). The node `[70]` sends it left (65 < 70). It reaches the leaf `[50, 60, 70]` and finds that 65 is not there. That is three page reads regardless of how many rows the table has, as long as the tree stays this shallow.

A range scan such as `WHERE key BETWEEN 55 AND 105` does one lookup to find the leaf containing 55, then follows the leaf chain to the right, reading `[50, 60, 70]` and then `[90, 100, 110, 120]`, and stops at the first key above 105. The cost is one descent plus one read per leaf in the range.

That leaf chain is also why a B+tree can return rows in sorted order without sorting. `ORDER BY key LIMIT 20` reads the first leaves of the range and stops.

## Why B-trees stay shallow

Each node is a page, often 8 KB (Postgres) or 16 KB (InnoDB). Fanout, the number of child pointers that fit in one internal page, is usually in the hundreds, because a key and a pointer are small next to a whole page.

With a conservative fanout of 100 and about 100 rows per leaf page:

```plaintext
level       pages at this level     rows reachable
root        1
internal    ~100
internal    ~10,000
leaves      ~1,000,000              ~100,000,000
```

Three hops from root to leaf reach **100 million rows** in a 4-level tree. Real fanout is usually higher, since a narrow integer key fits 500 or more entries in an 8 KB page. A table with a few hundred million rows is typically 3 or 4 levels deep, and growing to a billion rows costs at most one more level.

Height grows **logarithmically** with row count, with a very large base. The upper levels are small (a few thousand pages at most), so they stay in the database's buffer cache. In practice most lookups pay for exactly one uncached read: the leaf.

## Inserts and page splits

An insert descends to the correct leaf and adds the key there, keeping the leaf sorted. If the leaf has room, that is the end: **one page written**.

If the leaf is full, it **splits**. Half the keys move to a new page, and the smallest key of the new right page is copied up into the parent as a new separator.

```plaintext
Before (leaf capacity 4, already full):

                    parent: [ 20 | 40 ]
                                |
                      leaf: [ 10, 20, 30, 40 ]

Insert 25. The leaf would hold 5 keys, one over capacity, so it splits:

                  parent: [ 20 | 30 | 40 ]
                            /         \
               leaf: [ 10, 20, 25 ]   leaf: [ 30, 40 ]
```

That split writes **three pages**: the two leaves, plus the parent with its new separator. The new leaf is also linked into the leaf chain so range scans still walk forward correctly.

If the parent has no room for the new separator, it splits too, and pushes a separator up to its own parent. When the split cascade reaches the root, the root splits and a new root is created above it. **That is the only way a B-tree grows taller**, and it is why every leaf is always at the same depth: the tree grows at the top, not at the bottom.

Splits are rare in absolute terms. Most inserts land in a leaf with room to spare and touch only that one page.

## Deletes, merges, and bloat

Deleting a key removes it from its leaf. In the textbook algorithm, a leaf that drops below half full either **borrows** keys from a sibling or **merges** with it, and the parent loses a separator. Merges can cascade upward the same way splits do.

Real engines are lazier. Merging costs writes and locking, and the space is often about to be reused by new inserts, so many engines leave underfull pages in place and only reclaim pages that become completely empty.

Postgres goes further: a deleted row's index entry stays until `VACUUM` removes it, because concurrent transactions may still need to see the old row (see [concurrency control](../04-distributed-systems/09-concurrency-control.md#mvcc)).

The result over time is a **bloated index**: half-empty pages scattered through the tree, so the index is larger than its data, fewer useful keys fit in cache, and range scans read more pages than they should. The remedies:

- **Routine cleanup**: `VACUUM` in Postgres, purge in InnoDB, so dead entries are removed and their space reused
- **Rebuild**: `REINDEX` or `OPTIMIZE TABLE` writes a fresh, dense index. Expensive, and usually done online with a concurrent variant
- **Fillfactor**: Deliberately leave free space in each page when the index is built (for example 90% full). It costs some density up front, but updates and inserts land in existing pages instead of splitting them

## Key choice and insert patterns

Where new keys land in the tree matters as much as how many there are.

```plaintext
sequential keys (bigserial, time-ordered ULID or UUIDv7)

    [ ... full ... ][ ... full ... ][ ... full ... ][ new keys land here --> ]
                                                     only the rightmost leaf is hot

random keys (UUIDv4)

    [ x  .  x  . ][ .  x  .  x ][ x  .  .  x ][ .  x  x  . ]
       new keys land in every leaf, so every leaf must be in cache, and pages split everywhere
```

- **Random keys** spread inserts across the whole tree. Every leaf must be cached to absorb writes, pages split all over the index and end up about half full, and in a clustered table (InnoDB) the rows themselves are scattered. Write throughput drops sharply once the index no longer fits in memory
- **Sequential keys** append at the right edge. Splits happen only at the end, pages stay full, and the working set is tiny. This is why time-ordered IDs (UUIDv7, ULID, Snowflake-style IDs) are preferred over UUIDv4 as primary keys
- **The catch with sequential keys** is contention. Under very high concurrent insert rates, every writer wants the same rightmost leaf, and that one page becomes a hotspot. It is rarely the first bottleneck, but at extreme rates it is why some systems hash or prefix keys to spread inserts across a few leaves

## Surviving crashes

A B-tree updates pages **in place**, and a split modifies several pages that must change together. A crash halfway through a split would leave the tree inconsistent, for example a parent pointing at a leaf that was never written.

Engines protect against this with a **write-ahead log (WAL)**. Every page change is first recorded in a sequential log and flushed, and only later written to the page itself. After a crash, replaying the log brings every page back to a consistent state. See [relational databases](./01-relational-databases.md) for how the WAL fits into durability.

A second problem is the **torn page**. A database page (8 or 16 KB) is larger than the unit the disk writes atomically (often 4 KB), so a crash can leave a page half old and half new. Postgres handles this by logging the full page image the first time a page is modified after each checkpoint. InnoDB writes pages to a doublewrite buffer before writing them in place. Either way, a page can always be rebuilt from a complete copy.

An alternative design avoids in-place updates entirely. **Copy-on-write B-trees** (LMDB, bbolt in etcd, the btrfs file system) never modify a page. A change writes new copies of the leaf and every page up to the root, then atomically switches the root pointer. There is no WAL and recovery is instant, at the cost of rewriting a whole root-to-leaf path on every change.

## Concurrent access

Many transactions read and modify the same tree at once. Locking the whole tree would serialize everything, so engines use short-lived, page-level locks called **latches**. These are distinct from the transaction locks described in [concurrency control](../04-distributed-systems/09-concurrency-control.md).

The classic technique is **latch coupling** (also called crabbing): while descending, a thread latches the child before releasing the parent, so no other thread can split the child out from under it. A writer can release ancestor latches early once it reaches a node that is safe, meaning a node with enough room that a split below it cannot propagate up.

Most engines also use the **B-link tree** refinement: every node has a pointer to its right sibling, so a reader that arrives at a node just after it split can follow the sibling pointer to find a key that moved, instead of restarting from the root. This lets readers proceed without holding latches on parents at all.

## Clustered and heap layouts

A B+tree leaf has to point at the row somehow, and engines answer this in two ways.

- **Clustered (InnoDB, SQLite, SQL Server clustered indexes)**: The table **is** a B+tree keyed by the primary key, and the leaves hold the full rows. A primary-key lookup ends at the row. Secondary indexes store the primary key and need a second descent to fetch the row
- **Heap (Postgres)**: Rows live in an unordered heap file, and every index, including the primary key, is a separate B+tree whose leaves point at a physical row location. Every index is equal, but a row that moves must update every index

The details and trade-offs are in [database indexes](./04-database-indexes.md#clustered-vs-secondary-indexes) and in the [Postgres deep dive](../08-deep-dives/01-postgres.md).

## B-tree vs LSM tree

The B-tree's weakness is writes. Changing one 100-byte row rewrites a whole 8 or 16 KB page (plus its WAL record), and random inserts turn into random page writes. An [LSM tree](./07-lsm-trees.md) avoids that by buffering writes in memory and flushing them sequentially, at the cost of reading from several files and compacting in the background.

- **B-tree**: One place for each key, so reads are predictable and fast. Writes are in place and random, with page-sized write amplification. The default for read-heavy and mixed OLTP
- **LSM tree**: Sequential writes and high ingest throughput. Reads may check several levels, and compaction competes for disk bandwidth. The default for write-heavy, append-mostly workloads

The full comparison table is in [LSM trees](./07-lsm-trees.md#b-tree-vs-lsm-tree).

## Where B-trees are used

- **Relational databases**: Postgres, MySQL InnoDB, Oracle, SQL Server, SQLite
- **Embedded key-value stores**: LMDB, BoltDB and its fork bbolt (the storage layer of etcd)
- **Document stores**: MongoDB's WiredTiger engine uses B-trees by default
- **File systems**: NTFS, XFS, btrfs, and ext4 directory indexes (a B-tree variant called HTree)

## Design guidelines

- Prefer time-ordered primary keys (UUIDv7, ULID, sequences) over random UUIDs, especially for clustered tables
- Keep keys narrow. A smaller key raises fanout and keeps the tree shallow and cache-friendly
- Watch index bloat on tables with heavy updates and deletes, and make sure cleanup (`VACUUM`, purge) keeps up
- Lower the fillfactor on tables that are updated in place often, so updates do not split pages
- Remember that every extra index is another B-tree to update on every write

## Interview talking points

- A B-tree node is a disk page, so fanout is in the hundreds and a billion-row index is only 3 or 4 levels deep. The top levels sit in cache, so a lookup is usually one disk read
- Databases use the B+tree variant: values only in leaves, and linked leaves for range scans and ordered reads
- Inserts split full leaves and the split cascades up. The tree grows only at the root, which keeps every leaf at the same depth
- Random UUID keys scatter inserts and split pages everywhere. Time-ordered keys append at the right edge
- In-place page updates need a WAL for crash safety, plus protection against torn pages
- B-trees win on reads and predictable latency. LSM trees win on write throughput. Say which side of that trade-off the workload sits on

## Reference materials

- [PostgreSQL documentation - B-Tree Indexes](https://www.postgresql.org/docs/current/btree.html)
