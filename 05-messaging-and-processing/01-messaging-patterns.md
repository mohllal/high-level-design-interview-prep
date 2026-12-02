---
title: "Messaging patterns"
concepts:
  - message-queues
  - publish-subscribe
  - topics-and-subscriptions
  - fan-out
  - request-reply-pattern
  - competing-consumers
  - push-vs-pull-delivery
  - delivery-semantics
  - dead-letter-queue
  - idempotent-consumers
  - transactional-outbox
  - retention-and-replay
  - event-schema-design
  - event-carried-state-transfer
  - event-streaming
related:
  - 01-communication/05-communication-patterns.md
  - 01-communication/06-realtime-communication-patterns.md
  - 02-scalability-and-reliability/03-reliability.md
  - 02-scalability-and-reliability/10-resilience.md
  - 02-scalability-and-reliability/12-observability.md
  - 06-architecture-patterns/10-transactional-outbox.md
  - 08-deep-dives/01-kafka.md
---

# Messaging patterns

Messaging lets services communicate asynchronously through a broker, so producers and consumers do not need to be online at the same time or know each other's location.

The goal of this document is not to pick a single broker, but to choose the right channel, routing, and delivery semantics for latency, scale, and failure handling. It covers both shapes of messaging, the **queue** (a unit of work for one consumer) and the **topic** (a fact that many consumers react to), along with delivery semantics and reliability patterns, which apply to both.

For the broader synchronous versus asynchronous choice, see [Communication Patterns](../01-communication/05-communication-patterns.md).

## Why use messaging?

- **Availability decoupling**: The producer keeps working while the consumer is down
- **Burst absorption**: The broker buffers, so a spike in traffic does not have to become a spike in consumer load
- **Independent scaling**: Producers and consumers scale on their own metrics
- **Loose coupling and fan-out**: With a topic, the publisher names an event, not a destination; a new consumer is a new subscription, not a producer deployment
- **Failure handling**: Retries, dead-lettering, and delayed processing come built in

The cost is that no single call stack spans the flow. Debugging, tracing, and reasoning about end-to-end completion all get harder, and the producer no longer learns whether anything downstream succeeded.

Messaging is a poor fit when the caller needs an immediate, strongly consistent answer and cannot tolerate eventual processing.

## Core building blocks

- **Producer / publisher**: Sends a message to a channel. Fire-and-forget beyond the broker's write acknowledgement
- **Consumer / subscriber**: Reads and processes messages
- **Broker**: Stores, routes, and delivers messages (RabbitMQ, SQS, Kafka, Google Pub/Sub, SNS, NATS)
- **Queue**: Point-to-point channel; each message is processed by one consumer
- **Topic**: Publish-subscribe channel; each message is delivered to every subscription. The unit of routing and, usually, of schema
- **Subscription**: A named consumer's view of a topic, with its own delivery position and acknowledgement state
- **Message**: Payload plus headers/metadata (id, type, timestamp, correlation id)

```mermaid
graph LR
    P[Producer] --> B[Broker]
    B --> Q[Queue or Topic]
    Q --> C1[Consumer A]
    Q --> C2[Consumer B]
```

## Channel patterns

### Point-to-point (work queue)

Producer sends work to a queue. Each message is delivered to **one** consumer.

```mermaid
graph LR
    P[Producer] --> Q[Orders Queue]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
```

**Pros:**

- Smooths bursts by buffering work
- Easy to scale by adding competing consumers
- Natural fit for retries and dead-letter queues

**Cons:**

- Processing is asynchronous, so the producer does not know when work finishes
- Ordering across multiple consumers is usually not guaranteed

**Best fit:** Background jobs, order processing, email/notification pipelines, image/video processing.

### Publish-subscribe

Producer publishes an event to a topic without knowing who reads it. Every interested subscriber receives its own copy. Adding a consumer requires no change to the publisher, which is the entire point of the pattern.

```mermaid
graph TD
    P1[Order Service] --> T[Topic: order.placed]
    P2[Admin Tool] --> T
    T --> S1[Inventory]
    T --> S2[Analytics]
    T --> S3[Notifications]
```

**Pros:**

- One event can drive many independent workflows without the publisher orchestrating them
- New subscribers can be added without changing the producer

**Cons:**

- Harder end-to-end tracing and debugging
- Requires idempotent consumers and schema discipline, since the topic's schema is a contract between teams

**Best fit:** Event-driven architectures, analytics fan-out, integrations.

#### Topics and subscriptions

