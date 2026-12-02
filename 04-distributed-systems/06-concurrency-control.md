---
title: "Concurrency control"
concepts:
  - critical-section
  - mutual-exclusion
  - mutex
  - semaphore
  - atomic-operations
  - race-condition
  - deadlock
  - priority-inversion
  - transaction-isolation-levels
  - concurrency-anomalies
  - write-skew
  - mvcc
  - snapshot-isolation
  - pessimistic-locking
  - optimistic-concurrency-control
  - lock-contention-and-hotspots
related:
  - 02-scalability-and-reliability/03-reliability.md
  - 02-scalability-and-reliability/10-resilience.md
  - 02-scalability-and-reliability/12-observability.md
  - 03-data-storage/01-relational-databases.md
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/03-database-partitioning.md
  - 08-deep-dives/02-postgres.md
---

# Concurrency control

Concurrency control keeps shared state correct when several actors read and write it at the same time.

The problem shows up at three scopes, and the tools change with each one even though the failure modes rhyme:

| Scope                      | Who races                              | Who enforces order                  | Typical tools                                       |
| -------------------------- | -------------------------------------- | ----------------------------------- | --------------------------------------------------- |
| Inside a process           | Threads or coroutines                  | The runtime and your code           | Mutexes, semaphores, atomics, bounded queues        |
| Inside a database          | Transactions from many sessions        | The database engine                 | Isolation levels, row locks, MVCC, version checks   |
| Across replicas and shards | Nodes that each order their own writes | Nobody, unless you add coordination | Routing, colocation, 2PC, consensus, fencing tokens |

The same bug appears at each scope. Two actors read a value, both compute a new one from it, and the second write erases the first. In a process that's a **race condition** on a counter. In a database it's a **lost update** on a balance. Across nodes it's two replicas accepting conflicting writes.
Correctness is never free, since it is paid for in latency and throughput, so the goal at every scope is the **weakest mechanism that still protects the invariant you actually have**.

Concurrency is also where many reliability failures come from, and it is easy to miss because nothing looks broken: the host is healthy, the service is available, and the dashboard is green while the data quietly goes wrong.
The failure modes in [Reliability](../02-scalability-and-reliability/03-reliability.md) (race conditions, lost updates, duplicate side effects) are usually concurrency bugs.
Several patterns in [Resilience](../02-scalability-and-reliability/10-resilience.md) are concurrency primitives underneath: a bulkhead is a bounded thread pool, a concurrency limit on a dependency is a semaphore, and backpressure is what a bounded queue does when it is full.

## Core concepts

- **Critical section**: Code that accesses shared mutable state
- **Mutual exclusion**: Only one execution context enters a critical section at a time
- **Progress/liveness**: The system keeps making forward progress
- **Fairness**: No actor is starved indefinitely

## Inside a process

### Race condition

The program's result depends on thread or process timing, not just on logic.

```plaintext
counter = 0

Thread A: read 0 ---------------- write 1
Thread B:        read 0 ------------------- write 1

Two increments happened; the counter shows 1. One update was lost.
```

Every primitive below exists to make that interleaving impossible, either by letting only one thread into the read-modify-write at a time (locks) or by making the read-modify-write a single indivisible step (atomics).

### Synchronization primitives

#### Mutex / lock

- Simplest mutual exclusion primitive
- Good for protecting short critical sections

Example: protect a shared in-memory balance map during update (`lock -> read/modify/write -> unlock`). If two threads update the same account, the lock ensures one completes before the other starts.

#### Read-write lock

- Many concurrent readers, exclusive writer
- Useful for read-heavy shared structures

Example: an in-memory product catalog with frequent reads and occasional updates. Multiple readers query simultaneously, and a refresh job takes the write lock to replace the snapshot safely.

A continuous stream of readers can starve the writer, so most implementations offer a writer-preferring mode.

#### Semaphore

- Controls access to a limited pool (for example, at most 20 workers)
- Can be binary (equivalent to a mutex) or counting

