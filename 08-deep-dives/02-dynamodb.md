---
title: "DynamoDB internals"
concepts:
  - partition-and-sort-keys
  - request-routing-and-replication
  - read-consistency
  - secondary-indexes
  - transactions-and-conditional-writes
  - streams-and-global-tables
  - single-table-design
related:
  - 03-data-storage/02-non-relational-databases.md
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/05-consistency-models.md
  - 04-distributed-systems/04-multi-region-replication.md
  - 08-deep-dives/03-cassandra.md
---

# DynamoDB internals

DynamoDB is Amazon's fully managed, serverless key-value and document store, built for predictable single-digit millisecond latency at any scale.

This document treats DynamoDB as a **case study**, not a configuration manual.

The goal is to understand the problems it was built to solve, why the data model and architecture look the way they do, what each design decision costs, and which of those ideas transfer to other distributed systems discussions.

## The problem DynamoDB was built to solve

Amazon's internal services in the early 2000s were hitting the ceiling of relational databases:

- Schema changes were expensive at high table sizes
- Joins required colocating data or accepting multi-hop latency
- Relational engines were difficult to scale out horizontally, and vertical scaling hit real hardware limits
- Write throughput at the scale of shopping carts, session state, and product catalogs was unpredictable

The 2007 Dynamo paper described an internal, leaderless key-value store built around one priority: **availability and predictable latency for key-based access, at the cost of a constrained data model and eventual consistency**.

DynamoDB, launched in 2012, takes its lessons and its name from that work, but it is a different system. It is a managed multi-tenant service, and each partition is replicated through a **single elected leader** (Multi-Paxos) rather than Dynamo's leaderless quorums. The leaderless design lives on in Cassandra (see [Cassandra internals](./03-cassandra.md)).

The core trade-off is explicit. By restricting access to key-based lookups, the service can route every request to exactly one partition without coordination, so latency does not degrade as the table grows.

## Core abstraction: tables, items, and keys

A DynamoDB table holds **items**. An item is a collection of **attributes** (typed key-value pairs). There is no fixed schema beyond the key, so different items in the same table can have different attributes.

Every item is identified by its **primary key**, which takes one of two forms:

| Primary key form             | Composition                                   | Use case                          |
| ---------------------------- | --------------------------------------------- | --------------------------------- |
| Simple (partition key only)  | One attribute, hashed to choose a partition   | Unique-entity lookups             |
| Composite (partition + sort) | Two attributes, hash-routed then range-sorted | One-to-many relationships, ranges |

- **Partition key (PK)**: The hash key. Its hashed value decides which partition holds the item. All items with the same partition key live in the same partition, sorted by the sort key
- **Sort key (SK)**: The range key. Within a partition key, items are sorted by this attribute, which enables range queries (`begins_with`, `between`, and comparison operators)
- **Attributes**: Everything else. Types include String, Number, Binary, Boolean, Null, List, Map, and String, Number, and Binary sets

```mermaid
graph TD
    Table[Table: orders] --> PK1["PK: customer#C1"]
    Table --> PK2["PK: customer#C2"]
    PK1 --> SK1["SK: order#2024-01-01#001<br/>attrs: {status, amount, ...}"]
    PK1 --> SK2["SK: order#2024-01-02#007<br/>attrs: {status, amount, ...}"]
    PK1 --> SK3["SK: profile<br/>attrs: {name, email, ...}"]
    PK2 --> SK4["SK: order#2024-01-03#099<br/>attrs: {status, amount, ...}"]
```

Storing different entity types under the same partition key, as above, is the foundation of **single-table design** (covered below). The same key-first modeling discipline appears in [wide-column databases](../03-data-storage/08-wide-column-databases.md).

## Partitioning and request routing

### Partitions

A table is split into **partitions**. Each partition owns a contiguous range of the hashed partition-key space, and a metadata service keeps the map from key ranges to partitions. When a partition grows too large or too hot, DynamoDB **splits** it into two, and the map is updated. Customers never see or manage partitions directly.