The component people skip is the **subscription**, and it is the one that explains the model. Fan-out happens per subscription, not per connected process.

Each subscription gets every message published to the topic. Within a subscription, multiple consumer processes compete: each message goes to exactly one of them. So the same topic supports broadcast across teams and parallelism inside a team at the same time.

```mermaid
graph TD
    T[Topic: order.placed] --> SUB1[Subscription: inventory]
    T --> SUB2[Subscription: analytics]
    SUB1 --> W1[Inventory worker 1]
    SUB1 --> W2[Inventory worker 2]
    SUB2 --> A1[Analytics worker]
```

An `order.placed` event published once is delivered to the inventory subscription and the analytics subscription. Inventory runs two workers, so each event is handled by exactly one of them, not both.

Different brokers name this differently, but the mechanism is the same:

| Broker         | Topic           | Subscription              | Competing consumers within it |
| -------------- | --------------- | ------------------------- | ----------------------------- |
| Kafka          | Topic           | Consumer group            | One member per partition      |
| Google Pub/Sub | Topic           | Subscription              | Any number of pullers         |
| AWS SNS + SQS  | SNS topic       | One SQS queue per fan-out | Any number of queue consumers |
| RabbitMQ       | Fanout exchange | Bound queue               | Competing consumers per queue |

Because each subscription tracks its own position and acknowledgements, subscriptions fail independently. A broken analytics consumer builds lag on its own subscription; it does not stall inventory, and it does not stop publishers.

### Request-reply

Producer sends a request and waits for a response on a reply channel, matching messages with a correlation id.

```mermaid
sequenceDiagram
    participant Client
    participant Broker
    participant Worker

    Client->>Broker: Request (correlationId=abc, replyTo=replies)
    Broker->>Worker: Deliver request
    Worker->>Broker: Reply (correlationId=abc)
    Broker->>Client: Deliver reply
```

**Pros:**

- Caller still gets a result, while workers scale independently
- Useful when the work is slow but the API contract is request-response

**Cons:**

- Timeouts, correlation, and abandoned replies add complexity
- The caller is blocked or polling, which reduces some of messaging's decoupling benefit

**Best fit:** RPC-style work that is too slow or bursty for a direct HTTP call (report generation, payments with an async provider).

### Fire-and-forget

Producer sends a message and does not wait for processing or a reply.

**Pros:**

- Lowest coupling and lowest producer latency
- Simple to operate when loss is acceptable or retries happen elsewhere

**Cons:**

- No confirmation that work completed
- Failures are visible only through consumer metrics, DLQs, or downstream effects

**Best fit:** Telemetry, audit logs, non-critical notifications.

## Competing consumers

Multiple workers consume from the same queue (or the same subscription) so work is processed in parallel.

This is the usual way to scale point-to-point processing: add workers, not partitions, unless you also need ordering.

Design implications:

- Assume any worker can get any message
- Do not rely on global order
- Limit prefetch so one slow worker does not grab too much work
- Make handlers idempotent; redelivery will happen

**Best fit:** CPU/IO-bound job processing with no strict per-entity order.

## Push versus pull delivery

Brokers deliver in one of two directions, and the choice determines who controls flow.

| Aspect         | Push (broker calls the consumer)           | Pull (consumer fetches from the broker)     |
| -------------- | ------------------------------------------ | ------------------------------------------- |
| Flow control   | Broker's problem; needs consumer feedback  | Consumer's problem; it fetches what it can  |
| Consumer setup | Must expose a reachable endpoint           | Only needs outbound connectivity            |
| Latency        | Lowest; delivered as produced              | Bounded by fetch interval or long poll      |
| Batching       | Harder; often one message per call         | Natural; fetch many messages per round trip |
| Examples       | SNS to HTTP, webhooks, Google Pub/Sub push | Kafka, SQS, Google Pub/Sub pull             |

Pull is the safer default for high-throughput internal consumers, because backpressure is automatic: a saturated consumer simply stops fetching and lag becomes visible. Push suits low-volume delivery to endpoints you do not control, which is what a webhook is.

## Delivery semantics

Delivery semantics describe what the system guarantees when something fails mid-flight. They apply the same way to queues and to topics.

The whole distinction comes down to **when the consumer acknowledges** relative to when it does the work. The network cannot tell a lost message from a lost acknowledgement, so you choose which error you prefer: losing messages, or seeing them twice.

