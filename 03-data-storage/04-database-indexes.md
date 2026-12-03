---
title: "Database indexes"
concepts:
  - b-tree-index
  - clustered-vs-secondary-index
  - composite-index-left-prefix
  - covering-index
  - hash-index
  - bitmap-index
  - inverted-index
related:
  - 03-data-storage/05-b-trees.md
  - 03-data-storage/01-relational-databases.md
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/07-lsm-trees.md
  - 08-deep-dives/02-postgres.md
---

# Database indexes

An index is a **side structure** that finds rows without scanning the whole table.

You pay for it on every write. You pay for it in disk and memory. You get cheaper reads when the predicate matches the index.

This note covers the index structures, how they are implemented, when the query planner will refuse to use them, and how the same structures show up in non-relational stores. The examples are relational because that is where the vocabulary comes from, but almost none of it is specific to SQL.

## What problem does an index solve?

Without an index, `WHERE user_id = 42` reads every row (sequential scan).

With an index on `user_id`, the engine jumps to the matching keys and then to the rows.

```plaintext
table (heap or clustered)
  row, row, row, ...         <- sequential scan: O(n)

index
  sorted keys -> row pointers
  lookup 42 -> a few pages   <- typically O(log n)
```

Indexes do not help if:

- You still need most of the table (`WHERE year = 2024` on a table that is 90% 2024)
- The predicate does not match how keys are stored (`WHERE YEAR(created_at) = 2024` on a B-tree of `created_at`, unless you have an expression index)
- You index the wrong column for the `WHERE`, `JOIN`, or `ORDER BY`

That last case is the common one. An index answers the query it was built for, and no other.

## Types of indexes

Think of indexes as falling into three buckets:

1. **What the database guarantees:** Primary and unique indexes. These enforce rules like "no duplicates here."
2. **How the data is organized for lookup:** Clustered, secondary, composite, covering, and partial indexes. Each changes how your data is mapped for quicker access.
3. **A different structure for a different question:** Full-text, hash, bitmap, or geospatial indexes, for the workloads a B-tree handles badly.

## B-tree / B+tree

