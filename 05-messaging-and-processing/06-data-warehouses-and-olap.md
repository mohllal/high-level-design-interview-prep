---
title: "Data warehouses and OLAP"
concepts:
  - oltp-vs-olap
  - columnar-storage
  - star-schema
  - etl-vs-elt
  - lakehouse-table-formats
  - real-time-olap
  - partition-pruning
related:
  - 03-data-storage/08-wide-column-databases.md
  - 05-messaging-and-processing/03-change-data-capture.md
  - 05-messaging-and-processing/05-stream-processing.md
  - 03-data-storage/11-object-storage.md
---

# Data warehouses and OLAP

Sooner or later every product needs answers that no single request asks for: revenue by region last quarter, the conversion funnel for a campaign, the top 100 sellers this week. These questions scan millions or billions of rows and touch a handful of columns, and the database that serves the product is the wrong place to ask them.

This note covers why analytics needs its own storage, how columnar storage makes large scans cheap, how analytical data is modeled and loaded, and where warehouses, data lakes, and real-time OLAP engines fit in a design.

## OLTP vs OLAP

Two workloads, two very different shapes:

- **OLTP (online transaction processing)**: The product's own traffic. Many small reads and writes, each touching a few rows found by key. Latency is milliseconds, and correctness of each transaction matters
- **OLAP (online analytical processing)**: Analysts, dashboards, and reports. Few queries, each scanning a large share of the data to aggregate a few columns. Latency is seconds, and freshness of minutes or hours is usually fine

| Aspect          | OLTP                               | OLAP                                            |
| --------------- | ---------------------------------- | ----------------------------------------------- |
| Typical query   | Fetch or update one order by ID    | Sum revenue by region and month over two years  |
| Rows touched    | A handful                          | Millions to billions                            |
| Columns touched | Most columns of those rows         | A few columns of every row                      |
| Writes          | Constant small inserts and updates | Bulk loads or appended streams                  |
| Storage layout  | Row-oriented, B-tree indexes       | Column-oriented, compressed                     |
| Data model      | Normalized, entity per table       | Star schema or wide denormalized tables         |
| Users           | The application                    | Analysts, BI tools, data scientists, dashboards |
| Examples        | Postgres, MySQL, DynamoDB          | BigQuery, Snowflake, Redshift, ClickHouse       |

Running analytics on the production primary hurts it in three ways. A large scan evicts the hot working set from the buffer cache, so ordinary requests start missing cache. Long queries hold resources (CPU, I/O, and in MVCC databases old row versions that cleanup cannot remove). And the query plans that analytics need, full scans and big hash joins, compete directly with the short indexed lookups the product depends on.

A read replica moves the load off the primary, but it is still a row store, so it is still slow at scans. Past a modest data size, analytics belongs in a separate system built for it.

## Row-oriented vs column-oriented storage

The same table can be laid out on disk in two ways.

```plaintext
table: sales

  order_id | region | product | revenue | sold_at
  ---------+--------+---------+---------+-----------
  1        | EU     | shoe    | 120     | 2026-01-03
  2        | US     | hat     | 40      | 2026-01-03
  3        | EU     | hat     | 35      | 2026-01-04
  4        | APAC   | shoe    | 110     | 2026-01-05

row-oriented (each row stored together)

  page 1: [1, EU, shoe, 120, 2026-01-03] [2, US, hat, 40, 2026-01-03]
  page 2: [3, EU, hat, 35, 2026-01-04]   [4, APAC, shoe, 110, 2026-01-05]

column-oriented (each column stored together)

  order_id: [1, 2, 3, 4]
  region:   [EU, US, EU, APAC]
  product:  [shoe, hat, hat, shoe]
  revenue:  [120, 40, 35, 110]
  sold_at:  [2026-01-03, 2026-01-03, 2026-01-04, 2026-01-05]
```

Now run `SELECT SUM(revenue) FROM sales WHERE region = 'EU'`:

```plaintext
row store     reads every page, which means every column of every row,
              to use 2 of the 5 columns

column store  reads only the region column to find matching positions (1 and 3),
              then only the revenue column at those positions (120 + 35 = 155).
              The other three columns are never read
```

With 5 columns that is a modest saving. A real fact table often has 50 to 200 columns, and a typical analytical query touches 3 to 10 of them, so a column store reads a small fraction of the bytes a row store would.

The trade-off runs the other way for OLTP. Reading or updating a single row in a column store means touching one place per column, and columnar files are usually compressed and immutable, so an update is a rewrite or an extra delta file. Column stores are built for bulk appends and large scans, not for `UPDATE ... WHERE id = 42`.

## Why columnar is fast for analytics

Reading fewer columns is only the start. Storing a column contiguously unlocks several more optimizations.

- **Compression works far better.** A column holds values of one type with lots of repetition, so it compresses much better than a row of mixed types. Ten to one is common
- **Dictionary encoding**: Replace each distinct value with a small integer code. A `region` column with 5 distinct values needs 3 bits per row instead of a string
- **Run-length encoding**: Store a value once with a repeat count. Sorted or clustered columns turn into very short runs, for example `EU x 40,000` instead of 40,000 copies
- **Bit packing**: Store small integers in exactly as many bits as their range needs
- **Vectorized execution**: The engine processes a column in batches of thousands of values with tight loops that suit CPU caches and SIMD instructions, instead of interpreting one row at a time
- **Zone maps (min/max statistics)**: Each block of a column records its minimum and maximum. A filter like `sold_at >= '2026-06-01'` skips every block whose maximum is earlier, without reading it