```mermaid
sequenceDiagram
    participant B as Broker
    participant C as Consumer
    B->>C: deliver message
    Note over C: at-most-once: ack here, then work
    C->>C: do the work
    Note over C: at-least-once: work first, then ack
    C->>B: ack
    Note over B,C: crash before the ack means the message is redelivered
```

| Guarantee     | Ack timing        | Failure result   | Cost                                     |
| ------------- | ----------------- | ---------------- | ---------------------------------------- |
| At-most-once  | Before processing | Message lost     | Cheapest; no retry machinery             |
| At-least-once | After processing  | Message repeated | Retries, redelivery, idempotent handlers |
| Exactly-once  | Coordinated       | Neither          | Transactions or deduplication state      |

### At-most-once

The consumer acknowledges on receipt and then processes. A crash between the two loses the message permanently, and nothing retries it.

Use it when the data is cheap to drop and volume is high: metrics samples, non-critical telemetry, best-effort presence updates.

### At-least-once

The consumer acknowledges only after the work is done (or durably recorded). If it crashes first, the broker redelivers, so the same message can be processed more than once.

This is the default in essentially every production system, and the guarantee you should assume unless told otherwise. It shifts the correctness burden onto the consumer, which must be idempotent.

### Exactly-once

Each message appears to be processed exactly once: no loss, no duplicate effect. Genuine end-to-end exactly-once delivery is not achievable across an unreliable network, because the acknowledgement itself can be lost.

What systems actually provide is exactly-once *processing*, built from at-least-once delivery plus one of:

- **Idempotent writes**: The duplicate produces the same final state (an upsert keyed by event ID, a conditional update on a version)
- **Deduplication**: A store of processed message IDs consulted before the side effect
- **Transactional coupling**: The broker offset and the state change commit together, which is what Kafka's transactional producer and consumer offsets give you, and only within that system's boundary

The moment the side effect leaves that boundary (an email, a card charge, a third-party API call), you are back to at-least-once plus idempotency. Say that explicitly in an interview rather than claiming exactly-once.

### What changes with fan-out

Two things are specific to topics:

- **Guarantees are per subscription.** The same event can be acknowledged by analytics and redelivered to inventory. "Delivered" is never a property of the event, only of an event-subscription pair.
- **Fan-out multiplies duplicates.** With N subscriptions, one publish can produce N sets of retries. Every consumer needs its own deduplication, and side effects that must happen once globally (charging a card, sending an email) must live behind exactly one subscription.

## Reliability patterns

### Acknowledgments and retries

The consumer acks only after it has finished (or durably recorded) the work.

- Retry transient failures with backoff
- Cap retries so poison messages cannot block the queue forever
- Distinguish retryable errors (timeouts) from permanent ones (bad payload)

### Dead letter queue (DLQ)

Messages that fail repeatedly are moved to a DLQ instead of being retried forever.

Use a DLQ to:

- Unblock the main queue or subscription
- Inspect and replay poison messages
- Alert when failure rate spikes

### Idempotent consumer

Because at-least-once delivery creates duplicates, processing the same message twice must not create duplicate side effects.

Common techniques:

- Idempotency keys stored per business action
- Conditional writes (`WHERE version = ...`)
- Dedup table keyed by message id with a TTL

Example: a payment event `pay_123` processed twice should still result in a single charge.

### Poison messages

A message that can never succeed (invalid schema, missing required field, failed business invariant).

Handle by sending it to the DLQ quickly, not by retrying it on the same backoff path as timeouts.

### Transactional outbox

Everything above is consumer-side. The matching producer-side failure is the **dual write**: a service commits a row to its database and then publishes an event, and the two are not atomic. If the process dies between them, the database says the order exists and no consumer ever hears about it. Publishing first has the mirror problem: consumers react to an order that was never committed.

The outbox pattern removes the second write from the critical path:

1. In the same database transaction as the business change, insert the event into an `outbox` table
2. A separate relay (a poller, or change-data-capture on the outbox table) reads unpublished rows and publishes them
3. The relay marks rows as published after the broker acknowledges

```mermaid
graph LR
    S[Service] -->|one transaction| DB[(Orders + outbox)]
    DB --> R[Relay / CDC]
    R --> B[Broker]
    B --> C[Consumers]
```

The relay can crash after publishing but before marking a row, so it republishes: the outbox gives at-least-once publishing, not exactly-once. Consumers still need to be idempotent, which the event ID from the outbox row makes straightforward. See [Transactional Outbox](../06-architecture-patterns/10-transactional-outbox.md) for the full pattern.

## Routing patterns

