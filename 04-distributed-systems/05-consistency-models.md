---
title: "Consistency models"
concepts:
  - linearizability
  - sequential-consistency
  - causal-consistency
  - eventual-consistency
  - session-guarantees
  - read-your-writes
related:
  - 04-distributed-systems/02-database-replication.md
  - 04-distributed-systems/06-cap-and-pacelc.md
  - 04-distributed-systems/07-clocks-and-ordering.md
  - 04-distributed-systems/11-consensus.md
---

# Consistency models

As soon as data has more than one copy, two readers can see different things at the same moment. A consistency model is the contract that says which of those differences are allowed. It answers one question: **what can a reader observe, given the writes that have happened?**

The models form a ladder. The top behaves exactly like a single copy and costs coordination on every operation. The bottom promises only that copies agree eventually and costs almost nothing. Most real applications need something in the middle, and the skill in a design discussion is naming the anomaly you cannot tolerate and picking the cheapest model that rules it out.

## One word, three meanings

"Consistency" is the most overloaded word in data systems. Three different ideas share it:

- **ACID consistency**: A transaction moves the database from one valid state to another, respecting constraints such as foreign keys and "balance never negative". It is about **invariants**, and it is mostly the application's job. See [relational databases](../03-data-storage/01-relational-databases.md)
- **CAP consistency**: The C in [CAP](./06-cap-and-pacelc.md) means linearizability, one specific model from this note
- **Replica consistency**: What readers can observe when the same data lives on several nodes. This is what consistency models describe, and it is the subject of this note

When someone says "we need strong consistency", ask which of the three they mean. They usually mean "a user must see their own write", which is one of the weakest guarantees in this note, not the strongest.

## The ladder

```plaintext
strongest   linearizability        behaves like one copy, in real-time order
    |       sequential             one total order for everyone, not tied to real time
    |       causal                 cause is always seen before effect
    |       session guarantees     each client sees a sensible view of its own activity
weakest     eventual               copies converge if writes stop, nothing more

more coordination, more latency     <-->     less coordination, more availability
```

Each step down removes a guarantee and, with it, some coordination between nodes. The examples below use the same shape: clients issue reads and writes against replicas, and time flows left to right.

## Linearizability

Linearizability (also called strong consistency or atomic consistency) makes a replicated system **behave as if there were a single copy of the data**, and every operation takes effect at one instant between its start and its end. The key word is **real time**: once a write completes, every read that starts afterwards must see it, on any replica.

```plaintext
time ----------------------------------------------------------------->

client A   write x = 1  [=====]
client B                         read x  [===]  -> must return 1
client C                                          read x  [===]  -> must return 1

once A's write finished, no later read anywhere may return the old value
```

The classic violation is a read that goes backwards in time:

```plaintext
client A   write x = 1  [==========================]
client B                 read x [===] -> 1
client C                                 read x [===] -> 0     <-- not linearizable
```

B has already seen the new value, so C, whose read started after B's read finished, must see it too. A system where C can still get 0 (for example because C hit a lagging replica) is not linearizable, even though the write eventually reaches every copy.

When it is needed:

- **Locks and leader election**: Two nodes must not both believe they hold the lock. See [leader election](./10-leader-election.md)
- **Uniqueness constraints**: "This username is taken" must be true for everyone at once
- **Cross-channel timing**: One system writes a file and sends a message pointing at it. The reader of the message must find the file

### Linearizability is not serializability

The two words sound alike and are often confused, but they describe different things.