The B+tree is the default index type for almost every OLTP workload (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`, or a prefix of a composite key). Everything later in this note is a specialization for a workload the B+tree handles badly, so start here.

In short: each node is a disk page holding hundreds of keys, so even a billion-row index is only 3 or 4 levels deep, and the upper levels stay cached. Row pointers live in the leaves, and the leaves are linked in key order, so a range scan finds its first key once and then walks sideways. Inserts that fill a leaf split it, and the tree grows only at the root.

```plaintext
                 [Root page: 50 | 90]
                  /      |         \
            [20 | 40]  [70]    [100 | 120]
              /          |            \
    [10,20,30,40] --> [50,60,70] --> [90,100,110,120]
```

The structure, the fanout math, page splits and merges, index bloat, key choice, crash safety, and concurrency are covered in [B-trees](./05-b-trees.md).

### What queries does a B+tree support?

- **Equality**: `user_id = 42`
- **Range**: `created_at > yesterday`
- **Sort**: `ORDER BY created_at`, when the index order matches the requested order
- **Prefix**: The longest left prefix of a composite index (see below)

It does not turn `WHERE LOWER(email) = ...` into a seek unless you indexed `LOWER(email)`.

## Clustered vs secondary indexes

The B+tree above describes the shape. Where the **row data** sits relative to it is a separate decision, and it is the one that decides how many hops a lookup costs.

**Clustered index:** The table **is** the index.

Rows are stored in key order in the leaves. InnoDB's primary key is clustered, so a lookup by primary key goes through one structure instead of index then heap.

**Secondary (non-clustered) index:** A separate tree whose leaves hold `(indexed columns) -> row locator`.

- **Postgres**: The locator is the `ctid` (heap page and offset). The table heap is unordered
- **InnoDB**: The locator is the **primary key**, so a secondary lookup goes index, then primary key, then clustered row, which is one extra hop

This is why a wide primary key is expensive in InnoDB. Every secondary index stores a copy of it.

**Index-only scan:** The index leaf already holds every column the query needs, so the engine never touches the table. Postgres can skip the heap only if the visibility map says the page is all-visible.

**Covering indexes** (`INCLUDE`d extra columns, or extra columns in a composite key) exist to make this possible, at the cost of a fatter index and slower writes.

## Composite indexes and the left prefix

Index `(user_id, created_at)` is one B-tree on the pair, sorted by `user_id` first.

It can seek:

- `user_id = 42`
- `user_id = 42 AND created_at > t`

It generally **cannot** seek:

- `created_at > t` alone

The left column is the first sort key, and skipping it is like searching a phone book with no last name.

`ORDER BY user_id, created_at` can ride this index. `ORDER BY created_at` cannot.

Put equality columns first, then the range column, matching the query. Or create a second index for the other shape.

## Unique, partial, and expression indexes

- **Unique index**: A lookup structure **and** a constraint. Two rows with the same key cannot both commit, which is how a relational engine enforces "unique email"
- **Partial index**: Indexes only the rows matching a predicate, for example `WHERE status = 'open'`. Much smaller on a table where 1% of rows are open, but only queries that imply that predicate can use it
- **Expression (functional) index**: Built on a computed value, for example `LOWER(email)` or `(data->>'sku')`. The query has to use the same expression verbatim to benefit

The B+tree family above covers almost every OLTP need. The structures below exist for the workloads it handles badly: pure equality at memory speed, low-cardinality analytics, many values per row, and write-heavy ingest.

## Hash indexes

The key is hashed into a **bucket**. Equality only (`=`).

```mermaid
graph LR
    K1["'alice@x.com'"] -->|hash| B1["Bucket 3"]
    K2["'bob@x.com'"] -->|hash| B2["Bucket 7"]
    K3["'carol@x.com'"] -->|hash| B1

    B1 --> R1["row: Alice"]
    B1 --> R3["row: Carol"]
    B2 --> R2["row: Bob"]
```

`alice@x.com` and `carol@x.com` hash into the same bucket (a collision), so a lookup for either one scans that bucket's short chain of entries to find the exact match. Buckets have no order relative to each other, which is exactly why this structure cannot serve a range or `ORDER BY`. There is nothing to walk between "bucket 3" and "bucket 4."

Hash indexes are useful for exact-match dictionaries and less useful as a general-purpose index, since a B-tree also answers equality and answers everything else too. Postgres hash indexes exist and have been crash-safe since they became WAL-logged, but they are still not the usual default. InnoDB's adaptive hash index is an in-memory accelerator on top of the B-tree, not a durable index you create.

**Creating one:**

```sql
-- Postgres: an explicit, durable hash index
CREATE INDEX idx_users_email_hash ON users USING HASH (email);
```

MySQL's default engine (InnoDB) does not let you create a hash index at all. Only its internal, automatic adaptive hash index exists, and there is no DDL that targets it. The `HASH` index type is only available on the `MEMORY` storage engine, which is not durable (the table's contents do not survive a restart):

```sql
CREATE TABLE session_cache (
    session_id VARCHAR(64) PRIMARY KEY,
    user_id BIGINT,
    INDEX idx_user_id (user_id) USING HASH
) ENGINE = MEMORY;
```

## Bitmap indexes

For each distinct value, the index keeps a **bit vector**: one bit per row, set to `1` wherever that row has that value.

```plaintext
Rows:                1  2  3  4  5  6  7  8
---------------------------------------------
status='open':       1  0  1  1  0  1  0  1
region='eu':         1  1  0  1  0  0  1  1
---------------------------------------------
AND (both = 1):      1  0  0  1  0  0  0  1
                     ^        ^           ^
                   row 1    row 4       row 8

Rows 1, 4, and 8 are the only ones where both bitmaps have a 1.
```

`status = 'open' AND region = 'eu'` becomes two bitmaps **ANDed** together bit by bit. Rows 1, 4, and 8 come out as matches, found without reading a single row of the table yet.

Good when:

- Cardinality is **low** (status, country, boolean), so there are only a handful of bitmaps, each cheap to store and AND
- Reads are analytical
- Updates are rare, because flipping a bit inside a huge bitmap locks and rewrites a large chunk of it

That last point rules them out for an OLTP primary key.

**Creating one:** Genuine stored bitmap indexes exist in Oracle and a few analytical databases:

```sql
-- Oracle
CREATE BITMAP INDEX idx_orders_status ON orders (status);
```

**Neither Postgres nor MySQL let you create one.** MySQL has no bitmap index type at all, so every access goes through a B-tree or a full scan. Postgres has no stored bitmap index either, but its planner *builds one on the fly, in memory* from ordinary B-tree indexes whenever that is the cheapest available plan.

That on-the-fly version is the "bitmap scan" below, and it needs no special DDL. It just happens when the planner decides it is worthwhile.

### How a Postgres bitmap scan actually works

Given two ordinary B-tree indexes, `idx_orders_status` and `idx_orders_region`, this query:

```sql
SELECT * FROM orders WHERE status = 'open' AND region = 'eu';
```

can produce a plan shaped like this (real `EXPLAIN` output, trimmed):

```plaintext
Bitmap Heap Scan on orders
  Recheck Cond: (status = 'open' AND region = 'eu')
  ->  BitmapAnd
        ->  Bitmap Index Scan on idx_orders_status
              Index Cond: (status = 'open')
        ->  Bitmap Index Scan on idx_orders_region
              Index Cond: (region = 'eu')
```

Read it bottom-up, in the order Postgres actually executes it:

1. **Bitmap Index Scan on `idx_orders_status`**: Walk that B-tree, and instead of fetching rows, record the *location* (`ctid`) of every row where `status = 'open'` into an in-memory bitmap
2. **Bitmap Index Scan on `idx_orders_region`**: Same thing for `region = 'eu'`, from the separate `idx_orders_region` B-tree, into a second bitmap
3. **`BitmapAnd`**: AND the two bitmaps together. The result is exactly the row locations matching both conditions, and no heap page has been touched yet
4. **`Bitmap Heap Scan`**: Sort those surviving locations by physical page order, then read each needed heap page **once**, even if several matching rows live on it

Step 4 is the entire payoff. An ordinary index scan would jump to the heap once per matching row, in whatever order the B-tree happens to visit them. For a few hundred scattered matches, that is a few hundred random reads. The bitmap scan turns the same work into one mostly sequential pass over only the pages that actually contain a match.

`Recheck Cond` exists because a very large bitmap can be compressed down to whole pages instead of individual rows once it outgrows `work_mem`. In that case Postgres re-checks the real row against the condition after fetching the page, rather than trusting a bit that only means "this page has a match somewhere."

## Inverted indexes (GIN, full-text, JSON)

One row has **many** index entries: words in a document, elements of an array, keys in a JSON blob. A B-tree maps one row to one entry. An inverted index flips that around. It is built from the *values inside* a row, and each value points back to every row that contains it.

### How it's built

1. **Extract terms** from each row's value: split text into words (tokenize), pull elements out of an array, or flatten a JSON document's keys and values
2. **Normalize** text terms: lowercase, strip punctuation, and usually stem (`running` becomes `run`) and drop stopwords (`the`, `a`). This is what makes a full-text search for `run` also match `running`
3. **Build a posting list per term**: For every distinct term, keep a sorted list of the row IDs that contain it

```mermaid
graph LR
    D1["Doc 1: 'the cat sat'"] --> T1[cat]
    D1 --> T2[sat]
    D2["Doc 2: 'the cat ran'"] --> T1
    D2 --> T3[ran]
    D3["Doc 3: 'a dog ran fast'"] --> T3
    D3 --> T4[dog]

    T1 -->|posting list| P1["cat: rows 1, 2"]
    T3 -->|posting list| P3["ran: rows 2, 3"]
```

That is a **GIN** (Generalized Inverted Index) in Postgres, or a Lucene segment in Elasticsearch. Same idea, different engine.

### How a query uses it

`body @@ 'cat & ran'` (documents containing both "cat" and "ran") intersects the two posting lists. `cat: [1, 2]` and `ran: [2, 3]` share only row `2`. Postgres represents a large posting list internally as a compressed bitmap, so this intersection is the same AND-of-bitmaps operation the [bitmap scan](#how-a-postgres-bitmap-scan-actually-works) above does. An inverted index and a bitmap index solve related problems with the same trick.

- **Cheap**: Answering "which rows contain `error` and `timeout`?" by intersecting two posting lists
- **Expensive**: Updating a document, since one row touches many posting lists. A 50-word document means up to 50 posting-list updates for a single row write

### Creating one

```sql
-- Postgres: full-text search over a text column
CREATE INDEX idx_docs_body_fts ON documents USING GIN (to_tsvector('english', body));

-- Postgres: indexing the keys/values inside a JSONB column
CREATE INDEX idx_docs_data_gin ON documents USING GIN (data jsonb_path_ops);
```

MySQL has no index type named `GIN`, but its `FULLTEXT` index is the same underlying idea, with a posting list per word built and queried the same way:

```sql
CREATE FULLTEXT INDEX idx_docs_body_ft ON documents (body);
SELECT * FROM documents WHERE MATCH(body) AGAINST('cat ran' IN BOOLEAN MODE);
```

**GiST** is a generalized tree for types a B-tree does not order well (geometry, ranges, nearest-neighbor searches). Think "pluggable B-tree," not "inverted". It does not build posting lists at all.

An in-database inverted index is often enough for search inside one application. Relevance ranking, typo tolerance, faceting, and search across very large corpora are where a dedicated search engine takes over. See [search engines](./09-search-engines.md).

## LSM trees (write-optimized stores)

A B+tree updates pages **in place**, which means random disk I/O and page splits on every write. A **log-structured merge (LSM) tree** never updates in place. Every write is appended to an in-memory sorted buffer (the memtable) and a write-ahead log, flushed to disk as an immutable sorted file (an SSTable), and merged with older files later by background compaction.

The trade-off is the mirror image of a B+tree. Writes are fast sequential appends, while reads may have to check the memtable plus several SSTables (with [Bloom filters](./06-bloom-filters.md) skipping most of them), and compaction rewrites the same data repeatedly in the background. That is why LSM trees sit under write-heavy stores such as Cassandra, RocksDB, and Lucene, while a B+tree stays the default for general OLTP tables.

See [LSM trees](./07-lsm-trees.md) for the write and read paths, compaction strategies, and tombstones.

## What does amplification mean?

Amplification is the hidden tax of an index or storage structure. You pay extra I/O and storage to gain query flexibility or write throughput.

- **Write amplification**: Physical bytes written to storage divided by the logical bytes the application wanted to write. Logs, index maintenance, and compaction all push it above 1
- **Read amplification**: Physical reads per logical read. A B+tree pays a few page reads per lookup, and an LSM tree may check several files per lookup
- **Storage amplification**: Bytes on disk divided by the logical size of the data. Overwrites not yet compacted, tombstones, and redundant indexes all add to it

No structure minimizes all three at once. The trade-off space is covered in detail in [the amplification triad](./07-lsm-trees.md#the-amplification-triad).

## Indexes in non-relational stores

None of the structures above are specific to SQL. What changes in a [non-relational store](./02-non-relational-databases.md) is who maintains the index and how far a lookup has to travel:

- **Document stores**: A secondary index on `status` or `email` is a B-tree over the collection, exactly as it would be over a table
- **Key-value stores**: The value is opaque, so the key is the only thing indexed. Any other lookup means lifting the field into the key or maintaining a separate index collection yourself
- **Wide-column stores**: The partition key and clustering columns **are** the primary index, and they fix placement and sort order at design time. An index on any other column is partition-local, so the coordinator has to fan out to every node
- **Search engines**: The inverted index is the entire product rather than an option. Elasticsearch is the GIN section above, run as its own cluster
- **LSM-backed engines**: Secondary indexes live in the same SSTable machinery, so index writes are cheap and index reads pay the same multi-level lookup

The one decision with no single-node relational equivalent is **local vs global** secondary indexes, which a partitioned store forces on you. A local index is cheap to write and expensive to query without the partition key, and a global index is the reverse.

See [secondary indexes and the second access path](./02-non-relational-databases.md#secondary-indexes-and-the-second-access-path) for that trade-off and [Partitioning](../04-distributed-systems/03-database-partitioning.md) for how index partitions are placed and resharded.

## Cost model

Every `INSERT`, `UPDATE`, or `DELETE` of an indexed column maintains every matching index.

Costs:

- Extra WAL and disk
- Slower writes
- More cache pressure (index pages competing with table pages)
- Longer autovacuum and rebuild windows

**Selectivity** decides whether the index is used at all. An index on a boolean `is_deleted` column where 99% of rows are `false` is useless for `WHERE is_deleted = false`, so the planner will read the table instead, correctly. The same index is valuable for `WHERE is_deleted = true`, which is what a partial index exists for.

Too many indexes is a write-latency bug. Too few is a read-latency bug. `EXPLAIN ANALYZE` decides which one you have, not a rule of thumb like "index every foreign key."

## Planner choices

- **Index seek / range scan**: Few rows, good selectivity
- **Bitmap index scan**: Several indexes combined, then heap fetch in physical order
- **Sequential scan**: Cheap when the table is small or most rows qualify
- **Index-only scan**: Every needed column is in the index and visibility allows it

If the row-count estimate is wrong (stale statistics), the planner picks the wrong strategy even with the right index available. `ANALYZE` is part of index operations, not an afterthought.

## Interview talking points

- **Index**: A maintained copy of keys for lookups. Every write pays for it.
- **Default (B+tree)**: Short tree, range scans via linked leaves, splits on full pages, and a preference for append-ish keys.
- **Clustered vs secondary**: InnoDB's primary key *is* the table. Postgres uses a heap plus secondary indexes that point into it.
- **Composite indexes**: Follow the leftmost prefix rule, with equality columns first and then the range column.
- **Covering and index-only scans**: Avoid the heap entirely, at the cost of a fatter index.
- **Hash vs bitmap**: Hash indexes serve equality only. Bitmap indexes suit low-cardinality analytics, not OLTP.
- **LSM vs inverted**: LSM trees suit write-heavy engines. Inverted and GIN indexes suit many-values-per-row data.
- **Non-relational stores index too**: The same structures, plus a local vs global choice once the data is partitioned.