### Direct routing

Send to a named queue. The producer chooses the destination.

Simple and explicit. Tightens coupling to queue names.

### Fan-out

Broker copies the message to every bound queue.

Same intent as pub/sub: one message published, many independent consumers.

### Topic routing

Route by a routing key or subject (`orders.created`, `orders.*`).

Useful when consumers want a subset of events without a separate topic per event type.

### Content-based routing

Inspect the payload (or headers) and send the message to different consumers.

Flexible, but the router becomes a coupling point and a failure domain. Prefer it when routing rules are a business concern, not when a topic key would suffice.

```mermaid
graph TD
    P[Producer] --> R[Router]
    R -->|type=email| Q1[Email Queue]
    R -->|type=sms| Q2[SMS Queue]
    R -->|type=push| Q3[Push Queue]
```

## Ordering, partitioning, and backpressure

### Ordering

- Global order across all messages requires a single writer and a single consumer, which throws away the parallelism you came for. It is expensive and rarely the actual requirement
- Per-key order (all events for `order_id=123` in sequence) is what requirements usually mean, and it is affordable
- Preserve per-key order with a partition or shard key, and exactly one active consumer per partition
- For a topic, order is a per-partition, per-subscription property
- Retries break order: a message sent to a DLQ or retried later arrives after messages that came behind it. If order must survive failures, pause the partition instead of skipping ahead

### Partitioning

- Spread load across partitions for throughput; total consumer parallelism is capped by partition count
- Choose a key with even distribution. A hot key (one large tenant, one popular product) creates a hot partition that no amount of scaling fixes
- Partition count is hard to change after the fact, because rehashing moves keys and breaks per-key ordering during the transition

### Backpressure

- Slow consumers create lag; unbounded queues hide the problem until memory or disk runs out
- Lag (messages behind, or age of the oldest unprocessed message) is the primary health metric; alert on its trend, not a single threshold, and see [Observability](../02-scalability-and-reliability/12-observability.md)
- Bound queue depth, and apply load shedding or scale-out before the broker saturates
- Prefetch or QoS limits how many unacked messages a consumer can hold, which stops one worker from claiming a batch it cannot finish

## Queues, topics, and streams

These are all called "messaging," but they solve different problems.

| Aspect              | Work queue (RabbitMQ, SQS)               | Pub/sub topic (SNS, Google Pub/Sub)  | Event stream (Kafka, Kinesis)             |
| ------------------- | ---------------------------------------- | ------------------------------------ | ----------------------------------------- |
| Semantics           | A unit of work to perform                | A fact that happened                 | A fact that happened, kept as history     |
| Delivery            | One consumer gets each message           | Every subscription gets a copy       | Every consumer group reads every record   |
| Producer intent     | Dispatch; knows work must be done        | Announce; does not know the audience | Announce; does not know the audience      |
| Adding a consumer   | Splits the existing work, not a copy     | New subscription, no producer change | New consumer group, no producer change    |
| Retention           | Until acked (plus a short retry window)  | Until each subscription acks         | Hours to days (or longer) by policy       |
| Replay              | Limited; usually needs a DLQ/replay tool | Limited; some brokers support seek   | First-class: rewind the offset            |
| Competing consumers | Native                                   | Within a subscription                | Consumer groups (one owner per partition) |

Use a **queue** when a unit of work should be processed once by one worker. Use a **topic** when several systems must react to the same fact. Use a **stream** when consumers also need retention and replay.

The shapes compose naturally: a topic fans out to per-consumer queues (SNS to SQS), each of which is then a normal work queue.

For why a stream looks like a partitioned commit log, and which of those decisions transfer to other systems, see [Kafka Architecture](../08-deep-dives/01-kafka.md).

### Retention and replay

A queue holds a message until it is acknowledged. A log-based topic keeps events for a retention window regardless of who has read them, which unlocks capabilities queues do not have:

- **Replay**: Reset a subscription's position to reprocess history after a consumer bug or a schema fix
- **Bootstrap**: A new subscriber can read from the beginning instead of needing a separate backfill pipeline
- **Independent recovery**: A consumer that was down for hours catches up from where it stopped

Decisions to make deliberately:

- **Retention window**: Long enough to survive a weekend outage and to bootstrap a new consumer, short enough to control storage cost
- **Replay safety**: Replay re-triggers side effects. Consumers that send emails or move money need a guard, such as a processed-event table or an effective date check
- **Starting position**: New subscriptions read from the earliest or latest offset. Getting this wrong either floods a new consumer or silently skips events

