---
title: "Stream processing"
concepts:
  - event-time-vs-processing-time
  - windowing
  - watermarks-and-late-data
  - stateful-stream-processing
  - checkpoints-and-exactly-once
  - stream-joins
  - lambda-vs-kappa
related:
  - 05-messaging-and-processing/01-messaging-patterns.md
  - 05-messaging-and-processing/04-batch-processing.md
  - 05-messaging-and-processing/03-change-data-capture.md
  - 08-deep-dives/05-kafka.md
---

# Stream processing

Stream processing computes results over data that never stops arriving. Instead of running a job over yesterday's files and producing a report, a stream processor reads events as they happen and keeps its results continuously up to date.

It is the answer whenever a design asks for something "in real time": trending topics, fraud scores, live dashboards, per-minute metrics, alerting on anomalies, or keeping a search index or cache in sync with a database.

The hard part is not reading events quickly. It is answering questions that involve time ("page views per minute") when events arrive late and out of order, keeping per-key state that survives crashes, and producing each result exactly once.

## Batch vs stream

[Batch processing](./04-batch-processing.md) works on **bounded** input. The job knows its whole dataset up front, reads it, and finishes. Correctness is simple, because the job can wait until every record is in.

Stream processing works on **unbounded** input. There is no "end", so the job never finishes. Results are a continuously updated view, and every result has to be emitted without knowing whether more relevant data is still on its way.

```plaintext
batch:   [ all of yesterday's events ] --> job runs --> one final answer
stream:  e1 e2 e3 e4 e5 e6 ...  -->  job runs forever  -->  answer, updated answer, updated answer ...
```

The two converge more than they differ. A batch job is a stream job over a stream that happens to end, and modern engines (Flink, Spark) run both with one API.

## Event time vs processing time

Every event has two timestamps that matter:

- **Event time**: When the thing actually happened, stamped by the producer (the phone, the server, the sensor)
- **Processing time**: When the stream processor happens to see it

They differ, sometimes by milliseconds and sometimes by hours. A phone in airplane mode buffers events and uploads them when it lands. A partition of the broker falls behind. A producer retries after a timeout.

```plaintext
event time (when it happened)     10:00   10:01   10:02   10:03   10:04
                                    a       b       c       d       e

processing time (when it arrived)
  10:00.5  a
  10:02.1        c            <- c arrives before b
  10:02.4     b               <- b is out of order
  10:04.2                 e
  10:09.0              d      <- d is 6 minutes late (a phone that was offline)
```

If the question is "how many events happened in the 10:03 minute", only event time gives the right answer. Bucketing by processing time is easy but wrong whenever arrival is delayed, and it makes results non-repeatable: replaying the same events tomorrow would produce different counts.

**Use event time for anything that is a fact about the world**, and processing time only for operational measures such as "how far behind is this consumer".

## Windows

An aggregation over an unbounded stream needs a boundary, otherwise "count the events" never produces an answer. Windows split the stream into finite chunks by time.

**Tumbling windows** are fixed size and do not overlap. Every event belongs to exactly one window. Use them for per-minute or per-hour metrics.

```plaintext
time   0     1     2     3     4     5     6
       |-----w1----|-----w2----|-----w3----|        size 2, no overlap
```

**Sliding (hopping) windows** are fixed size but start every `slide` interval, so they overlap and an event belongs to several windows. Use them for "the last 5 minutes, updated every minute".

```plaintext
time   0     1     2     3     4     5     6
       |-----w1----|
             |-----w2----|
                   |-----w3----|                    size 2, slide 1
```

**Session windows** have no fixed size. A window stays open while events keep arriving and closes after a gap of inactivity. They are per key, so each user gets their own sessions. Use them for user sessions and bursts of activity.

```plaintext
user A events:  x x  x           x x               x
                |--session 1--|  |-s2-|            |s3|     gap timeout closes each session
```

## Watermarks and late data

