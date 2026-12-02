---
title: "DynamoDB internals"
concepts:
  - consistent-hashing
  - partition-key-sort-key
  - request-routing
  - read-consistency
  - local-secondary-index
  - global-secondary-index
  - dynamo-streams
  - global-tables
  - single-table-design
  - optimistic-locking
related:
  - 04-distributed-systems/01-hashing.md
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/04-database-indexes.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/06-concurrency-control.md
  - 04-distributed-systems/05-cap-and-pacelc-theorems.md
  - 04-distributed-systems/04-multi-region-replication.md
---

# DynamoDB internals

DynamoDB is Amazon's fully managed, serverless key-value and document store built for single-digit millisecond latency at any scale.

This document treats DynamoDB as a **case study**, not a configuration manual.

The goal is to understand the problems it was built to solve, why the data model and architecture look the way they do, what each design decision costs, and which of those ideas transfer to other distributed systems discussions.

## The problem DynamoDB was built to solve

Amazon's internal services in the early 2000s were hitting the ceiling of relational databases:

- Schema changes were expensive at high table sizes
- Joins required co-locating data or accepting multi-hop latency
- Relational engines were difficult to scale out horizontally — vertical scaling hit real hardware limits
- Write throughput at the scale of shopping carts, session state, and product catalogs was unpredictable

The 2007 Dynamo paper described a system built around a single priority: **predictable, low-latency reads and writes at any scale, at the cost of a constrained data model and eventual consistency**. DynamoDB is the managed, productized descendant of that internal system.

The core trade-off is explicit: by restricting access patterns to key-based lookups, the system can route every request to exactly one shard without coordination, achieving O(1) latency that does not degrade as the table grows.

## Core abstraction: tables, items, and keys

A DynamoDB table holds **items**. An item is a collection of **attributes** (typed key-value pairs). There is no fixed schema — different items in the same table can have different attributes.

Every item is identified by its **primary key**, which takes one of two forms:

| Primary key form             | Composition                                | Use case                          |
| ---------------------------- | ------------------------------------------ | --------------------------------- |
| Simple (partition key only)  | One attribute, hashed to a shard           | Unique-entity lookups             |
| Composite (partition + sort) | Two attributes: hash-routed + range-sorted | One-to-many relationships, ranges |

- **Partition key (PK)**: The hash key. Its value is passed through a hash function to determine which storage node holds the item. All items with the same partition key reside in the same partition, sorted by the sort key.
- **Sort key (SK)**: The range key. Within a partition, items are sorted lexicographically by this attribute, enabling range queries (`begins_with`, `between`, comparison operators).
- **Attributes**: Everything else. No schema enforcement beyond the primary key. Attribute types: String, Number, Binary, Boolean, Null, List, Map, Set.

```mermaid
graph TD
    Table[Table: orders] --> PK1["PK: customer#C1"]
    Table --> PK2["PK: customer#C2"]
    PK1 --> SK1["SK: order#2024-01-01#001<br/>attrs: {status, amount, ...}"]
    PK1 --> SK2["SK: order#2024-01-02#007<br/>attrs: {status, amount, ...}"]
    PK1 --> SK3["SK: profile<br/>attrs: {name, email, ...}"]
    PK2 --> SK4["SK: order#2024-01-03#099<br/>attrs: {status, amount, ...}"]
```

This composite key shape — storing heterogeneous entity types under the same partition key — is the foundation of **single-table design** (covered in the pattern catalog below).

## Partitioning and request routing

### Consistent hashing

DynamoDB distributes data across storage nodes using **consistent hashing** on the partition key. The hash space is a ring; storage nodes own arcs of that ring. When a node is added or removed, only the items on adjacent arcs need to move — not a full reshuffle.

See [hashing](../04-distributed-systems/01-hashing.md) for the general mechanism and the virtual-node trick that improves balance.

DynamoDB uses virtual nodes extensively: each physical storage node is responsible for many small arcs of the ring. This smooths out load imbalance as nodes join and leave, and lets the system adjust load without manual intervention.

### Partition limits and adaptive capacity

Each partition has a throughput budget. Historically, this was fixed at provisioned capacity divided by partition count. The current service uses **adaptive capacity**: it detects hot partitions and automatically rebalances capacity from cold to hot partitions within a table.

The practical implication: a **hot partition key** (a single key receiving a disproportionate share of reads or writes) is still a ceiling, because one item can only live on one partition. No amount of provisioned throughput fixes a design where all writes hammer the same PK.

**Elsewhere:** this is the same hot-shard problem as in Cassandra and Kafka. The solution space is always: redesign the key (add entropy), time-bucket (append a date or shard suffix), or fan-out reads to multiple copies.

### Request routing