```plaintext
region column, dictionary encoded then run-length encoded (after sorting by region)

  dictionary:   0 = APAC, 1 = EU, 2 = US
  values:       1 1 1 1 1 ... (40,000 times)  0 0 0 ... (25,000 times)  2 2 ... (35,000 times)
  stored as:    (1, 40000) (0, 25000) (2, 35000)      three pairs instead of 100,000 strings
```

Compression is not just about disk cost. Fewer bytes means less I/O and more data in memory, and many engines can filter and aggregate directly on encoded values without decompressing them.

## The naming trap: wide-column is not columnar

Cassandra, HBase, and Bigtable are called wide-column stores, and the name suggests columnar storage. It is the opposite.

A wide-column store keeps each row (partition) together and is built for fast key-based reads and writes, which is an OLTP shape. Columnar storage keeps each column together and is built for scans and aggregation, which is an OLAP shape. See [wide-column databases](../03-data-storage/08-wide-column-databases.md) for the full comparison.

## Modeling analytical data

Analytical schemas are designed around the questions people ask, not around normalized entities.

### Star schema

The classic model puts the events being measured in one large **fact table**, surrounded by **dimension tables** that describe the who, what, where, and when.

```plaintext
                      +------------------+
                      |  dim_date        |
                      |  date_key        |
                      |  day, month, ... |
                      +--------+---------+
                               |
  +------------------+   +-----+---------------+   +------------------+
  |  dim_customer    |   |  fact_sales         |   |  dim_product     |
  |  customer_key    +---+  date_key           +---+  product_key     |
  |  name, segment   |   |  customer_key       |   |  name, category  |
  |  country         |   |  product_key        |   |  brand           |
  +------------------+   |  store_key          |   +------------------+
                         |  quantity, revenue  |
                         +-----+---------------+
                               |
                      +--------+---------+
                      |  dim_store       |
                      |  store_key       |
                      |  city, region    |
                      +------------------+
```

- **Fact table**: One row per event (a sale, a click, a shipment). Very long, mostly foreign keys plus numeric measures
- **Dimension tables**: Descriptive attributes. Much smaller, and joined to facts for filtering and grouping

A **snowflake schema** normalizes the dimensions further (for example `dim_product` pointing to a separate `dim_category`). It saves a little space but adds joins, so most teams keep dimensions flat.

Modern columnar engines also handle **wide denormalized tables** well. Joining the dimensions into the fact table at load time removes joins from every query, and compression absorbs most of the repeated values. Many teams use one wide table per major use case.

Dimensions change over time (a customer moves country). **Slowly changing dimensions** handle this either by overwriting the attribute, which loses history, or by adding a new dimension row with validity dates, so old facts still join to the attributes that were true at the time.

## Getting data in

The warehouse is a copy of data that lives elsewhere, so the design question is the pipeline that keeps it fed.

```mermaid
graph LR
    DB[(Operational databases)] -->|CDC| K[Event stream]
    APP[Services] -->|events| K
    K -->|stream job| W[(Warehouse or lakehouse)]
    FILES[Files and exports] -->|batch load| W
    W --> BI[Dashboards and BI]
    W --> DS[Analysts and data science]
```

- **ETL (extract, transform, load)**: Transform the data in a separate processing system, then load the cleaned result. The classic approach when warehouse compute was expensive
- **ELT (extract, load, transform)**: Load raw data first, then transform it inside the warehouse with SQL. The common approach now, because cloud warehouses scale compute cheaply and keeping the raw data lets you rebuild any derived table
- **Batch loads**: Nightly or hourly jobs that copy or export data. Simple and cheap, with freshness measured in hours. See [batch processing](./04-batch-processing.md)
- **Streaming ingestion**: Events or change records flow in continuously, so tables are minutes or seconds behind. See [stream processing](./05-stream-processing.md)
- **Change data capture**: Read the operational database's log and stream every insert, update, and delete into the warehouse without touching the application. See [change data capture](./03-change-data-capture.md)

Whatever the pipeline, the warehouse is derived data. It should be rebuildable from the sources, and it should never be the only place a business fact is recorded.

## Warehouses, lakes, and lakehouses

Three architectures, increasingly converging:

- **Data warehouse**: A managed system with its own storage format and SQL engine (BigQuery, Snowflake, Redshift). Easy to use, strong performance, and the vendor handles storage layout. Data is in the vendor's format
- **Data lake**: Raw and processed files in [object storage](../03-data-storage/11-object-storage.md), queried by separate engines (Spark, Trino, Athena). Cheap storage for any volume and format, but plain files offer no transactions, no safe concurrent writes, and no schema enforcement
- **Lakehouse**: A data lake plus an open **table format** that adds warehouse features on top of files in object storage