- **Serializability** is about **transactions** over many objects. Concurrent transactions must produce the same result as some serial order of them. That order does not have to match real time. It is the strongest isolation level in [concurrency control](./09-concurrency-control.md#isolation-levels)
- **Linearizability** is about **single objects** (one key, one register). Each read and write takes effect at one instant, in real-time order. It says nothing about transactions spanning several keys

A database can offer one without the other. A serializable database that serves reads from a stale snapshot is not linearizable, and a linearizable key-value store has no multi-key transactions at all. The combination of both is called **strict serializability**, and it is what Spanner provides under the name external consistency.

## Sequential consistency

Sequential consistency requires that all clients see **the same single order** of operations, and that each client's own operations appear in the order it issued them. Unlike linearizability, that order does not have to match real time.

```plaintext
client A   write x = 1
client B   write x = 2

allowed:  every replica applies (x = 1, then x = 2), and every reader sees 1 before 2
allowed:  every replica applies (x = 2, then x = 1), and every reader sees 2 before 1
forbidden: one reader sees 1 then 2 while another sees 2 then 1
```

A sequentially consistent system may serve a read slightly in the past, as long as no reader ever sees a contradiction in the order. It is weaker than linearizability because a client can complete a write and still read the old value from a replica that has not caught up, provided the overall order stays the same for everyone.

ZooKeeper is the common example. Its writes are linearizable, but its reads come from whichever server the client is connected to and may be stale. A client that needs the latest value calls `sync` before reading, which makes that server catch up with the leader first.

## Causal consistency

Causal consistency only constrains operations that are **related**. If one operation could have influenced another (the second was issued after its client saw the first), every reader must see them in that order. Operations with no such relationship are **concurrent**, and different readers may see them in different orders.

```plaintext
alice   posts "Is anyone free for lunch?"          (write P)
bob     reads P, replies "Yes, 12:30?"             (write R, caused by P)
carol   posts "New office hours are up"            (write O, unrelated)

every reader must see P before R      (R would make no sense without P)
readers may see O before P, between them, or after R   (O is concurrent with both)
```

The anomaly it prevents is seeing an answer before its question, or a "permission granted" notice before the permission exists. It is the strongest model that can stay available during a network partition, which makes it attractive for geo-replicated systems.

Implementing it means tracking which writes a client has seen and making sure a replica applies dependencies first. That bookkeeping is usually done with logical clocks or version vectors, covered in [clocks and ordering](./07-clocks-and-ordering.md).

## Eventual consistency

Eventual consistency promises only this: **if writes stop, all replicas eventually return the same value**. It says nothing about what a reader sees in the meantime, how long "eventually" is, or which of two conflicting writes wins.

```plaintext
client A   write x = 1 to replica 1
replica 1  x = 1 ........ replicates ........ x = 1
replica 2  x = 0  x = 0  x = 0  ............  x = 1
client B   read from replica 2 -> 0, 0, 0, then finally 1
```

It is what asynchronous replication gives you by default, and it is enough for data where a short-lived stale read is harmless: like counts, view counters, recommendation lists, product catalogs. Two things are still the designer's problem:

- **Conflict resolution**: If two replicas accept different writes to the same key, something must decide the result. Last-writer-wins by timestamp is common and silently discards one write (see [clocks and ordering](./07-clocks-and-ordering.md)). CRDTs avoid the loss for data types that can merge, such as counters and sets
- **The user experience of staleness**: Most visible bugs under eventual consistency are really missing session guarantees, covered next

## Session guarantees

Most applications do not need a global order. They need each **user** to see a coherent view of their own activity. Session guarantees provide that on top of an eventually consistent store, and they are far cheaper than linearizability because they only constrain one client's requests.

- **Read-your-writes**: After a client writes, its own later reads reflect that write. Prevents the classic bug where a user posts a comment, the page reloads from a lagging replica, and the comment is missing. Get it by reading from the leader for a short time after a write, or by remembering the write's log position and reading only from a replica that has applied it
- **Monotonic reads**: A client never sees time go backwards. Prevents a user refreshing a page and seeing a newer comment disappear because the second request hit a more stale replica. Get it by pinning the session to one replica, or by sending the last-seen version with every read
- **Monotonic writes**: A client's writes are applied in the order it issued them. Prevents "set password, then change password" being applied in reverse so the old password wins
- **Writes-follow-reads**: A write that was made after reading a value is ordered after the write that produced that value. Prevents a reply being stored before the post it replies to
- **Consistent prefix**: Readers see writes in an order that makes sense, never an effect without its cause. Prevents seeing an answer before the question, especially across partitions with independent replication

```mermaid
sequenceDiagram
    participant U as User
    participant P as Primary
    participant R as Lagging replica

    U->>P: POST comment (write, log position 1042)
    P-->>U: 201 Created, token lsn=1042
    U->>R: GET comments, token lsn=1042
    Note over R: applied only up to 1038
    R-->>U: wait until 1042 is applied, or redirect to primary
```

The token in that diagram is the general technique. The client carries proof of what it has seen (a log sequence number, a version, a timestamp), and any replica serving it must be at least that fresh.

## How systems implement each level

- **Single leader, read from the leader**: Every read and write goes through one node, so reads are linearizable for that data as long as the leader really is the leader (a deposed leader serving reads is the classic way to break this). Simple, and limited by one node's capacity
- **Leader plus asynchronous replicas**: Writes are ordered by the leader, and replica reads are eventually consistent. Session guarantees are added with routing rules and log-position tokens. See [replication](./02-database-replication.md)
- **Quorums with R + W > N**: Every read overlaps at least one replica that has the latest write, which gives strong-looking reads. **That overlap alone is not linearizable.** A read can see an in-progress write, and a later read can miss it on replicas the write has not reached. Concurrent writes and sloppy quorums break it further, so linearizable quorum reads need extras such as synchronous read repair. See [consensus](./11-consensus.md)
- **Consensus (Raft, Paxos)**: Every write is agreed by a majority and applied in one log order, which gives linearizable writes. Reads are linearizable only if they also go through the log or confirm leadership first
- **Causal metadata**: Version vectors or dependency lists travel with writes so replicas can delay applying a write until its causes are present. See [clocks and ordering](./07-clocks-and-ordering.md)

## What each level costs

Stronger models need nodes to coordinate before answering, and coordination costs round trips.

- **Latency**: A linearizable write must reach a majority (or a leader that must confirm it is still leader), so its latency includes the slowest node in that set. Across regions, that is tens to hundreds of milliseconds per operation
- **Availability**: During a network partition, a node that cannot reach the others must refuse linearizable operations, or it risks contradicting the other side. Weaker models can keep serving on both sides and reconcile later

This is exactly the trade-off [CAP and PACELC](./06-cap-and-pacelc.md) formalizes: under a partition you choose between consistency and availability, and without one you still choose between consistency and latency. Causal consistency is notable because it is the strongest model that does not force that choice during a partition.

## What real systems offer

| System                      | Default behavior                                     | Stronger option                                                  |
| --------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------- |
| Postgres with read replicas | Primary reads see all committed writes. Replicas lag | Read from the primary, or wait for a replica's replay position   |
| DynamoDB                    | Eventually consistent reads                          | Strongly consistent reads per request (not on global indexes)    |
| Cassandra                   | Tunable per request (`ONE`, `QUORUM`, `ALL`)         | `QUORUM` for both reads and writes gives `R + W > N` overlap     |
| ZooKeeper                   | Linearizable writes, reads may be stale              | Call `sync` before a read to catch the server up with the leader |
| Spanner                     | External consistency (strict serializability)        | It is already the default, using TrueTime for commit timestamps  |

The pattern is the same everywhere: a cheap default and a per-request way to pay for more. A design should say which operations pay.

## How to pick

Start from the anomaly, not the model:

1. List what the user or downstream system must never see. "My comment disappeared", "two people booked the last seat", "the reply showed up before the question"
2. Map each to the weakest model that rules it out. Disappearing writes need read-your-writes. Double booking needs linearizability on that one key (or a transaction). Out-of-order replies need causal consistency or consistent prefix
3. Pay for the strong model only on the operations that need it. A seat reservation can be linearizable while the event listing next to it is eventually consistent

```plaintext
anomaly you must prevent                   weakest model that prevents it
---------------------------------------    ------------------------------
user does not see their own write          read-your-writes
refresh shows older data than before       monotonic reads
reply visible before the original post     causal or consistent prefix
two clients both acquire the same lock     linearizable
counter briefly differs between readers    eventual is fine
```

## Common pitfalls

- **Saying "strong consistency" without saying for what**: Usually only a few operations need it. Applying it everywhere pays its latency and availability cost everywhere
- **Assuming quorums are linearizable**: `R + W > N` makes stale reads unlikely, not impossible
- **Reading from replicas right after a write**: The most common real-world consistency bug. Add read-your-writes routing before it ships
- **Last-writer-wins on data that matters**: It silently drops concurrent writes, and with skewed clocks it can drop the newer one
- **Forgetting caches**: A cache in front of a linearizable database is an eventually consistent system. The model the user sees is the weakest layer on the path

## Interview talking points

- Disambiguate first: ACID consistency is about invariants, CAP's C is linearizability, and replica consistency is a ladder of models
- Walk the ladder briefly: linearizable, sequential, causal, eventual, and point out that session guarantees are what most user-facing features need
- Use the comment example for read-your-writes, and fix it with leader reads after a write or a log-position token
- Name the cost: stronger models need coordination, which costs latency always and availability during partitions
- Say that `R + W > N` is not linearizability on its own
- Choose per operation: linearizable for locks, uniqueness, and money, eventual or session-level for feeds and counters

## Reference materials

- *Linearizability: A Correctness Condition for Concurrent Objects* by Maurice Herlihy and Jeannette Wing, 1990
- *Session Guarantees for Weakly Consistent Replicated Data* by Douglas Terry and others, 1994
- *Designing Data-Intensive Applications* by Martin Kleppmann, chapters 5 and 9
- [Jepsen - Consistency Models](https://jepsen.io/consistency)