## Event schema design

A topic's schema is the contract between teams, and it outlives any individual service. It deserves more design attention than the broker choice.

A workable event envelope separates metadata from payload:

```json
{
  "eventId": "evt_01H8X...",
  "eventType": "order.placed",
  "eventVersion": 1,
  "occurredAt": "2026-01-15T10:32:04Z",
  "correlationId": "req_9f2c...",
  "data": {
    "orderId": "ord_123",
    "customerId": "cus_456",
    "totalCents": 4200,
    "currency": "USD"
  }
}
```

- `eventId` gives consumers a natural deduplication key
- `eventType` and `eventVersion` let a consumer route and reject what it does not understand
- `occurredAt` is when the fact happened, which is not when the message was delivered
- `correlationId` is what makes an asynchronous flow traceable end to end

Design guidelines:

- **Name events as facts in the past tense** (`order.placed`, `payment.settled`). An event that reads like an instruction (`send.email`) is a command aimed at one consumer, and belongs on a queue
- **Evolve additively**: New optional fields are safe; removing or renaming a field, or narrowing a type, is a new version. Consumers must ignore unknown fields for this to hold
- **Version explicitly** and publish both versions during a migration, since you cannot redeploy every consumer at once
- **Enforce schemas at publish time** with a registry or shared definitions, rather than discovering breakage in a consumer at 3am

### Thin versus fat events

How much state to put in the event is the recurring design argument:

- **Thin event (notification)**: Carries identifiers only, and the consumer calls back to fetch details. Keeps payloads small and the data authoritative, but reintroduces a synchronous dependency on the publisher and can produce a read storm on fan-out.
- **Fat event (event-carried state transfer)**: Carries the state the consumer needs. Consumers stay independent and can process history offline, at the cost of larger payloads, duplicated state, and a wider contract to maintain.

A practical middle ground is to carry the fields that consumers demonstrably need plus the identifiers to fetch the rest, and to remember that a thin event's callback may return state that has already moved on since the event was published.

## Common pitfalls

- **Using a topic as a command channel**: Publishing `send.welcome.email` and letting exactly one service subscribe is a queue wearing a topic's clothes. It breaks the moment a second subscriber appears
- **Unbounded fan-out**: Every new subscription multiplies broker load and duplicate handling; subscriptions need the same review a new API client would get
- **Ignoring consumer lag**: Lag is the primary health signal for a queue or subscription, and it is invisible unless you alert on it
- **No dead-letter path**: Without one, a poison message either blocks the channel or is silently dropped
- **Untraceable flows**: Without a correlation ID propagated through every hop, an asynchronous failure is nearly impossible to reconstruct; see [Observability](../02-scalability-and-reliability/12-observability.md)

## Pattern selection checklist

When choosing a pattern, answer:

- Is this a unit of work (queue) or a fact that many systems should see (topic/stream)?
- Does the producer need a reply, or is fire-and-forget enough?
- What delivery guarantee is required: lossy, at-least-once, or effectively exactly-once?
- Is per-key order required, or is unordered parallel processing acceptable?
- Do consumers need replay or bootstrapping from history?
- What happens on poison messages: retry, DLQ, or drop?
- Can consumers be idempotent? If not, messaging will create duplicate side effects.

## Interview talking points

- Start from the workload: job queue, event fan-out, or request-reply. Say which one the requirement is.
- Explain fan-out through subscriptions: broadcast across subscriptions, competing consumers within one.
- State delivery semantics explicitly (usually at-least-once plus idempotency), note that guarantees are per subscription, and resist the claim of true exactly-once delivery.
- Mention DLQs, lag and backpressure, and per-key ordering via a partition key.
- Mention retention and replay as the capability that separates a log-based stream from a queue.
- Treat the event schema as a public contract: envelope, versioning, additive evolution.
- Raise the dual-write problem and the outbox pattern when a service both writes to a database and publishes an event.
- Call out queue versus log/stream when the interviewer says "Kafka vs RabbitMQ/SQS."

## Reference materials

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/patterns/messaging/index.html)
- [Enterprise Integration Patterns - Publish-subscribe channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/PublishSubscribeChannel.html)
- [Martin Fowler - What do you mean by "event-driven"?](https://martinfowler.com/articles/201701-event-driven.html)
- [Application integration patterns for microservices: Fan-out strategies](https://aws.amazon.com/blogs/compute/application-integration-patterns-for-microservices-fan-out-strategies/)