Event-time windows raise an awkward question: when is the 10:03 window **complete**? Events for it can arrive at any time. Waiting forever means never emitting a result.

A **watermark** is the engine's answer. It is a moving timestamp that asserts "I do not expect any more events with event time earlier than T". When the watermark passes the end of a window, the engine closes the window and emits its result.

```plaintext
events arriving (event times):  10:01  10:03  10:02  10:04  10:06  10:03  10:07
watermark (max seen - 2 min):   9:59   10:01  10:01  10:02  10:04  10:04  10:05
                                                            ^
                                      watermark passes 10:04: window [10:03, 10:04) closes and emits
                                      the 10:03 event that arrives after this is LATE
```

Watermarks are usually generated heuristically, for example "the largest event time seen, minus a bound on expected disorder". That bound is the core trade-off:

- **A tight bound** (small delay) emits results quickly but declares more events late
- **A loose bound** (large delay) catches nearly every event but delays every result by that much

Late events still need a policy:

- **Drop them**, and accept slightly low counts
- **Allowed lateness**: Keep the window's state for an extra period, and emit an updated result when a late event arrives. Downstream must handle updates, not just inserts
- **Side output**: Route late events to a separate stream for a batch correction job or an audit

The honest framing in an interview: streaming results are **as of the watermark**. If exact numbers matter (billing), either wait long enough or reconcile with a batch job later.

## State

Most useful stream jobs are **stateful**. A running count needs the count so far, a deduplicator needs the IDs it has seen, a join needs the events it is waiting to match.

State is **keyed**. The stream is partitioned by key (user ID, hashtag, account), and each parallel task owns the state for its keys, exactly as the input topic is partitioned. A task never needs another task's state, which is what lets the job scale out.

```mermaid
graph LR
    P0[Kafka partition 0] --> T0[Task 0<br/>state for keys in p0]
    P1[Kafka partition 1] --> T1[Task 1<br/>state for keys in p1]
    P2[Kafka partition 2] --> T2[Task 2<br/>state for keys in p2]
    T0 --> S[(Sink)]
    T1 --> S
    T2 --> S
```

Where the state lives matters for size and speed. Flink keeps it in memory or in a local embedded RocksDB instance on each worker, so state can be far larger than memory and is read with no network hop. Kafka Streams does the same, and backs each local store with a compacted Kafka topic called a changelog.

### Checkpoints and recovery

Local state dies with its worker, so the engine takes **periodic checkpoints**: a consistent snapshot of every task's state plus the input offsets that state corresponds to.

The trick is getting a consistent snapshot without stopping the job. Flink injects **barriers** into the stream at the sources. When a task has received the barrier on all its inputs, it snapshots its state and forwards the barrier. Everything before the barrier is in the snapshot, and everything after is not.

```plaintext
source  e1 e2 e3 |B5| e4 e5 e6 |B6| e7 ...
                  ^
          checkpoint 5 = state after e1..e3 on every task + source offset after e3
```

On failure, the job restarts every task from the last completed checkpoint and rewinds the sources to the saved offsets. Events after the checkpoint are processed again, and because the state was rewound too, they are counted once in the restored state.

## Exactly-once