```mermaid
graph LR
    Client --> Router[Request Router]
    Router --> SN1[Storage Node<br/>owns partition]
    SN1 --> RL[Leader replica]
    RL --> RF1[Follower replica 1]
    RL --> RF2[Follower replica 2]
```

A request router (the DynamoDB front-end fleet) hashes the partition key, consults a metadata service to locate the storage node owning that hash range, and forwards the request directly. No scatter-gather — a single-item read or write touches exactly one storage node.

Each partition is replicated across **three storage nodes** in separate Availability Zones within a region. Writes go through a **leader replica** (Paxos-based consensus among the three replicas). The leader is always in one of the three AZs; a leader failure triggers a re-election from one of the followers.

## Write path

A `PutItem`, `UpdateItem`, or `DeleteItem` follows this sequence:

1. Router hashes the PK and identifies the leader storage node for that partition.
2. The leader writes the mutation to its **write-ahead log** (append-only, durable before the ack).
3. The leader replicates the log entry to at least one follower before acknowledging success. This is a **quorum write** among the three replicas; with three replicas, a majority of two must commit.
4. The client receives a successful response. The third replica applies the log entry asynchronously.

A write is durable the moment the client receives success: the WAL entry is on at least two of three replicas in separate AZs.

**Elsewhere:** this is the same leader-follower replication shape as Postgres streaming replication or Kafka's ISR. The difference is that DynamoDB makes this topology per-partition (thousands of independent Paxos groups) rather than one leader for the entire datastore.

## Read path and consistency

A read (GetItem, Query, Scan) has two consistency modes:

| Mode                      | What it reads       | Latency         | When to choose                                       |
| ------------------------- | ------------------- | --------------- | ---------------------------------------------------- |
| **Eventually consistent** | Any replica         | Lower           | Default; fine when staleness is tolerable            |
| **Strongly consistent**   | Leader replica only | Slightly higher | When reading your own writes or enforcing invariants |

An eventually consistent read is served by any of the three replicas — including one that may lag a few milliseconds behind the leader. A strongly consistent read goes directly to the leader.

**Strongly consistent reads cannot be used with Global Secondary Indexes** — GSI replicas are asynchronously updated and can never offer strong consistency.

**Elsewhere:** this is the same PACELC trade-off as Cassandra's tunable consistency, but DynamoDB's strong consistency is binary (read from leader or not), not a quorum parameter. See [CAP and PACELC](../04-distributed-systems/05-cap-and-pacelc-theorems.md).

## Capacity: RCUs and WCUs

DynamoDB charges and throttles in terms of **Request Capacity Units**:

- **1 RCU** = one strongly consistent read of up to 4KB, or two eventually consistent reads of up to 4KB
- **1 WCU** = one write of up to 1KB

These units govern both billing and throttling. When a table or partition exceeds its provisioned throughput, DynamoDB returns a `ProvisionedThroughputExceededException`. With **on-demand mode**, the table auto-scales without pre-provisioning; the trade-off is higher per-unit cost and a cold-start burst limit.

Capacity planning discipline: oversized item payloads burn RCUs proportionally. Keeping items small and projecting only needed attributes in indexes are the primary levers.

## Secondary indexes

The primary key is the only way to query DynamoDB efficiently by default. Everything else requires a secondary index.

### Local Secondary Index (LSI)

- Defined **at table creation time** (cannot be added later)
- Uses the **same partition key** as the table, but a **different sort key**
- Shares the provisioned throughput and partition space of the base table
- Supports strongly consistent reads (because it lives in the same partition)

An LSI is essentially an alternate sort order within a partition. If the base table has `PK=customer_id SK=order_date`, an LSI could add `SK=total_amount` to allow range queries by amount within a customer.

### Global Secondary Index (GSI)

- Can be **added or removed at any time**
- Uses any attribute(s) as a partition key and sort key — entirely independent of the base table's key schema
- Stored in a **separate internal table**, updated **asynchronously** from writes to the base table
- Has its own provisioned capacity (or shares on-demand)
- Only supports **eventually consistent reads**

```mermaid
graph LR
    BaseTable["Base Table<br/>PK: customer_id<br/>SK: order_date"] -->|async replication| GSI["GSI<br/>PK: status<br/>SK: order_date"]
    BaseTable --> LSI["LSI<br/>PK: customer_id<br/>SK: total_amount"]
```

A GSI is a projection of the base table's data onto a new key schema. You choose which attributes to project: all attributes (costly in storage), only keys (cheapest), or a named subset.

GSI update lag is the key operational risk: if the base table write succeeds but the GSI write falls behind, a query on the GSI may miss or return a stale version of the item. For strongly consistent reads, go back to the base table.

**Elsewhere:** a GSI is conceptually similar to a materialized view in a relational engine — maintained asynchronously, eventually consistent, can lag, cannot be part of a foreign key. The difference is that DynamoDB makes it explicit and charges for it separately.

