---
title: "Relational databases"
concepts:
  - primary-and-foreign-keys
  - joins
  - acid-transactions
  - write-ahead-logging
  - normalization
  - denormalization
related:
  - 03-data-storage/02-non-relational-databases.md
  - 03-data-storage/03-sql-vs-nosql.md
  - 03-data-storage/04-database-indexes.md
  - 04-distributed-systems/06-concurrency-control.md
  - 08-deep-dives/02-postgres.md
---

# Relational databases

A relational database stores data in **tables** with a declared schema: named columns, types, and constraints.

The engine can join tables, enforce those constraints, and run **transactions** so several writes succeed or fail together.

Core components:

- **Tables**: Structured storage representing entities (customers, orders)
- **Rows**: Individual records containing specific data instances
- **Columns**: Attributes with a declared type and constraints
- **Primary keys**: Unique identifiers for each row
- **Foreign keys**: References establishing relationships between tables
- **Indexes**: Side structures that make lookups cheap. See [Indexes](./04-database-indexes.md)

This note covers the model, ACID, and normalization. For the other models see [Non-Relational Databases](./02-non-relational-databases.md), and for choosing between them see [SQL vs NoSQL](./03-sql-vs-nosql.md).

## When this is the right tool

Use a relational database when:

- You have **entities and relationships** (customer, order, line item) that you query in more than one shape
- You need **constraints** the app might forget (unique email, foreign key, `CHECK`)
- Several rows must change as **one transaction** (payment plus ledger plus outbox row)
- Ad-hoc SQL and a planner matter more than a single primary-key lookup

It is a poor default when:

- The working set or write QPS no longer fits one primary
- The document *is* the API and you almost never join, so a [document store](./02-non-relational-databases.md) matches the access path better
- You only need cache semantics (Redis), graph walks, or append-only metrics

## Tables, keys, and joins

```plaintext
customers (id PK)
    |
    | 1:N
    v
orders (id PK, customer_id FK)
    |
    | 1:N
    v
order_items (order_id FK, product_id FK)
```

- **Primary key**: Stable identity of a row
- **Foreign key**: A column that must point at an existing primary key (or be NULL)
- **Join**: The engine matches keys at read time

A join is the engine lining rows up by key, at read time, so each fact can be stored once:

```plaintext
customers                    orders
id | name                    id  | customer_id | total
---+-------                  ----+-------------+------
1  | Alice   <------------+  101 | 1           | 40
2  | Bob     <---------+  +- 102 | 1           | 15
                       +---- 103 | 2           | 99

SELECT c.name, o.id, o.total FROM customers c JOIN orders o ON o.customer_id = c.id

name  | order | total
------+-------+------
Alice | 101   | 40
Alice | 102   | 15
Bob   | 103   | 99
```

Alice's name is stored once and appears on two result rows. Renaming her is one update, not one per order.

Normalize so each fact lives in one place, then join when the question needs several facts.

If every screen is "user plus their last 20 posts," you will denormalize or cache. That is an access-path choice, not a reason to abandon the relational model for the system of record.

## SQL (Structured Query Language)

SQL is the declarative interface to the model. You state the result you want, and the planner decides how to get it.

Its operations fall into five categories:

- **Data Query Language (DQL)**: `SELECT`
- **Data Manipulation Language (DML)**: `INSERT`, `UPDATE`, `DELETE`
- **Data Definition Language (DDL)**: `CREATE`, `ALTER`, `DROP`
- **Data Control Language (DCL)**: `GRANT`, `REVOKE`
- **Transaction Control Language (TCL)**: `COMMIT`, `ROLLBACK`

## Transactions and ACID

A **transaction** is a batch of reads and writes that the database treats as one unit.

ACID names the four guarantees the engine gives that unit. The part that matters in an interview is the **scope**. In a relational database the default unit spans many rows across many tables, which is exactly the property most non-relational stores narrow.

### Atomicity

All of the statements commit, or none do.

Example: A transfer that debits A and credits B cannot leave only the debit applied after a crash.

```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; -- Both updates succeed, or both rollback
```

The engine uses a log plus rollback (undo) to make that true.

### Consistency

The database only commits states that pass **declared** constraints:

- **Entity integrity**: Primary key is unique and not null
- **Referential integrity**: Foreign key targets exist
- **Domain integrity**: Enforced via `CHECK`, `NOT NULL`, and unique constraints

The word "declared" is load-bearing. A `CHECK` covers rules that fit in one row:

```sql
CHECK (quantity > 0 AND total_amount >= 0)
```

"Order total equals the sum of its lines" spans two tables, and the major engines reject subqueries inside a `CHECK`. That invariant is a guarantee only if you enforce it with a trigger, or in application code running inside the **same** transaction. The engine holds whatever you declared. It does not infer the rule for you.

### Isolation

Concurrent transactions should not trample each other.

