---
title: "Clocks and ordering"
concepts:
  - clock-skew
  - monotonic-vs-time-of-day-clocks
  - last-writer-wins
  - happens-before
  - lamport-clocks
  - vector-clocks
  - hybrid-logical-clocks
  - truetime
related:
  - 04-distributed-systems/05-consistency-models.md
  - 04-distributed-systems/04-multi-region-replication.md
  - 04-distributed-systems/10-leader-election.md
  - 04-distributed-systems/08-unique-id-generation.md
---

# Clocks and ordering

On one machine, "which happened first" has an easy answer: compare timestamps from the same clock. Across machines it does not. Every server has its own clock, those clocks disagree, and messages take an unknown amount of time to arrive. So a distributed system cannot simply sort events by the time printed on them.

This matters far beyond trivia. Conflict resolution in replicated stores, the order of events in a log, lease expiry, and time-ordered IDs all depend on some notion of order. Getting it wrong does not crash anything. It silently keeps the wrong value.

This note covers why physical clocks cannot be trusted for ordering, the logical clocks that replace them (Lamport clocks, vector clocks, hybrid logical clocks), and how Spanner's TrueTime makes physical time usable again by bounding its error.

## There is no global "now"

Every machine keeps time with a quartz oscillator, and no two oscillators run at exactly the same rate.

- **Drift**: Quartz drifts with temperature and age. Google's planning assumption is up to 200 parts per million, about 17 seconds per day if the clock were never corrected
- **NTP correction is imperfect**: NTP pulls clocks toward a reference server, but the correction is only as good as the network round trip. Inside a data center skew is often around a millisecond. Over the public internet it can be tens of milliseconds, and a misconfigured or unreachable NTP server can leave a node off by much more
- **Clocks jump**: When NTP finds a clock far off, it may step it, so time can move **backwards**. Leap seconds have caused similar jumps in the past, which is why large providers now smear them over hours instead
- **Processes pause**: A garbage-collection pause, a VM being suspended or live-migrated, or a heavily loaded host can stop a process for seconds. When it resumes, it has no idea time passed

### Time-of-day vs monotonic clocks

Operating systems expose two kinds of clock, and they are for different jobs.

- **Time-of-day clock** (wall clock, `System.currentTimeMillis`, `CLOCK_REALTIME`): Returns the calendar date and time. Comparable across machines only as well as NTP keeps them in sync, and it can jump backwards
- **Monotonic clock** (`System.nanoTime`, `CLOCK_MONOTONIC`): Only ever moves forward. Its absolute value is meaningless and cannot be compared between machines, but the difference between two readings on the same machine is a reliable duration

The rule: use the **monotonic clock for durations** (timeouts, latency measurement, retry backoff, rate-limit windows on one node) and the **wall clock only for timestamps shown to humans or stored as approximate times**. Never use the wall clock to decide which of two events on different machines happened first.

## Why last-writer-wins loses data

Last-writer-wins (LWW) is the simplest conflict resolution rule in replicated stores: when two replicas hold different values for the same key, keep the one with the higher timestamp. Cassandra uses it per cell, and many multi-leader setups default to it.

The problem is that "higher timestamp" is not "later". Suppose node B's clock runs 80 ms behind node A's:

```plaintext
real time (ms)      100                 150
                     |                   |
client 1  --> node A: write x = 1        |
                     stamped 100         |
                                         |
client 2  -------------------------> node B: write x = 2
                                         stamped 70   (B's clock is 80 ms slow)

replicas exchange the two versions and keep the higher timestamp:

  x = 1  @100   kept
  x = 2  @70    discarded

result: x = 1, although x = 2 was written 50 ms later in real time
```

Nobody gets an error. Client 2 was told its write succeeded, and the value is simply gone. Clock skew turns into silent data loss, and the size of the window equals the size of the skew.