Example: limit outbound calls to a third-party API to 50 concurrent requests. Each worker acquires one permit before the call and releases it after the response, which prevents connection and resource exhaustion during traffic spikes.

This is exactly the bulkhead pattern from [Resilience](../02-scalability-and-reliability/10-resilience.md), implemented in-process.

#### Condition variable

- Allows threads to sleep until a condition becomes true
- Typically used with a mutex for producer-consumer patterns

Example: a consumer waits while the queue is empty; a producer pushes an item and signals the condition; the consumer wakes up, **re-checks** the condition, and processes the item.

The re-check matters: threads can wake spuriously, or another consumer may have taken the item first, so always wait in a loop rather than assuming the condition holds on wake-up.

#### Atomic operations and compare-and-swap

- Hardware-level operations that complete indivisibly, with no lock to acquire or release
- **Compare-and-swap (CAS)**: Update a value only if it still holds the expected value, otherwise retry
- Cheaper than a mutex under low contention, and they cannot deadlock

Example: an atomic increment on a metrics counter removes the read-modify-write race entirely; a CAS loop on a status field applies a state transition only if no one else changed the state first.

Lock-free structures built from CAS are fast but hard to get right, and they can still livelock under heavy contention. Reach for a plain lock first, and for an atomic only when the state is a single word or contention is measured to be a problem.