This is hash partitioning with splits, a close cousin of the ring used in [consistent hashing](../04-distributed-systems/01-hashing.md#consistent-hashing). In both cases, growth moves only a slice of the key space, not the whole table. See [database partitioning](../04-distributed-systems/03-database-partitioning.md) for the general techniques.

### Partition limits and adaptive capacity

Each partition has a throughput ceiling, documented as about 3,000 read capacity units or 1,000 write capacity units per second. Early DynamoDB divided a table's provisioned throughput evenly across partitions, so uneven traffic throttled hot partitions even when the table had capacity to spare.

**Adaptive capacity** fixed most of that. The service now shifts capacity toward hot partitions automatically, and it can split a partition that stays hot so the load spreads across more nodes.

The limit that remains is a single **hot partition key**. All items with one partition key value live together, so a key that receives a disproportionate share of traffic cannot be spread out by adding capacity. The fix is a key redesign: add entropy (a suffix), bucket by time, or spread reads across several copies.

**Elsewhere:** this is the same hot-shard problem as in Cassandra and Kafka, and the same solution space applies.

### Request routing

```mermaid
graph LR
    Client --> Router[Request router]
    Router --> Meta[(Partition metadata)]
    Router --> RL[Leader replica]
    RL --> RF1[Follower replica, AZ 2]
    RL --> RF2[Follower replica, AZ 3]
```

A fleet of **request routers** receives every call. A router authenticates it, hashes the partition key, looks up which storage nodes host that partition, and forwards the request there. There is no scatter-gather. A single-item read or write touches exactly one partition.

Each partition is replicated across **three storage nodes in three Availability Zones** within a region. The replicas form a replication group that elects a **leader** using Multi-Paxos. If the leader fails, the remaining replicas elect a new one.

## Write path

A `PutItem`, `UpdateItem`, or `DeleteItem` follows this sequence:

1. The router finds the leader replica for the item's partition
2. The leader writes the change to its **write-ahead log** and sends the log record to its peers
3. Once a **quorum of two of the three replicas** has persisted the log record, the leader applies the write and acknowledges success
4. The third replica catches up from the same log

A successful write is therefore durable in at least two Availability Zones before the client hears about it.

**Elsewhere:** this is the same leader-based log replication described in [database replication](../04-distributed-systems/02-database-replication.md) and in Raft. The difference from a single-primary database is scale of the unit: DynamoDB runs a separate replication group per partition, so there are many independent leaders, not one for the whole table.

## Read path and consistency

A read (`GetItem`, `Query`, `Scan`) chooses one of two consistency modes per request:

| Mode                      | Served by          | Cost per 4 KB | When to choose                                       |
| ------------------------- | ------------------ | ------------- | ---------------------------------------------------- |
| **Eventually consistent** | Any replica        | 0.5 RCU       | The default. Fine when slightly stale data is OK     |
| **Strongly consistent**   | The leader replica | 1 RCU         | When reading your own writes or enforcing invariants |

An eventually consistent read can land on a follower that is slightly behind the leader. A strongly consistent read goes to the leader, which has every acknowledged write, so it reflects all writes that succeeded before the read.

Strongly consistent reads are **not available on global secondary indexes**, which are updated asynchronously (see below).

**Elsewhere:** Cassandra exposes consistency as a per-request quorum size, while DynamoDB offers a binary choice between any replica and the leader. See [consistency models](../04-distributed-systems/05-consistency-models.md) for what each guarantee means and [CAP and PACELC](../04-distributed-systems/06-cap-and-pacelc.md) for the latency side of the trade-off.

## Capacity: RCUs and WCUs

Provisioned throughput is expressed in **read capacity units (RCUs)** and **write capacity units (WCUs)**:

- **1 RCU**: One strongly consistent read per second of an item up to 4 KB, or two eventually consistent reads
- **1 WCU**: One write per second of an item up to 1 KB
- **Transactional operations cost double**: A transactional read of 4 KB costs 2 RCUs, and a transactional write of 1 KB costs 2 WCUs

Larger items consume proportionally more units, rounded up. When a table or partition exceeds its capacity, requests are throttled with `ProvisionedThroughputExceededException`.

**On-demand mode** removes capacity planning: you pay per request, and the table adapts to traffic. It can absorb up to double its previous peak instantly, but a jump far beyond any previous peak can still be throttled while the table scales.

The main levers are the same either way: keep items small, and project only the attributes each index needs.

## Secondary indexes

The primary key is the only efficient access path by default. Everything else needs a secondary index.

### Local secondary index (LSI)

- Must be defined **when the table is created**
- Uses the **same partition key** as the table, with a **different sort key**
- Consumes the base table's capacity and lives with the base table's partitions
- Supports strongly consistent reads, because it is maintained alongside the base data
- Limits each partition key value to 10 GB of data (items plus index entries), because an item collection cannot be split across partitions

An LSI is an alternate sort order within one partition key. If the base table has `PK=customer_id, SK=order_date`, an LSI on `total_amount` allows range queries by amount within one customer.

### Global secondary index (GSI)

- Can be **added or removed at any time**
- Uses any attributes as its own partition key and sort key, independent of the base table's key schema
- Is stored and partitioned separately, and updated **asynchronously** after the base table write succeeds
- Has its own capacity, and if a GSI runs out of write capacity, writes to the base table are throttled too
- Supports only **eventually consistent reads**

```mermaid
graph LR
    BaseTable["Base table<br/>PK: customer_id<br/>SK: order_date"] -->|async propagation| GSI["GSI<br/>PK: status<br/>SK: order_date"]
    BaseTable --> LSI["LSI<br/>PK: customer_id<br/>SK: total_amount"]
```

A GSI is a projection of the base table onto a new key schema. You choose what to project: all attributes (most storage), only keys (least), or a named subset.

The operational risk is lag. A write can succeed on the base table while the GSI has not caught up yet, so a query on the GSI right after a write may miss the item or return an older version. When freshness matters, read the base table.

**Elsewhere:** a GSI behaves like an asynchronously maintained materialized view. DynamoDB makes that explicit, including in the bill.

## Transactions

DynamoDB supports multi-item transactions across one or more tables in the same account and region:

- `TransactWriteItems`: Up to 100 actions, each a `Put`, `Update`, `Delete`, or `ConditionCheck`, applied all or nothing
- `TransactGetItems`: Up to 100 `Get` actions, read as an isolated set so the result never includes part of another transaction's writes

A transaction is limited to 4 MB in total, and every item is still subject to the 400 KB item size limit.

Internally, a **transaction coordinator** drives a two-phase protocol across the partitions involved: it checks that every condition holds and stages the change, then commits on all of them. See [two-phase commit](../06-architecture-patterns/10-two-phase-commit.md) for the general shape.

Transactions do not queue behind each other. If two concurrent transactions touch the same item, one of them is **cancelled** with a conflict and the caller must retry. Heavy contention on a single item therefore shows up as cancellations, not as slow commits.

### Conditional writes and optimistic locking

Most of the time a full transaction is unnecessary. A single-item write can carry a `ConditionExpression` that the service checks atomically before applying it.

**Optimistic locking** uses this: store a `version` attribute, write with the condition `version = :expected`, and increment the version in the same update. If someone else wrote first, the condition fails and you re-read and retry. That is compare-and-swap on one item, at the normal write cost. See [concurrency control](../04-distributed-systems/09-concurrency-control.md#inside-a-database) for the general optimistic vs pessimistic trade-off.

## DynamoDB Streams

DynamoDB Streams is a durable log of item-level changes, the DynamoDB equivalent of a [change data capture](../05-messaging-and-processing/03-change-data-capture.md) feed.

```mermaid
graph LR
    Table[DynamoDB table] -->|every change| Stream[Stream shards]
    Stream --> Lambda[Lambda function]
    Stream --> KCL[Consumer using the Kinesis Client Library]
```

Each table chooses what a stream record carries: keys only, the new image, the old image, or both images.

- Records appear **exactly once** in the stream, and changes to any one item appear **in the order they were made**
- Stream shards follow the table's partitions, so they split as the table grows
- Records are retained for **24 hours**, so consumers must keep up

For longer retention, a table can instead send its changes to Kinesis Data Streams, which keeps records for a configurable period.

Typical uses are keeping a search index in sync, triggering downstream workflows, and feeding analytics, all without polling the table.

**Elsewhere:** the same idea as a Postgres logical replication slot or a Debezium connector: treat every write as an event that other systems can consume at their own pace. See [messaging patterns](../05-messaging-and-processing/01-messaging-patterns.md).

## Global Tables: multi-region active-active

Global Tables replicate a table across several AWS regions. Each region holds a **full replica** and accepts both reads and writes.

```mermaid
graph LR
    App1["App (us-east-1)"] --> T1["Table replica<br/>us-east-1"]
    App2["App (eu-west-1)"] --> T2["Table replica<br/>eu-west-1"]
    T1 <-->|async replication| T2
```

Replication between regions is **asynchronous** and is driven by DynamoDB Streams, so Streams must be enabled. Under normal conditions a write typically appears in the other regions within about a second.

Conflicts are resolved by **last writer wins**: when two regions write the same item concurrently, the version with the later timestamp, assigned by the service, is kept, and the other write is silently lost.

[Clocks and ordering](../04-distributed-systems/07-clocks-and-ordering.md) explains why timestamp-based resolution can drop writes. If that is not acceptable, route all writes for an item to one home region, or design writes so that concurrent updates touch different items.

In its default mode this is an **active-active** topology that trades cross-region consistency for low write latency in every region and survival of a full region outage. Because replication is asynchronous, writes accepted in a region just before it fails may not have reached the others, so the RPO is not zero. See [multi-region replication](../04-distributed-systems/04-multi-region-replication.md) for the general trade-off space.

## Single-table design

Single-table design is a common DynamoDB pattern. Instead of one table per entity type, as in a relational schema, **several entity types share one table**, distinguished by generic `PK` and `SK` values and a type attribute.

The motivation is access-pattern-first modeling:

- DynamoDB has no joins, so a `Query` or `BatchGetItem` is the only way to fetch related items together
- Storing related entities under the same partition key lets one `Query` return all of them
- Additional access patterns are served by GSIs over generic key attributes

A worked example:

| PK            | SK                 | Type     | Attributes         |
| ------------- | ------------------ | -------- | ------------------ |
| `USER#u1`     | `PROFILE`          | User     | `name`, `email`    |
| `USER#u1`     | `ORDER#2024-01-01` | Order    | `status`, `amount` |
| `USER#u1`     | `ORDER#2024-02-15` | Order    | `status`, `amount` |
| `PRODUCT#p99` | `METADATA`         | Product  | `name`, `price`    |
| `ORDER#o42`   | `ITEM#line1`       | LineItem | `sku`, `qty`       |

A query for `PK = USER#u1 AND begins_with(SK, ORDER#)` returns all orders for that user in one request.

The cost is that the schema lives only in application code. Access patterns must be designed up front, and a new one often needs a new GSI or a data migration. Separate tables remain a reasonable choice when entities are not read together.

## Pattern catalog

| Capability            | DynamoDB mechanism                             | Equivalent elsewhere                                   |
| --------------------- | ---------------------------------------------- | ------------------------------------------------------ |
| Data distribution     | Hashed key ranges split into partitions        | Cassandra token ranges, consistent hashing rings       |
| Storage per replica   | Write-ahead log plus a B-tree of items         | InnoDB clustered index, Postgres heap plus WAL         |
| Replication           | Multi-Paxos group of 3 replicas across AZs     | Raft groups in CockroachDB, Kafka leader and ISR       |
| Secondary access path | GSI (async, own capacity) and LSI (local)      | Materialized views, Cassandra secondary indexes        |
| Read consistency      | Per-request eventual or strongly consistent    | Cassandra per-request consistency levels               |
| Conditional writes    | `ConditionExpression` with a version attribute | Compare-and-swap in etcd, Cassandra lightweight writes |
| Transactions          | Coordinator-driven two-phase, up to 100 items  | Two-phase commit across shards                         |
| Change capture        | DynamoDB Streams (24 hours, ordered per item)  | Postgres logical replication, Debezium                 |
| Multi-region          | Global Tables (async, last writer wins)        | Cassandra multi-datacenter replication                 |
| Throughput control    | RCUs and WCUs, provisioned or on demand        | Cosmos DB request units                                |

## What DynamoDB is not

- **Not a relational engine**: No joins, no foreign keys, and no arbitrary `WHERE` clauses. Access patterns must be designed into the key schema
- **Not a flexible query engine**: There is no ad hoc query planner. A query that matches no key or index schema becomes a full `Scan`, which is slow and expensive at scale
- **Not a time-series database**: Items are addressed by key, not by time across all keys. Use a sort key with a timestamp component and query within one partition key
- **Not an OLAP engine**: For analytics across many items, export to S3 and query it there. See [data warehouses and OLAP](../05-messaging-and-processing/06-data-warehouses-and-olap.md)
- **Not strongly consistent across regions by default**: Global Tables replicate asynchronously with last writer wins
- **Not schema-free in practice**: The schema moves into application code and key design, and a wrong partition key is expensive to fix once the table is full

## Interview talking points

- DynamoDB is a **key-value store with an ordered sort-key dimension**. The architecture follows from that: hash routing to one partition, a replication group per partition, no cross-partition joins
- It is **not** the leaderless Dynamo from the 2007 paper. Each partition has a Multi-Paxos leader, writes need two of three replicas, and strongly consistent reads go to the leader
- The **partition key is the unit of scale**. Adaptive capacity helps uneven traffic, but one hot key value cannot be spread out, so the fix is a key redesign
- **Eventual vs strong consistency is a per-request choice**, at half or full read cost. GSIs are eventually consistent only
- **GSIs update asynchronously**. Reading a GSI right after a write can miss the write, and an under-provisioned GSI throttles base table writes
- **Transactions cost double** and cancel on conflict. For single-item compare-and-swap, a `ConditionExpression` is cheaper
- **Streams are the CDC hook**, with 24-hour retention and per-item ordering
- **Global Tables are active-active with last writer wins**, good for latency-sensitive multi-region writes where conflicts are rare, not for a global ledger
- **Single-table design** optimizes for the access patterns you designed. Say what it costs: an implicit schema and harder evolution

## Reference materials

- [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service (USENIX ATC 2022)](https://www.usenix.org/conference/atc22/presentation/vig)
- [Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