How much they can see of each other is the **isolation level**, and that is a long topic of its own: dirty reads, phantoms, write skew, locks vs MVCC. See [Database Concurrency Control](../04-distributed-systems/06-concurrency-control.md#inside-a-database).

### Durability

After `COMMIT` returns, a crash must not lose the transaction.

The usual implementation is **write-ahead logging (WAL)**:

1. Write the change to the log and flush it (or group-commit several transactions)
2. Tell the client success
3. Later, checkpoint those changes into data files

If you crash between steps 2 and 3, recovery replays the log.

```plaintext
client  ->  COMMIT
               |
               v
          WAL flush   <-  durability happens here
               |
               v
          data files (checkpoint, later)
```

### Where BASE fits

**BASE** (Basically Available, Soft state, Eventual consistency) is the label usually attached to non-relational stores. It is best read as the same four concerns with two dials turned: the atomic unit shrinks to one key, document, or partition, and consistency becomes something replicas reach *eventually* rather than at `COMMIT`.

It is not a hard property of the category. Plenty of non-relational products keep a single primary and a narrow but strict transaction. See [ACID and BASE](./02-non-relational-databases.md#acid-and-base) for the row-by-row contrast and for what the popular products actually default to.

## Normalization

Normalization reduces redundancy and prevents update anomalies by organizing tables according to normal forms. Each form removes one kind of duplication by moving a fact to the table that actually owns it.

### First normal form (1NF)

Requirements:

- **Atomic values**: Each column contains indivisible values
- **Unique rows**: No duplicate rows allowed
- **Primary key**: Each table must have a primary key
- **No repeating groups**: No repeating columns (for example phone1, phone2, phone3)

`Phones` and `Orders` each pack a list into one cell. After 1NF, each repeating group becomes its own table:

```plaintext
BEFORE (violates 1NF)
CustomerID | Name     | Phones             | Orders
1          | John Doe | 555-1234, 555-5678 | Laptop, Mouse

AFTER
Customers               CustomerPhones          Orders
CustomerID | Name       CustomerID | Phone      OrderID | CustomerID | Product
1          | John Doe   1          | 555-1234   1       | 1          | Laptop
                        1          | 555-5678   2       | 1          | Mouse
```

### Second normal form (2NF)

Requirement: 1NF, plus every non-key attribute depends on the **entire** primary key (no partial dependencies).

The key is the pair (`PlayerID`, `ItemType`), but `PlayerRating` depends on `PlayerID` alone, so it is duplicated on every row for that player. After 2NF, it moves to a table keyed by what it actually depends on:

```plaintext
BEFORE (violates 2NF)
PlayerID | ItemType | ItemQuantity | PlayerRating
jodge1   | amulets  | 2            | Intermediate    <- repeated per item
jodge1   | rings    | 4            | Intermediate    <- repeated per item
gilal9   | coins    | 20           | Advanced

AFTER
PlayerItems                          Players
PlayerID | ItemType | ItemQuantity   PlayerID | PlayerRating
jodge1   | amulets  | 2              jodge1   | Intermediate
jodge1   | rings    | 4              gilal9   | Advanced
gilal9   | coins    | 20
```

### Third normal form (3NF)

Requirement: 2NF, plus no transitive dependencies. Non-key attributes depend only on the key, not on each other.

`PlayerID` determines `PlayerSkillLevel`, which in turn determines `PlayerRating`. After 3NF, the derived attribute moves to the table that owns the rule:

```plaintext
BEFORE (violates 3NF)
PlayerID | PlayerRating | PlayerSkillLevel
jodge1   | Intermediate | 6
gilal9   | Advanced     | 9

AFTER
Players                       RatingLevels
PlayerID | PlayerSkillLevel   SkillLevel | Rating
jodge1   | 6                  0-4        | Beginner
gilal9   | 9                  5-7        | Intermediate
                              8-10       | Advanced
```

Higher forms exist (BCNF, 4NF), but 3NF is where practical OLTP schemas stop. Past that point you are usually trading readability for edge cases that a constraint handles better.

### Why you still denormalize

Joins cost CPU and I/O. Read-heavy paths often keep a copy:

- `orders.customer_email` duplicated so the list page does not join
- A summary table or materialized view for dashboards
- A cache in Redis for the hot document

You then own **refresh**, via a database trigger, an application dual-write, or a nightly job.

The trade-off:

- Reads get faster
- Writes get more places to update
- Staleness becomes a product decision

Non-relational stores make the same trade, but they usually **start** denormalized because there is no cheap join planner to fall back on.

## How a query actually runs

SQL is declarative, so the **planner** picks an access path.

Typical choices:

- Sequential scan of the heap
- Index lookup or range scan. See [Indexes](./04-database-indexes.md)
- Nested loop, hash, or merge join
- Sort and aggregate

`EXPLAIN` (and `EXPLAIN ANALYZE`) is how you see that plan. "Add an index" without looking at the plan is guessing.

On one well-indexed primary, most SQL optimization is:

1. Index the columns you filter and join on
2. Stop selecting columns you do not need
3. Avoid exploding joins (`SELECT *` from 1:N twice)
4. Keep transactions short

## Constraints vs the application

Put invariants in the database if a missed check is expensive:

- Unique email
- A foreign key, so you cannot orphan line items
- `CHECK (quantity > 0)`

The app will have bugs. A constraint is the last line of defense.

Do not expect the database to enforce rules that need other services (inventory in a warehouse API) or external systems. Those stay in the app or in a saga.

## Order of moves

1. Correct schema and constraints for the invariants
2. Indexes for the real `WHERE`, `JOIN`, and `ORDER BY` list
3. Isolation level appropriate to the anomalies you cannot tolerate
4. Replicas for failover and read offload
5. Partition or shard when one primary cannot hold the writes or the data

## Interview talking points

- Relational means **tables, keys, joins, transactions**, not "we use SQL."
- ACID is atomic commit, declared constraints, isolation, and WAL durability over a unit that spans **many rows in many tables**. That scope is what BASE narrows.
- Normalize to avoid update anomalies. Denormalize a **named** read path and say how you refresh it.
- Scale reads with replicas and scale writes with partitioning. Do not start with "maybe Mongo."