## Transactions

DynamoDB supports multi-item, multi-table transactions via `TransactWriteItems` and `TransactGetItems`:

- `TransactWriteItems`: Up to 100 items across any tables. Atomically applies a mix of `Put`, `Update`, `Delete`, and `ConditionCheck` operations. All-or-nothing.
- `TransactGetItems`: Up to 100 items across any tables. Returns a consistent snapshot of the requested items as of transaction start.

Under the hood, DynamoDB uses a **two-phase commit** protocol across the involved storage nodes. A transaction coordinator manages the prepare and commit phases; the coordinator is not a single point of failure because its state is also persisted.

Transaction cost is exactly **double the normal RCU/WCU** (the protocol reads and locks before committing). There is a 400KB item-size limit and a 4MB total transaction payload limit.

Transactions do not scale infinitely: contention on the same item serializes transactions at the partition level. For high-throughput writes to the same item, optimistic locking with `ConditionExpression` is cheaper and usually sufficient.

**Optimistic locking** in DynamoDB: add a `version` attribute to items, include a `ConditionExpression` checking the current version on writes, increment the version in the update. No transaction needed; the condition check provides the compare-and-swap.

**Elsewhere:** see [database concurrency control](../04-distributed-systems/06-concurrency-control.md#inside-a-database) for the general optimistic vs. pessimistic locking trade-off. DynamoDB's condition expressions are the NoSQL equivalent of an atomic compare-and-swap.

## DynamoDB Streams

DynamoDB Streams is a time-ordered, sharded, durable log of item-level changes — the DynamoDB equivalent of a change data capture (CDC) feed.

```mermaid
graph LR
    Table[DynamoDB Table] -->|every write| Stream[Stream shard]
    Stream --> Lambda[Lambda function]
    Stream --> KDS[Kinesis Data Streams]
    Stream --> Consumer[Custom consumer]
```

Stream records contain:

- The item's new image (state after write)
- The item's old image (state before write, if configured)
- Both images
- Keys only

Each stream shard corresponds to a table partition. As the table grows and splits, the stream shards grow in parallel. Stream records are retained for **24 hours**.

A common pattern: use Streams to propagate changes to a secondary search index (Elasticsearch/OpenSearch), to trigger downstream workflows (Lambda), or to replicate data to another system asynchronously.

**Elsewhere:** this is the same CDC pattern as Postgres's logical replication slot, Kafka as a change log, or Debezium on top of a RDBMS. The transferable idea is treating writes as an event stream that other systems can consume at their own pace. See [messaging patterns](../05-messaging-and-processing/01-messaging-patterns.md).

## Global Tables: multi-region active-active

Global Tables extends replication across AWS regions. Each region holds a **full replica** of the table and can accept reads and writes independently.

```mermaid
graph LR
    App1["App (us-east-1)"] --> T1["Table replica<br/>us-east-1"]
    App2["App (eu-west-1)"] --> T2["Table replica<br/>eu-west-1"]
    T1 <-->|async replication| T2
```

Replication is **asynchronous** and uses DynamoDB Streams internally: writes in one region stream to replicas in other regions, which apply them. Typical replication lag is sub-second under normal conditions.

Conflict resolution uses **last-writer-wins** based on wall-clock timestamp (the `_ab_start_time` attribute). Concurrent writes to the same item in different regions result in one silently winning. If your use case cannot tolerate that, write-route to a single primary region for that item, or use a version attribute and application-side merge.

This is an **active-active, multi-master** topology: all replicas accept writes. It trades strong global consistency for lower latency writes everywhere and high availability across region failures. See [multi-region replication](../04-distributed-systems/04-multi-region-replication.md) and [database replication](../04-distributed-systems/02-database-replication.md) for the general trade-off space.

**What Global Tables is not:** it is not a synchronous multi-region commit. If a region loses connectivity, writes accepted in that region will eventually replicate but may conflict with concurrent writes in other regions. RPO is non-zero.

## Single-table design

Single-table design is the dominant pattern for DynamoDB applications. Instead of one table per entity type (as in a relational schema), **all entity types live in a single table**, distinguished by generic PK/SK attribute values and item type markers.

The motivation is access-pattern-first modeling:

- DynamoDB has no joins — a query or `BatchGetItem` is the only way to fetch items together
- Storing related entities in the same partition (same PK, different SK) enables fetching them in one round-trip
- Multiple access patterns on different shapes of data are satisfied by GSIs on projected attributes

A worked example:

| PK            | SK                 | Type     | Attributes         |
| ------------- | ------------------ | -------- | ------------------ |
| `USER#u1`     | `PROFILE`          | User     | `name`, `email`    |
| `USER#u1`     | `ORDER#2024-01-01` | Order    | `status`, `amount` |
| `USER#u1`     | `ORDER#2024-02-15` | Order    | `status`, `amount` |
| `PRODUCT#p99` | `METADATA`         | Product  | `name`, `price`    |
| `ORDER#o42`   | `ITEM#line1`       | LineItem | `sku`, `qty`       |

A query for `PK=USER#u1 SK begins_with ORDER` returns all orders for that user in one request, with no joins.

The cost is that the schema is implicit: nothing enforces consistent attribute names or types. Access patterns must be designed upfront; adding a new access pattern often requires a new GSI or a table re-design.

## Pattern catalog

| Capability             | DynamoDB mechanism                           | Equivalent elsewhere                           |
| ---------------------- | -------------------------------------------- | ---------------------------------------------- |
| Data distribution      | Consistent hashing on partition key          | Cassandra vnodes, Kafka partition assignment   |
| Primary storage        | Partition → sorted B-tree of items           | InnoDB clustered index, Cassandra SSTable      |
| Secondary access path  | GSI (async, own capacity) / LSI (sync)       | Postgres partial index, materialized view      |
| Replication            | Paxos among 3 AZ replicas per partition      | Kafka ISR, Postgres synchronous replication    |
| Multi-region           | Global Tables (async, last-writer-wins)      | Cassandra multi-DC, CockroachDB geo-partitions |
| Change capture         | DynamoDB Streams (24h, shard-per-part.)      | Postgres logical replication, Debezium, Kafka  |
| Transactions           | 2PC, all-or-nothing, 100-item limit          | Postgres MVCC, MongoDB multi-doc transactions  |
| Optimistic concurrency | ConditionExpression + version attribute      | CAS in Redis, compare-and-swap in etcd         |
| Read consistency       | Eventually consistent or strongly consistent | Cassandra QUORUM, Zookeeper linearizable reads |
| Throughput control     | RCU/WCU (provisioned or on-demand)           | Cassandra token awareness, Spanner TUs         |

## What DynamoDB is not

- Not a relational engine: no joins, no foreign keys, no arbitrary WHERE clauses. Access patterns must be designed into the key schema.
- Not a document store with flexible querying: unlike MongoDB, there is no ad hoc query planner. Queries that do not match a table or GSI key schema require a full Scan (expensive and unacceptable at scale).
- Not a time-series database: items are addressed by key, not by time range across all keys. Use a sort key with a timestamp component and query within a partition.
- Not an OLAP engine: DynamoDB is row-oriented and key-routed. For analytics across many items, export via DynamoDB Streams or use S3+Athena.
- Not a strongly consistent multi-region store: Global Tables is eventually consistent across regions. For global strong consistency, consider Spanner or CockroachDB.
- Not schema-free in practice: the absence of enforced schema shifts the burden to the application and access-pattern design. Incorrect PK choices are expensive to fix after a table is populated.

## Interview talking points

- DynamoDB is a **key-value store with a sort-key range dimension** — the entire architecture flows from that choice: consistent hashing for routing, Paxos per partition for durability, no cross-partition joins.
- The partition key is the **unit of scale and the ceiling for throughput** — a hot PK cannot be healed by more capacity; it requires a schema redesign (add entropy, time-bucket, or fan-out).
- **Eventually consistent vs. strongly consistent** is a per-request choice. Strong consistency goes to the leader; GSIs can never be strongly consistent.
- **GSI replication is async**: a successful write to the base table does not guarantee the GSI is updated. Applications that read the GSI immediately after a write must tolerate lag or go back to the base table.
- **Transactions cost 2× RCU/WCU** and use 2PC under the hood. For single-item CAS, `ConditionExpression` is cheaper and sufficient.
- **Global Tables is active-active with last-writer-wins conflicts** — the right design for latency-sensitive multi-region write workloads where conflict probability is low, not for globally consistent inventory or financial ledgers.
- **DynamoDB Streams is the CDC hook** — the way to propagate changes to search indexes, caches, or downstream pipelines without polling.
- **Single-table design** is not a universal best practice — it optimizes for the access patterns you designed for and makes all others expensive or impossible. Know the trade-offs: schema implicit in code, GSIs needed for alternate access, harder to evolve.
- Translate the CAP position out loud: DynamoDB within a region is CP (linearizable reads from leader, partition-tolerant). Across regions via Global Tables it is AP (all replicas accept writes, eventual convergence).

## Reference materials

- [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service (USENIX ATC 2022)](https://www.usenix.org/conference/atc22/presentation/vig)
- [Dynamo: Amazon's Highly Available Key-Value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service](https://cdn.amazon.science/33/9d/b77f13fe49a798ece85cf3f9be6d/amazon-dynamodb-a-scalable-predictably-performant-and-fully-managed-nosql-database-service.pdf)