"Exactly-once" in stream processing means **every event affects the results exactly once**, even though some events are physically processed more than once after a failure. It is an effect guarantee, not a delivery guarantee. The delivery semantics underneath are still at-least-once, as described in [messaging patterns](./01-messaging-patterns.md#delivery-semantics).

It needs three parts working together:

- **A replayable source**: A log like Kafka, where the job can rewind to a saved offset
- **Checkpointed state**: State and offsets saved atomically, so a restore puts them back in agreement
- **An exactly-once sink**: Either a **transactional** sink that commits output only when the checkpoint completes (Kafka transactions, a two-phase commit with the checkpoint), or an **idempotent** sink where rewriting the same result is harmless (an upsert keyed by window and key)

The weak link is almost always the sink. A job with perfect internal guarantees that sends an email or calls a payment API is back to at-least-once for that side effect, so those effects need idempotency keys of their own.

## Joins

**Stream-stream joins** match events from two streams, and must be bounded by a window, because otherwise the job would have to keep every event forever in case a match arrives. Example: join ad impressions with ad clicks that arrive within 30 minutes, keyed by impression ID. Unmatched impressions expire from state when the window passes.

**Stream-table joins** enrich each event with the current value from a table: attach the user's country and tier to every click. The table is not queried remotely per event (too slow, and it overloads the database). Instead the job consumes the table's changes as a stream, usually through [change data capture](./03-change-data-capture.md) or a compacted topic, and keeps a local copy in state.

```plaintext
users table (Postgres) --CDC--> users changelog topic --> local state: user_id -> {country, tier}
clicks topic -----------------------------------------------> join on user_id --> enriched clicks
```

The subtlety is time. An event joined against the table "as of now" may see a newer profile than the one that existed when the event happened. For most enrichment this is fine. For things like pricing or tax, join against the version valid at the event time.

## Backpressure and scaling

- **Parallelism follows key partitions.** A job's parallelism is capped by the number of input partitions, as with any consumer group, so size partitions for the peak
- **Backpressure** propagates naturally: a slow operator stops pulling from its input buffers, which slows the operators upstream, which slows reads from the broker. Lag grows in the broker, which is the right place for it to accumulate. Monitor consumer lag as the primary health signal
- **Hot keys** are the usual bottleneck. One celebrity hashtag sends all its events to one task. Pre-aggregate with a salted key (split the key into N sub-keys, aggregate each, then combine) so the hot key is spread across tasks
- **Rescaling** a stateful job means redistributing state. Engines group keys into a fixed number of key groups (Flink calls them key groups, the maximum parallelism) so state can move in chunks when parallelism changes

## Lambda vs Kappa

Two architectures describe how stream processing fits next to batch.

**Lambda** runs two paths. A batch layer recomputes accurate results from all historical data on a schedule, and a speed layer computes approximate recent results from the stream. Queries merge both.

**Kappa** runs one path. Everything is a stream job, and reprocessing (after a bug fix or a logic change) means replaying the log from the start into a new version of the job, then switching readers over.

```mermaid
graph TD
    subgraph Lambda
        L1[Events] --> B[Batch layer<br/>accurate, hours late]
        L1 --> SP[Speed layer<br/>approximate, seconds late]
        B --> Q1[Serving: merge both]
        SP --> Q1
    end
    subgraph Kappa
        K1[Event log] --> J[Stream job v1]
        K1 -.replay.-> J2[Stream job v2]
        J --> Q2[Serving]
        J2 --> Q2
    end
```

- **Lambda's cost** is two code paths that must compute the same thing and always drift apart in subtle ways
- **Kappa's cost** is that the log must retain enough history to replay, and replaying months of data through a streaming engine takes time and capacity

Modern engines with event-time semantics and exactly-once state made Kappa practical, and it is the usual default today. Batch survives for heavy historical backfills and for workloads that live in a warehouse anyway.

## Engines

| Engine                     | Model                                        | State and exactly-once                                | Typical fit                                                   |
| -------------------------- | -------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------- |
| Apache Flink               | True streaming, event at a time              | Local RocksDB state, barrier checkpoints              | Large stateful jobs, complex event-time logic                 |
| Kafka Streams              | A library inside your service, not a cluster | Local stores backed by changelog topics               | Kafka-in, Kafka-out services, no separate cluster to run      |
| Spark Structured Streaming | Micro-batches (small batches every second)   | Checkpointed state, idempotent or transactional sinks | Teams already on Spark, unified batch and stream code         |
| Managed services           | Varies (Kinesis Data Analytics, Dataflow)    | Provided by the service                               | When operating the engine is not where you want to spend time |

Micro-batching adds a little latency (typically around a second) in exchange for batch-style throughput and simpler fault tolerance. For most dashboards and alerts that latency does not matter. For per-event decisions in the request path (fraud scoring at checkout), event-at-a-time engines fit better.

## Worked example: trending hashtags per minute

Requirement: show the top 10 hashtags over the last 5 minutes, refreshed every minute, for a service ingesting 50,000 posts per second.

```plaintext
posts topic (partitioned by post_id)
   |
   v
extract hashtags          one post -> zero or more (hashtag, event_time) records
   |
   v
key by hashtag            repartition so each task owns a set of hashtags
   |
   v
sliding window            size 5 min, slide 1 min, event time, watermark = max seen - 30 s
count per (hashtag, window)        state: counts per hashtag per open window
   |
   v
top 10 per window         second stage keyed by window: keep a size-10 heap per window
   |
   v
sink                      upsert into Redis sorted set "trending:{window_end}", TTL 10 min
```

Design points to say out loud:

- **Two-stage aggregation**: Counting per hashtag scales across tasks. The top-K selection is a second, much smaller stage over the counts, not over the raw posts
- **Hot keys**: A viral hashtag lands on one task. Salt it (`#worldcup#3`) for the counting stage and merge the partial counts in the top-K stage
- **Watermark choice**: 30 seconds of allowed disorder is a fine trade for a trending list. Late events are simply dropped, since the list is approximate by nature
- **Exactly-once**: Not needed here. An upsert of a whole top-10 list is idempotent, so replays after a failure are harmless
- **Approximation**: At very high cardinality, a Count-Min Sketch per window bounds memory at the cost of slight over-counting

## Where results go

A stream job's output is only useful if something can read it at the right speed.

- **A key-value store or cache** (Redis, DynamoDB): Low-latency lookups of current values, such as a user's fraud score or a trending list
- **Another topic**: When the result feeds further stream jobs or services. Kafka is the usual source and sink, see the [Kafka deep dive](../08-deep-dives/05-kafka.md)
- **A search index**: Keeping search results fresh from a change stream
- **An OLAP store** (ClickHouse, Druid, Pinot, a warehouse): When users slice the results by many dimensions. See [data warehouses and OLAP](./06-data-warehouses-and-olap.md)

## Common pitfalls

- Bucketing by processing time and calling the result "per minute"
- Unbounded state: a stream-stream join or dedup with no window or TTL grows until the job runs out of disk
- Calling a pipeline exactly-once while its sink is a non-idempotent external API
- Querying a database per event for enrichment instead of joining against a CDC-fed local table
- A single hot key pinning one task while the rest of the job sits idle
- Ignoring consumer lag, which is the only early warning that the job is falling behind

## Design guidelines

- Decide event time vs processing time explicitly, and use event time for business results
- Choose the watermark delay from how late real events arrive, measured, not guessed
- Give every piece of state a bound: a window, a TTL, or a key space you can size
- Make sinks idempotent by default (upsert by key and window), and add transactions only where they are needed
- Partition the input for the peak, since partitions cap parallelism
- Keep enough log retention to replay, so a logic fix can recompute history

## Interview talking points

- Stream processing is unbounded input and continuously updated results. Batch is the special case where the input ends
- Name event time vs processing time, and say which windows you use (tumbling, sliding, or session) and why
- Watermarks decide when a window is complete. Explain the latency vs completeness trade-off and the late-data policy
- State is keyed and partitioned like the input, kept locally, and protected by checkpoints that also save the source offsets
- Exactly-once means exactly-once effect: replayable source, checkpointed state, and a transactional or idempotent sink
- Enrich with a stream-table join against a CDC-fed local table, not a database call per event
- Prefer Kappa (one streaming path, replay to reprocess) unless a heavy batch backfill path already exists
- For top-K, aggregate per key first, then select the top K in a second, small stage, and salt hot keys

## Reference materials

- [Kafka Streams documentation](https://kafka.apache.org/documentation/streams/)