CAS is the in-process form of **optimistic concurrency control**. The database version of the same idea, `UPDATE ... WHERE version = 7`, appears [below](#optimistic-concurrency-control).

### Liveness problems

Locks fix races but introduce a new class of failure: the program stops making progress.

#### Deadlock

Two or more actors wait forever on each other.

```mermaid
graph LR
    A[Thread A<br/>holds X] -->|waits for| Y((Resource Y))
    B[Thread B<br/>holds Y] -->|waits for| X((Resource X))
    Y -.held by.-> B
    X -.held by.-> A
```

A deadlock requires four conditions at once: **mutual exclusion**, **hold-and-wait**, **no preemption**, and **circular wait**. Breaking any one prevents it, which is why the two most common fixes are a consistent global lock ordering (breaks circular wait) and lock timeouts (break no-preemption).

Databases hit the same cycle when two transactions lock the same rows in opposite order. There, the engine detects the cycle and aborts one transaction as the victim, so it surfaces as a retryable error rather than a hang. See [deadlocks in the database](#deadlocks-in-the-database).

#### Livelock

Threads keep reacting, but no useful progress is made. Two workers repeatedly release and retry the same lock "to be polite"; both stay active, neither completes. Randomized backoff breaks the symmetry, in the same way jitter breaks synchronized retries.

#### Starvation

One thread never gets CPU time or lock access. Many short high-priority tasks keep taking a shared lock, and a low-priority task waits indefinitely.

#### Priority inversion

A high-priority task waits on a lower-priority holder:

1. Low-priority thread holds lock `L`
2. High-priority thread needs `L` and blocks
3. Medium-priority thread keeps running, preventing the low-priority thread from running and releasing `L`

The standard mitigation is **priority inheritance**: the lock holder temporarily inherits the priority of the highest-priority waiter so it can finish and release.

## Inside a database

A database solves the same problem for transactions instead of threads. The engine, not your code, decides what interleavings are allowed, and the contract it offers is the **isolation level**.

Two questions decide every case:

1. Which **anomaly** would break this workflow?
2. Is the cheapest defense a **lock**, a **version check**, or a stronger **isolation level**?

This section describes transactions racing on one node, a single primary ordering its own commits. Replica reads and cross-shard transactions are covered in [across replicas and shards](#across-replicas-and-shards).

### Concurrency anomalies

Ordered roughly from the ones every engine already prevents to the ones that survive most production configurations.

#### Dirty write

One uncommitted write overwrites another uncommitted write. Every mainstream engine prevents this at every isolation level by holding a row's write lock until commit. It mostly matters as the reason those write locks exist at all.

#### Dirty read

A transaction reads data written by another transaction that has not committed yet. If the writer then rolls back, the reader acted on a value that never existed.

#### Non-repeatable read

Inside one transaction, the same row is read twice and returns different values because another transaction committed an update in between.

1. Transaction A reads record X = 100
2. Transaction B writes X = 90 and commits
3. Transaction A reads X again and gets 90: a row it already read changed underneath it

#### Phantom read

A transaction repeats a **range** query and gets extra or missing rows, because another transaction inserted or deleted rows matching the predicate.

1. Transaction A reads all records with `age > 18`
2. Transaction B inserts a record with `age = 19` and commits
3. Transaction A repeats the query and now sees a row that was not there before

The difference from a non-repeatable read is *what* changed: a row you already read, versus the **set** of rows matching a predicate.

#### Lost update

Two transactions read the same value, each computes a new value from it, and both write back. The second write silently erases the first. This is the race condition from earlier, one level up.

1. Balance = 100
2. Transaction A reads 100, Transaction B reads 100
3. A writes 90, B writes 80
4. Final value is 80: A's deduction is gone

The cheapest fix is to stop round-tripping the value through the application: `UPDATE accounts SET balance = balance - 10 WHERE id = 42` is applied atomically by the engine, the database equivalent of an atomic increment. When the new value cannot be written as an in-place expression, you need a lock or a version check instead.

#### Write skew

Two transactions read overlapping state, then each writes a **different** row. Each write is individually legal, but together they break an invariant that spans rows. Because no single row was concurrently modified, row-level locks and snapshot reads both miss it.

Classic example, "at least one doctor must be on call":

```plaintext
on_call = {doctor1, doctor2}

Txn A: count on_call = 2 (ok) -- set doctor1 off -- commit
Txn B: count on_call = 2 (ok) -- set doctor2 off -- commit

on_call = {}   invariant violated, yet no row was written twice
```

Write skew is the anomaly snapshot isolation does **not** prevent, which is what makes it the interesting one in interviews. Fixes: run `SERIALIZABLE`, lock the rows you *read* (`SELECT ... FOR UPDATE` over the whole set), or materialize the invariant into a single row you can lock (an `on_call_count` row).

### Isolation levels

An isolation level is the database's promise about which of the anomalies above you will not see.

| Isolation level                      | Prevents                                | Still allows                                             | Notes                                                             |
| ------------------------------------ | --------------------------------------- | -------------------------------------------------------- | ----------------------------------------------------------------- |
| Read uncommitted                     | Dirty writes                            | Dirty reads, and everything below                        | Rarely useful; PostgreSQL treats it as read committed             |
| Read committed                       | Dirty reads                             | Non-repeatable reads, phantoms, lost updates, write skew | Default in PostgreSQL, Oracle, and SQL Server                     |
| Repeatable read / snapshot isolation | Non-repeatable reads, most lost updates | Write skew; phantoms depending on the engine             | Default in InnoDB, which also blocks most phantoms with gap locks |
| Serializable                         | Everything above                        | Nothing in this list                                     | Highest cost: retryable aborts under SSI, or blocking under 2PL   |

The names are not portable. PostgreSQL's `REPEATABLE READ` and Oracle's `SERIALIZABLE` are both snapshot isolation; InnoDB's `REPEATABLE READ` adds gap locks that block most phantoms. Ask what an engine prevents, not what it calls the level.

Stronger is not free: `SERIALIZABLE` costs either aborts you have to retry (PostgreSQL's serializable snapshot isolation) or blocking (two-phase locking). Most engines let you set the level per transaction, so raise it on the few transactions that need it rather than globally.

### How engines implement isolation

#### Two-phase locking

Take locks as you go, shared for reads and exclusive for writes, and release none until commit. Correct and easy to reason about, but readers block writers and writers block readers, so throughput collapses under contention. Today it survives mainly as the model behind `SERIALIZABLE` in engines without SSI, and as what `FOR UPDATE` gives you on a single row.

#### MVCC

Modern engines (PostgreSQL, InnoDB, Oracle) keep **multiple versions** of each row. A write creates a new version stamped with the writing transaction; a reader gets a **snapshot**, the set of versions committed as of a chosen point in time. The headline consequence is that **readers do not block writers and writers do not block readers**; only writer/writer conflicts on the same row actually wait.

Isolation levels then fall out of *when* the snapshot is taken:

- **Read committed**: A fresh snapshot at the start of every statement, so each statement sees the latest committed data, which is exactly why reads are not repeatable
- **Repeatable read / snapshot isolation**: One snapshot for the whole transaction, so every read sees the same consistent state, but two transactions reading two snapshots can still write different rows and produce write skew

What MVCC costs is **version cleanup**. Old versions have to be kept as long as any open snapshot might need them, so a single long-running or idle-in-transaction session holds back cleanup for the whole database: table bloat and vacuum pressure in PostgreSQL, undo log growth in InnoDB. "Keep transactions short" is a storage argument as much as a locking one. See [PostgreSQL internals](../08-deep-dives/02-postgres.md).

#### Deadlocks in the database

The [general deadlock conditions](#deadlock) apply unchanged: two transactions take the same rows in opposite order and wait on each other. The engine detects the cycle and aborts one as the victim, so application code must treat it as a retryable error. Prevent it with:

- A consistent lock ordering (always lock accounts by ascending ID)
- Short transactions
- Bounded retries with jitter

### Pessimistic vs optimistic control

The isolation level is what you ask the database for. This is what you write in application code.

#### Pessimistic locking

Assume conflicts are likely and take the lock before doing the work.

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 42 FOR UPDATE;  -- other writers wait here
UPDATE accounts SET balance = balance - 100 WHERE id = 42;
COMMIT;
```

Pros:

- Correct under high contention: the winner does the work once, with no wasted retries
- Locking the rows you *read* is the direct defense against write skew

Cons:

- Wait time grows with contention, and the lock is held for the whole transaction
- Deadlock risk, so lock ordering becomes a rule the whole codebase must follow
- A lock held across a network call (payment gateway, another service) is an outage waiting to happen

#### Optimistic concurrency control

Assume conflicts are rare, do the work unlocked, and detect the conflict at write time. Read the row with its version (or `updated_at` / `ETag`), then make that version part of the update predicate, the same compare-and-swap idea as [CAS](#atomic-operations-and-compare-and-swap):

```sql
UPDATE accounts
SET balance = balance - 100, version = version + 1
WHERE id = 42 AND version = 7;
```

If the affected row count is 0, another writer won the race: re-read, recompute, retry.

Pros:

- No lock is held while a user thinks, or while you wait on another service
- Works across request boundaries: `ETag` plus `If-Match` is this pattern over HTTP

Cons:

- Every conflict is wasted work, so the cost scales with the conflict rate
- Needs a bounded, jittered retry loop, or a contention spike becomes a retry storm

Rule of thumb: optimistic for low-conflict traffic and anything spanning user think time; pessimistic for genuinely hot rows and strict invariants.

### Hotspots and contention

Concurrency control only bites where two transactions want the same row. The usual suspects:

- A single inventory or "seats remaining" counter
- A popular account, wallet, or celebrity user row
- A global sequence or config row that every write touches

Mitigations:

- **Split the row**: Shard a counter into `N` sub-counters and sum them on read
- **Serialize deliberately**: Route writes for a hot key through a queue with one consumer per key, so contention becomes a queue depth you can measure
- **Shrink the critical section**: Short transactions, narrow lock scope, no external calls inside the transaction
- **Move work out**: Emails, webhooks, and analytics do not belong inside the transaction boundary

## Across replicas and shards

Everything above assumes one node ordering its own work. Replication and partitioning break that assumption in different ways.

**Replica reads.** An isolation level is a promise made by the node that serves the read.
A replica seconds behind the primary ([replication](./02-database-replication.md)) serves a perfectly consistent snapshot that is simply **old**, so raising the isolation level on the replica fixes nothing.
The resulting problems are session-scoped rather than transaction-scoped: read-your-writes (a user does not see their own commit) and monotonic reads (successive reads land on different replicas and time appears to run backwards).
The fixes are routing decisions:

- Read from the primary after a write
- Pin the session
- Wait for the replica's apply position

**Cross-shard transactions.** Within one shard the primary can order everything it is asked to serialize.
Across shards ([partitioning](./03-database-partitioning.md)) no single node sees the whole transaction, so atomicity needs [2PC](../06-architecture-patterns/08-two-phase-commit.md) and isolation needs a shared notion of time (Spanner's TrueTime).
Write skew is worse here: the two conflicting reads can land on different shards, so no node ever observes the conflict even when every shard is serializable on its own.
That is the real argument for colocating whatever must commit together under one partition key.

**Distributed locks.** A mutex across machines needs an owner that survives crashes, so it becomes a lease with an expiry. A lease can expire while its holder is paused (GC, network stall) and still believes it owns the lock, which is why distributed locks need **fencing tokens**. See [leader election](./07-leader-election.md) for leases and fencing.

## Design guidelines

- **Start from the invariant**, then choose the mechanism, not the other way round. Name the specific anomaly or race you are defending against; "we will use transactions" or "we will add a lock" is not an answer
- **Avoid sharing in the first place**: Prefer immutable data, thread-local state, message passing, or a single owner per key. State that is not shared cannot race
- **Keep critical sections and transactions short**: It cuts lock wait, deadlock risk, and MVCC version bloat at the same time. Never perform I/O or a remote call while holding a lock or an open transaction
- **Use a single global lock order** everywhere: For mutexes in code and for rows in transactions
- **Bound every wait and every retry**: Try-lock with a timeout, bounded jittered retries on conflicts and deadlock aborts
- **Bound every queue**: An unbounded work queue turns overload into memory exhaustion; a bounded one applies backpressure, as described in [Resilience](../02-scalability-and-reliability/10-resilience.md)
- **Cap concurrency per dependency**: A semaphore per downstream service isolates a slow dependency from the rest of the process

## Observability for concurrency issues

Concurrency bugs are timing-dependent and rarely reproduce on demand, so the instrumentation has to be in place before the incident. See [Observability](../02-scalability-and-reliability/12-observability.md) for the general approach.

- Track lock wait time and contention hot spots, not just lock hold time
- Track database conflict rate, deadlock count, serialization failures, and retry success
- Measure queue depth and processing lag, which are the earliest signs of saturation
- Track thread pool utilization and rejected-task counts per pool
- Capture thread dumps during stalls, since a stack snapshot usually identifies a deadlock immediately
- Alert on stuck-worker symptoms: no progress on a queue that still has items

## Interview talking points

- Start from the shared state and the invariant it must preserve, then choose the primitive or isolation level
- Name the scope: threads in a process, transactions in a database, or nodes across a network. The failure modes rhyme; the tools do not
- In a process, match the primitive to the access pattern: read-heavy (read-write lock), bounded resource (semaphore), single word (atomic)
- State your deadlock-prevention plan explicitly: consistent lock ordering plus bounded waits
- Read committed is the common default and still allows lost updates and write skew; say so before claiming the database handles it
- MVCC means readers do not block writers; the price is version cleanup, so long transactions are expensive
- Write skew is the anomaly snapshot isolation misses: lock what you read, or go serializable
- A stale replica read is a routing problem, not an isolation problem
- Serializable across shards needs 2PC and synchronized clocks, so colocate instead
- Mention bounded queues and concurrency limits as the link between local correctness and system-level backpressure

## Reference materials

- [The Little Book of Semaphores](https://greenteapress.com/wp/semaphores/)
- [The Go Memory Model](https://go.dev/ref/mem)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL concurrency control and MVCC](https://www.postgresql.org/docs/current/mvcc.html)