LWW is acceptable when losing a concurrent update is genuinely fine (caches, last-seen timestamps, idempotent overwrites). For anything that must not lose writes, use one of the mechanisms below, avoid concurrent writers to the same key (see [home regions](./04-multi-region-replication.md#avoid-them-first-home-regions)), or merge values instead of choosing one.

## Happens-before and concurrency

Leslie Lamport's 1978 paper replaced "earlier in time" with a relation that can actually be observed. Event `a` **happens before** event `b` (written `a -> b`) if any of these holds:

- `a` and `b` happen in the same process, and `a` comes first
- `a` is the sending of a message and `b` is the receipt of that message
- There is some `c` with `a -> c` and `c -> b` (the relation is transitive)

If neither `a -> b` nor `b -> a`, the two events are **concurrent**. Concurrent does not mean "at the same instant". It means neither could have known about the other, so neither could have caused the other.

This is the right notion of order for a distributed system. A reply should be ordered after the question it answers. Two writes by people who never saw each other's data are concurrent, and the system should treat them as a conflict rather than pretend one came first.

## Lamport clocks

A Lamport clock is a single counter per process that respects happens-before.

- Before each local event (including sending a message), increment the counter
- Attach the counter to every message sent
- On receiving a message, set the counter to `max(local, received) + 1`

Worked example with three processes:

```plaintext
P1:  a(1) ---- send m1 (2) ----------------------------- d(3)
                    \
                     \ m1 carries 2
                      v
P2:  b(1) --------- recv m1: max(1, 2) + 1 = (3) --- send m2 (4)
                                                         \
                                                          \ m2 carries 4
                                                           v
P3:  c(1) ------------------------------------------- recv m2: max(1, 4) + 1 = (5)
```

What this gives you:

- **If `a -> b`, then `L(a) < L(b)`.** Causality is never inverted. The send of `m1` (2) is less than its receipt (3), and the chain from P1 to P3 ends at 5
- **A total order.** Break ties by process ID, and every event in the system gets a unique position in one order consistent with causality. That is enough for things like a totally ordered log or a mutual-exclusion algorithm

What it does not give you:

- **The converse is false.** `L(b) = 1` and `L(d) = 3`, so `b` sorts before `d`, but `b` and `d` are concurrent. Nothing connects them
- **So it cannot detect concurrency.** Given two Lamport timestamps, you cannot tell whether one event caused the other or they merely got ordered by accident. For conflict detection you need more information

## Vector clocks

A vector clock keeps one counter **per process** (or per replica), so it records what each event knew about every participant.

- Each process increments its own entry before each event
- Messages carry the whole vector
- On receipt, take the element-wise maximum of the local and received vectors, then increment your own entry

Comparison is element-wise:

- `V1 <= V2` if every entry of `V1` is less than or equal to the matching entry of `V2`
- If `V1 <= V2` and they differ, the event with `V1` **happened before** the one with `V2`
- If neither `V1 <= V2` nor `V2 <= V1`, the events are **concurrent**

That last rule is exactly what Lamport clocks cannot provide.

### Version vectors in a replicated store

Dynamo-style stores (the original Dynamo, Riak) attach a version vector to each value of a key, with one entry per replica that coordinated a write.

```plaintext
1. write x = "A" via replica A                       v1 = [A:1, B:0, C:0]

2. replica B has v1, and a client updates it          v2 = [A:1, B:1, C:0]
   v1 <= v2, so v2 simply replaces v1

3. meanwhile replica C also has only v1,             v3 = [A:1, B:0, C:1]
   and another client updates it

4. compare v2 and v3:
     B entry: 1 > 0   (v2 is ahead)
     C entry: 0 < 1   (v3 is ahead)
   neither dominates, so the writes are CONCURRENT

5. the store keeps both as siblings and returns both on the next read.
   The client merges them and writes back with a vector that dominates both:
                                                      v4 = [A:2, B:1, C:1]
```

The store never throws away a concurrent write. It surfaces the conflict, and the application (or a merge function, or a CRDT) resolves it. This is the opposite trade-off from LWW: no silent loss, at the cost of pushing conflict handling to the reader.

The cost of vector clocks is size. A vector grows with the number of writers, so systems keep one entry per replica rather than per client, and prune old entries (which can occasionally turn a true ancestor into a false sibling). Systems that need causality across millions of clients usually reach for a different design.

## Hybrid logical clocks

Logical clocks capture causality but have no relation to real time, so you cannot ask "what was the state at 10:00?". Wall clocks have real time but break causality. A **hybrid logical clock (HLC)** combines the two.

An HLC timestamp is a pair: a physical part `l` and a logical counter `c`.

- On a local event or send: `l` becomes the maximum of the current physical clock and the old `l`. If `l` did not change, increment `c`. Otherwise reset `c` to 0
- On receive: `l` becomes the maximum of the physical clock, the old `l`, and the received `l`, and `c` is adjusted so the new timestamp is strictly greater than both the old one and the received one

The result:

- **Causality is respected**, like a Lamport clock. If `a -> b`, then `HLC(a) < HLC(b)`, even if the physical clocks disagree
- **Timestamps stay close to wall time.** `l` never drifts more than the clock skew away from real time, so it is useful for time-based queries, TTLs, and snapshots "as of" a time
- **It fits in 64 bits**, the same size as a normal timestamp, which makes it a drop-in replacement

CockroachDB uses HLCs to timestamp transactions, and MongoDB's cluster time, which provides causal consistency for client sessions, is a hybrid logical clock. Neither gives you strict real-time ordering across machines, because skew still exists. They give causality-safe timestamps that look like time.

## Spanner and TrueTime

Google's Spanner takes the opposite approach: instead of abandoning physical time, it measures its error.

Every data center runs time masters with **GPS receivers and atomic clocks**, which fail in different ways. The TrueTime API does not return a single time. It returns an **interval** `[earliest, latest]` that is guaranteed to contain the true current time. The uncertainty is typically a few milliseconds.

A transaction that commits uses **commit wait**:

```plaintext
1. choose commit timestamp  s = TT.now().latest
2. wait until               TT.now().earliest > s
   (now every clock in the system agrees that s is in the past)
3. make the commit visible and release locks

  |<------ uncertainty ------>|
  earliest        true time   latest = s
                              |<-- commit wait (about 2 x uncertainty) -->| visible
```

Because the commit only becomes visible after `s` is definitely in the past everywhere, any transaction that starts after this one commits gets a strictly larger timestamp. That property is **external consistency**: the timestamp order matches the real-time order in which transactions committed, across the whole planet. See [consistency models](./05-consistency-models.md) for where this sits on the ladder.

The price is twofold. Every write pays a few milliseconds of deliberate waiting, and the guarantee depends on specialized hardware that keeps the uncertainty small. Without GPS and atomic clocks, the interval would be tens of milliseconds wide and commit wait would be painful. That is why other systems settled for HLCs.

## Comparing the options

| Mechanism      | Respects causality | Detects concurrency | Close to real time | Size               | Used by                     |
| -------------- | ------------------ | ------------------- | ------------------ | ------------------ | --------------------------- |
| Wall clock     | No                 | No                  | Yes                | One timestamp      | LWW in Cassandra, most logs |
| Lamport clock  | Yes                | No                  | No                 | One counter        | Total-order protocols       |
| Vector clock   | Yes                | Yes                 | No                 | One entry per node | Dynamo, Riak                |
| Hybrid logical | Yes                | No                  | Yes, within skew   | One 64-bit value   | CockroachDB, MongoDB        |
| TrueTime       | Yes                | No                  | Yes, bounded error | Interval           | Spanner                     |

## Time assumptions in leases and locks

Leases are the other place where clocks quietly matter. A leader or lock holder is granted a lease "until time T", and it keeps acting while it believes the lease is valid.

That belief depends on two assumptions: the holder's clock agrees closely enough with the grantor's, and the holder does not pause. A 15-second garbage-collection pause breaks the second assumption completely. The process wakes up, checks its clock, and acts as leader after its lease has already expired and someone else holds it.

The fix is not a better clock. It is a **fencing token**: a number that increases with every lease grant, which the storage layer checks and uses to reject writes from an older holder. See [leader election](./10-leader-election.md) for leases and fencing in detail. Also measure lease durations with the monotonic clock, never with the wall clock.

## Where ordering shows up in designs

- **Multi-leader and multi-region replication**: Concurrent writes to the same key in different regions are a fact of life. Decide between LWW (accepting loss), version vectors with siblings, or CRDTs. See [multi-region replication](./04-multi-region-replication.md)
- **Event logs**: A log such as Kafka orders events by **offset within a partition**, assigned by the partition leader. That gives a total order without any clock, but only inside one partition. Events in different partitions have no defined order, which is why related events share a partition key. See [Kafka](../08-deep-dives/01-kafka.md)
- **Time-ordered IDs**: Snowflake-style IDs and UUIDv7 put a timestamp in the high bits, so IDs sort roughly by creation time. "Roughly" is the important word: across machines they are only as ordered as the clocks are, and a generator must handle its clock moving backwards. See [unique ID generation](./08-unique-id-generation.md)
- **Snapshots and "as of" reads**: Reading a consistent snapshot across shards needs timestamps that respect causality, which is what HLCs and TrueTime provide

## Common pitfalls

- Ordering writes from different machines by wall-clock timestamp and calling it "latest"
- Measuring timeouts or lease durations with the wall clock, so an NTP step fires them early or never
- Assuming clock skew is zero because NTP is configured, without monitoring the actual offset
- Using LWW for data where a lost concurrent update matters (counters, carts, balances)
- Expecting time-ordered IDs from different hosts to be strictly ordered
- Treating a lease as safe without fencing, forgetting that the holder can pause for longer than the lease

## Interview talking points

- There is no global clock. Physical clocks drift, NTP leaves milliseconds of skew, clocks can jump backwards, and processes can pause
- Use monotonic clocks for durations and timeouts, wall clocks only for human-facing timestamps
- LWW on wall-clock time silently discards writes whenever skew exceeds the gap between them. Say so before proposing it
- Happens-before is the order that matters. Lamport clocks respect it and give a total order, but cannot detect concurrency
- Vector clocks detect concurrent writes, which is how Dynamo-style stores keep siblings instead of losing data. The cost is size
- HLCs give causality-safe timestamps that stay close to real time. TrueTime bounds clock error with special hardware and buys external consistency through commit wait
- Leases depend on time assumptions, so pair them with fencing tokens

## Reference materials

- *Time, Clocks, and the Ordering of Events in a Distributed System* by Leslie Lamport, Communications of the ACM, 1978
- *Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases* by Sandeep Kulkarni et al., 2014
- *Spanner: Google's Globally-Distributed Database* by James Corbett et al., OSDI 2012
- *Dynamo: Amazon's Highly Available Key-value Store* by Giuseppe DeCandia et al., SOSP 2007
- *Designing Data-Intensive Applications* by Martin Kleppmann, chapter 8
