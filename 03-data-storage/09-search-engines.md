---
title: "Search engines"
concepts:
  - inverted-index
  - text-analysis
  - relevance-ranking-bm25
  - shards-replicas-and-segments
  - near-real-time-search
  - index-synchronization
  - autocomplete
related:
  - 03-data-storage/04-database-indexes.md
  - 03-data-storage/07-lsm-trees.md
  - 05-messaging-and-processing/03-change-data-capture.md
  - 04-distributed-systems/03-database-partitioning.md
---

# Search engines

A search engine answers "which documents best match these words?" fast, over millions or billions of documents, and returns them **ranked**. Elasticsearch, OpenSearch, Solr, and the Lucene library underneath all of them are the common examples.

Search shows up in a large share of design questions: product search, user lookup, log search, a help center, typeahead in a search box. The interview signal is rarely "use Elasticsearch". It is knowing why the database cannot do this job, how the index is built, and how it stays in sync with the system of record.

## Why a database index is not enough

A B-tree index answers exact and range questions: `WHERE email = ?`, `WHERE created_at > ?`. Search asks different questions, and a relational index breaks down on each of them:

- **Substring matching**: `WHERE title LIKE '%wireless%'` cannot use a B-tree, because the index is sorted by the start of the value. The database scans every row
- **Relevance**: Users expect the best match first, not every match in arbitrary order. A `WHERE` clause returns a set, not a ranking
- **Language**: A search for "running shoes" should match "Run Shoe". That needs stemming, case folding, and tokenization, which a column index does not do
- **Fuzziness**: "wirless headphnes" should still find "wireless headphones". Typo tolerance needs an index of terms, not of whole values
- **Many fields at once**: One query box searches title, description, brand, and tags together, with different weights per field

A search engine solves all of these with one structure, the inverted index, plus a scoring function on top.

## The inverted index

A normal index maps a row to its values. An **inverted index** maps each **term** to the list of documents that contain it. That list is called a **postings list**.

```plaintext
documents
  doc 1: "Wireless noise cancelling headphones"
  doc 2: "Wired headphones with microphone"
  doc 3: "Wireless earbuds, noise isolating"

after analysis (lowercase, split into terms, stem)
  doc 1: [wireless, nois, cancel, headphon]
  doc 2: [wire, headphon, microphon]
  doc 3: [wireless, earbud, nois, isol]

inverted index
  term          postings (doc id : positions)
  ----------    ------------------------------
  cancel        1:[2]
  earbud        3:[1]
  headphon      1:[3]   2:[1]
  isol          3:[3]
  microphon     2:[2]
  nois          1:[1]   3:[2]
  wire          2:[0]
  wireless      1:[0]   3:[0]
```

The pieces:

- **Term dictionary**: Every distinct term, kept sorted (or in a compact structure such as a finite state transducer) so a term can be found quickly, including by prefix
- **Postings list**: For each term, the sorted IDs of documents containing it, plus the term frequency and the **positions** of each occurrence
- **Positions**: These are what make phrase queries work. "noise cancelling" matches doc 1 because `nois` sits at position 1 and `cancel` at position 2, adjacent and in order

A query then becomes set operations on postings lists. "wireless headphones" looks up two lists and intersects them (for AND) or unions them (for OR), which only touches the documents that contain the terms. Because the lists are sorted, intersection is a linear merge, and skip pointers let it jump over long runs.

## Text analysis

Before text is indexed, and again before a query is run, it passes through an **analyzer**:

```plaintext
"The Runners were RUNNING!"
   |  character filters    strip markup, normalize characters
   v
"The Runners were RUNNING"
   |  tokenizer            split into tokens on whitespace and punctuation
   v
[The] [Runners] [were] [RUNNING]
   |  token filters        lowercase, remove stop words, stem, add synonyms
   v
[runner] [run]
```