```plaintext
lakehouse layers

  query engines    Spark | Trino | Flink | warehouse engines
                   ------------------------------------------------
  table format     Iceberg or Delta Lake: snapshots, atomic commits,
                   schema evolution, time travel, file-level statistics
                   ------------------------------------------------
  file format      Parquet files (columnar, compressed)
                   ------------------------------------------------
  storage          object storage buckets
```

- **Parquet** is the open columnar file format: column chunks, compression, and min/max statistics per block, readable by almost every engine
- **Iceberg and Delta Lake** track which Parquet files make up a table at each point in time. A commit swaps the list of files atomically, which gives transactions, safe concurrent writers, schema changes, and queries "as of" an earlier snapshot

The shared idea across modern systems is **separation of storage and compute**. Data sits in cheap durable storage, and compute clusters scale up for a heavy query and down to nothing when idle. Several teams can run independent compute against the same data without competing for one cluster.

## Real-time OLAP for user-facing analytics

A warehouse answering in 5 seconds is fine for an analyst and unacceptable for a dashboard that thousands of users load at once. User-facing analytics (a seller's sales dashboard, ad campaign stats, per-customer usage pages) needs sub-second queries at high concurrency on data that is seconds old.

That is the niche of **real-time OLAP engines** such as ClickHouse, Apache Druid, and Apache Pinot. They ingest directly from streams, store data in columnar form, and lean heavily on pre-aggregation and indexing to answer narrow, repeated query shapes quickly.

**Pre-aggregation** is the main lever, in any engine:

- **Materialized views**: The engine keeps the result of an aggregation query up to date as new data arrives, so dashboards read a small table instead of scanning raw events
- **Rollups**: Store data at a coarser grain (per minute or per hour per dimension combination) and drop the raw rows after a retention window

```plaintext
raw events                         rollup per hour, per campaign
  10 billion rows per day    -->     24 hours x 50,000 campaigns = 1.2 million rows per day

a dashboard query for one campaign over 30 days reads 720 rows instead of scanning billions
```

The cost is flexibility. A rollup answers only the questions its dimensions anticipated, so keep the raw data somewhere cheaper (the lake) for questions nobody planned for.

## Partitioning and clustering

Analytical tables are huge, and most queries filter on time and a few common columns. Physical layout decides how much a query has to read.

- **Partitioning**: Split the table by a column, almost always date, into separate partitions. A query filtered to last week reads only those partitions. This is **partition pruning**
- **Clustering or sort keys**: Within a partition, sort data by frequently filtered columns (customer, region). Zone maps then skip most blocks for those filters too

Pruning matters for cost as much as speed. Warehouses such as BigQuery bill by bytes scanned, so a query that prunes to 7 daily partitions out of 3 years reads under 1% of the table and costs under 1% as much.

```plaintext
sales partitioned by day, 3 years = ~1,100 partitions

  WHERE sold_at >= '2026-06-01' AND sold_at < '2026-06-08'
    -> reads 7 partitions
  no date filter
    -> reads all ~1,100 partitions, and pays for all of them
```

Keep partitions reasonably large. Thousands of tiny partitions or tiny files slow everything down, for the same reason as the small-files problem in object storage.

## Design guidelines

- Keep analytics off the OLTP primary. Move it to a replica only as a stopgap, then to a columnar system
- Name the pipeline explicitly: CDC or events into a stream, then into the warehouse, with transformations done by ELT inside it
- State the freshness each consumer needs. Hours for finance reports, minutes for operations, seconds for user-facing dashboards. Each step down costs more
- Partition by date and cluster by the most common filters, and make sure queries actually filter on them
- Pre-aggregate for dashboards with fixed query shapes, and keep raw data for ad hoc questions
- Treat the warehouse as derived data that can be rebuilt from its sources

## Common pitfalls

- Running reports on the production database because it is easy, until the month-end report slows checkout
- Choosing a wide-column store for analytics because of the name
- Single-row updates and deletes on a columnar table at high rates, which these systems handle poorly
- Queries with no partition filter, which scan the whole table and generate a surprising bill
- Thousands of tiny files from frequent small writes, without compaction
- Serving a high-concurrency user dashboard straight from a general warehouse instead of a pre-aggregated table or a real-time OLAP engine

## Interview talking points

- Separate the two workloads early: OLTP serves the product, OLAP answers questions across all the data. They need different storage
- Explain why columnar storage wins for analytics: read only the needed columns, compress each column well, process it in vectorized batches, and skip blocks with min/max statistics
- Do not confuse wide-column stores (row-oriented, OLTP) with columnar stores (OLAP)
- Sketch the pipeline: CDC or events into a stream, loaded into a warehouse or lakehouse, transformed with SQL
- Mention open formats when the question involves a data lake: Parquet files with Iceberg or Delta Lake for transactions
- For user-facing analytics, reach for pre-aggregation and a real-time OLAP engine, and state the freshness and query latency targets
- Name the cost model: bytes scanned, and how partitioning and clustering keep it down

## Reference materials

- [Apache Parquet documentation](https://parquet.apache.org/docs/)
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- [ClickHouse documentation](https://clickhouse.com/docs)