- **Tokenization**: Splitting text into terms. Simple for English, much harder for languages without spaces (Chinese, Japanese), which need dictionary or n-gram tokenizers
- **Lowercasing and normalization**: "Wireless", "WIRELESS", and "wireless" become one term. Accents can be folded the same way
- **Stemming**: Reducing words to a root so "running", "runs", and "ran" can match "run". Aggressive stemmers improve recall and sometimes hurt precision ("university" and "universe" can collide)
- **Stop words**: Very common words ("the", "a", "of") can be dropped to shrink the index. Modern engines often keep them, because scoring already discounts them and phrases like "to be or not to be" need them
- **Synonyms**: "tv" and "television", "laptop" and "notebook". Usually applied at query time so the synonym list can change without reindexing

The rule that causes the most real bugs: **the query must be analyzed the same way as the documents**. If documents are stemmed and the query is not, a search for "running" looks up the term `running`, which does not exist in the index, and returns nothing. Every field has an analyzer, and the query against that field uses the matching one.

## Relevance and ranking

Finding the matching documents is half the job. The other half is putting the best one first.

The classic intuition is **TF-IDF**:

- **Term frequency (TF)**: A document that mentions "headphones" five times is probably more about headphones than one that mentions it once
- **Inverse document frequency (IDF)**: A term that appears in almost every document ("the", "product") says little. A rare term ("noise-cancelling") is a strong signal, so it is weighted up
- **Field length**: A match in a 5-word title means more than the same match in a 2,000-word description

**BM25** is the default scoring function in Lucene-based engines today. It keeps the TF-IDF idea and fixes its two main flaws. Term frequency **saturates**, so the tenth occurrence of a word adds far less than the second, which stops keyword stuffing from winning. Field length is **normalized** against the average length of that field, with a tunable strength.

Text relevance is rarely the whole ranking in a real product. The final order usually mixes in:

- **Field boosts**: A match in the title counts more than a match in the description
- **Business signals**: Popularity, sales rank, rating, recency, stock availability, sponsored placement
- **Personalization**: The user's location, history, or language
- **Learning to rank**: A model that re-ranks the top few hundred text matches using many features. The engine retrieves candidates cheaply, and the model orders the top of the list

A useful way to say it in an interview: retrieval narrows millions of documents to a few hundred candidates using the inverted index, and ranking orders those candidates using everything else you know.

## Architecture of a distributed search engine

Elasticsearch and OpenSearch are the usual examples. Both are clusters of Lucene indexes with distribution, replication, and a query layer on top.

```mermaid
graph TD
    C[Client query] --> CO[Coordinating node]
    CO --> S0[Shard 0 primary]
    CO --> S1[Shard 1 replica]
    CO --> S2[Shard 2 primary]
    S0 --> CO
    S1 --> CO
    S2 --> CO
    CO --> R[Merged top results]
```

- **Index**: The logical collection, like a table. `products` is one index
- **Shard**: An index is split into a fixed number of shards, each a complete Lucene index holding a subset of the documents. Documents are routed to a shard by hashing the document ID, the same idea as [database partitioning](../04-distributed-systems/03-database-partitioning.md)
- **Replica**: Each shard has copies on other nodes. Replicas provide failover and also serve reads, so adding replicas raises query throughput
- **Segment**: Each shard is made of immutable segments

### Segments, refresh, and near-real-time search

Lucene never updates a segment in place. New documents are buffered in memory and periodically written out as a new, small, immutable segment. Deletes are recorded as markers, and an update is a delete plus a new document.

Background merging combines small segments into larger ones and drops deleted documents. This is the same design as an [LSM tree](./07-lsm-trees.md), with the same benefits (fast sequential writes) and the same cost (merge work in the background).

The step that writes the in-memory buffer into a searchable segment is called a **refresh**, and it runs on an interval (one second by default in Elasticsearch). That interval is why search is **near-real-time**: a document is durable as soon as it is written to the translog, but it only becomes visible to queries after the next refresh.

```plaintext
t=0.0s   index doc 42          written to translog (durable) and in-memory buffer
t=0.3s   search for doc 42     not found, no segment contains it yet
t=1.0s   refresh               buffer becomes a new searchable segment
t=1.2s   search for doc 42     found
```

Design consequences:

- Do not build a flow that writes a document and immediately searches for it expecting to find it. Read it back by ID instead, or wait for a refresh
- Bulk loads should lengthen or disable refresh and use the bulk API, because thousands of tiny segments are expensive to merge

### How a query runs: query then fetch

A search must ask every shard, because any shard might hold a matching document. It runs in two phases:

1. **Query phase**: The coordinating node sends the query to one copy of every shard. Each shard finds its own top `k` matches and returns only their IDs and scores
2. **Fetch phase**: The coordinator merges the per-shard lists into a global top `k`, then fetches the full documents for just those IDs from the shards that hold them

This scatter-gather shape has two consequences worth naming:

- **Tail latency**: The query is as slow as the slowest shard. More shards means more chances that one is slow, the same fan-out effect described in [communication patterns](../01-communication/05-communication-patterns.md#the-arithmetic-of-synchronous-calls)
- **Deep pagination is expensive**: Page 1,000 with 10 results per page means every shard must return its top 10,000 results to the coordinator, which sorts them all to throw most away. Engines cap this (Elasticsearch defaults to 10,000 results). For deep or infinite scrolling, paginate with `search_after` (continue after the last sort value), the same idea as cursor pagination in a REST API

### Sizing shards

Shard count is fixed when the index is created. Changing it means reindexing. Too few shards cap write throughput and make each shard huge. Too many shards waste memory and slow every query, since each one is a separate Lucene index that must be searched. A common starting point is shards in the tens of gigabytes each, sized from the expected data volume, and then replicas added for read throughput and availability.

## Keeping the index in sync

The search index is **not** the system of record. It is a derived copy of data that lives in a database, optimized for one kind of read, and it must be possible to rebuild it from scratch. Every design with search has to answer how changes get from the database into the index.

```mermaid
graph LR
    App[Application] --> DB[(Primary database)]
    DB -->|change stream| CDC[CDC connector]
    CDC --> Q[Message log]
    Q --> IX[Indexer]
    IX --> ES[(Search index)]
    App -->|search queries| ES
```

The options:

- **Dual writes**: The application writes to the database and then to the search engine. Simple, and wrong under failure. If the second write fails, or the process crashes between the two, the index silently misses the change. Two concurrent updates can also arrive at the index in the opposite order
- **Change data capture**: A connector tails the database log and publishes every change, and an indexer applies them to the search index. Changes arrive in commit order, nothing is missed, and the index can be rebuilt by replaying. This is the usual production answer. See [change data capture](../05-messaging-and-processing/03-change-data-capture.md)
- **Periodic batch reindex**: Rebuild or diff on a schedule. Acceptable when minutes or hours of staleness are fine, and often kept anyway as a repair job alongside CDC

Whatever the pipeline, apply updates idempotently and carry a version (for example the source row's update timestamp or log position) so an older change can never overwrite a newer one.

### Reindexing without downtime

Analyzers and field mappings cannot be changed on an existing index, so schema changes mean building a new index. The standard move uses an **alias**, a stable name that points at a real index:

```plaintext
1. clients always query the alias "products"        products -> products_v1
2. create products_v2 with the new mapping
3. backfill v2 from the source of truth, and let the CDC stream write to both v1 and v2
4. verify v2 (counts, sample queries, relevance checks)
5. switch the alias atomically                      products -> products_v2
6. keep v1 for a while as a rollback, then delete it
```

## Autocomplete and typeahead

Suggestions while the user types are a different workload from full search. They run on every keystroke, so the latency budget is tight (tens of milliseconds end to end), and they match **prefixes** rather than whole words.

Common approaches:

- **Edge n-grams**: At index time, split each term into its prefixes ("wir", "wire", "wirel", ...) so a prefix query becomes an ordinary exact term lookup. Fast to query, at the cost of a larger index
- **Completion suggesters**: A specialized in-memory structure (a finite state transducer in Lucene) built for prefix lookups with weights. Very fast, but it only does prefix matching on the indexed suggestions
- **Trie or prefix tree service**: A dedicated service that holds the top queries or names per prefix, often precomputed from search logs with the top few results stored at each node. This is the classic "design typeahead" answer when the suggestion set is popular queries rather than documents

Practical points: debounce keystrokes on the client so not every character triggers a request, cache the most common prefixes, and rank suggestions by popularity rather than by text relevance alone.

## Postgres full-text search or a dedicated engine

A separate search cluster is another system to run, size, secure, and keep in sync. It is not always worth it.

Postgres full-text search (a `tsvector` column with a [GIN index](./04-database-indexes.md#inverted-indexes-gin-full-text-json)) is usually enough when:

- The data already lives in Postgres and fits comfortably on one primary
- Queries are keyword matches with basic ranking, filtered by ordinary columns
- Search results must be transactionally consistent with writes, which a separate index cannot offer

Reach for a dedicated engine when:

- Relevance tuning matters to the product: field boosts, synonyms, typo tolerance, custom scoring
- The search load would compete with transactional load on the primary
- You need facets and aggregations over large result sets, multiple languages, or autocomplete at scale
- The corpus is too large for one database node, or comes from many sources

## Vector and semantic search

Keyword search matches words. **Semantic search** matches meaning: "cheap flights to the sun" should find "budget holidays in Spain". The documents and the query are each turned into an **embedding** (a vector of numbers) by a machine learning model, and results are the documents whose vectors are closest to the query's vector.

Exact nearest-neighbor search over millions of vectors is too slow, so engines use **approximate nearest neighbor** indexes such as HNSW graphs, trading a little recall for large speedups. Modern search engines and some databases (Postgres with pgvector, for example) support vector fields alongside the inverted index.

In practice the two are combined in **hybrid search**: keyword retrieval for precision on exact terms (product codes, names), vector retrieval for meaning, with the result lists merged before ranking.

## Design guidelines

- Treat the search index as a derived, rebuildable copy. The database stays the system of record
- Feed the index from change data capture, not from dual writes, and version every update
- Design analyzers per field deliberately, and make sure queries use the same analysis as the indexed text
- Separate retrieval (cheap, broad, from the inverted index) from ranking (expensive, precise, on the top candidates)
- Size shards from expected data volume, and add replicas for read throughput
- Put an alias in front of every index from day one, so reindexing never needs a client change
- Avoid deep offset pagination. Use `search_after` or cursors
- Do not depend on read-your-writes from the search index. Refresh makes it near-real-time, not immediate

## Common pitfalls

- **Dual writes that drift**: The index slowly diverges from the database, and nobody notices until a customer cannot find a product that exists
- **Mismatched analyzers**: Stemmed index, unstemmed query, and searches that should match return nothing
- **Using the search engine as the primary store**: It is optimized for reads, its consistency model is near-real-time, and it is not designed to be the only copy of the data
- **One giant shard, or thousands of tiny ones**: Both hurt, in opposite directions
- **Unbounded result windows**: A UI that lets users jump to page 5,000 turns into a cluster-wide sort on every click

## Interview talking points

- Start with why the database index does not fit: substring scans, no relevance ranking, no language handling
- Explain the inverted index concretely: terms to postings lists, positions for phrase queries, queries as set operations
- Name BM25 as the default scoring and say that real ranking adds business signals, often with a re-ranking model on the top candidates
- Describe the cluster: shards for scale, replicas for availability and read throughput, immutable segments merged in the background, refresh making search near-real-time
- Walk the query-then-fetch path and call out deep pagination and tail latency from fan-out
- Say how the index stays in sync: CDC into an indexer, idempotent versioned updates, aliases for zero-downtime reindexing
- For typeahead, switch to prefix structures and a tight latency budget, and rank suggestions by popularity

## Reference materials

- [Apache Lucene](https://lucene.apache.org/)
- [Introduction to Information Retrieval - Manning, Raghavan, and Schutze](https://nlp.stanford.edu/IR-book/)
- *The Probabilistic Relevance Framework: BM25 and Beyond* by Stephen Robertson and Hugo Zaragoza
- *Elasticsearch: The Definitive Guide* by Clinton Gormley and Zachary Tong
