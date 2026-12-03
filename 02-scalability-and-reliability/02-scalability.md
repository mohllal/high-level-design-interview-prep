---
title: "Scalability"
concepts:
  - vertical-vs-horizontal-scaling
  - stateless-services
  - read-write-separation
  - data-partitioning
  - async-processing
  - autoscaling
  - capacity-planning
related:
  - 02-scalability-and-reliability/01-latency-and-throughput.md
  - 02-scalability-and-reliability/03-caching.md
  - 02-scalability-and-reliability/05-load-balancing.md
  - 04-distributed-systems/03-database-partitioning.md
  - 00-interview-playbook/02-back-of-the-envelope-calculations.md
---

# Scalability

Scalability is the ability of a system to handle growth in traffic, data, and workload without unacceptable performance or cost.

It is not the same thing as performance. Performance is how fast one request is served today. Scalability is what happens to that number when the load multiplies. A system can be fast at 100 RPS and unusable at 10,000 RPS, and the fix is usually structural rather than a faster machine.

## Types of scalability

### Vertical scaling (scale up)

- Add more CPU/RAM/storage to a single machine
- Simple to start with: no architecture changes, no coordination
- Hits a hardware ceiling, gets expensive fast, and leaves a single point of failure

### Horizontal scaling (scale out)

- Add more machines and distribute work across them
- Better long-term growth and fault isolation: one node dying removes a fraction of capacity, not all of it
- Requires coordination. Something must distribute the work ([load balancing](./05-load-balancing.md)), split the data ([partitioning](../04-distributed-systems/03-database-partitioning.md)), and reconcile the results

Most designs start vertical because it is cheap and immediate, then go horizontal once the ceiling or the availability risk becomes the binding constraint.

## Dimensions of growth

Scale is not one number. Name which dimension is actually growing before choosing a technique:

- **Traffic growth**: More requests per second
- **Data growth**: More records, bigger indexes, longer history
- **Compute growth**: More expensive business logic or model inference per request
- **Geographic growth**: More users across more regions

Each dimension has a different answer. Traffic growth is solved with more stateless replicas. Data growth is solved with partitioning. Geographic growth is solved at the edge.

## How a system grows

Most systems scale through the same sequence of steps. Each step is taken because the previous design hit a specific bottleneck, not because the next pattern is fashionable.

```plaintext
stage 1  single server              [ app + db ]
         outgrown when: one machine runs out of CPU or memory, and it is a single point of failure

stage 2  split app and database     [ app ] --> [ db ]
         outgrown when: one app server caps capacity, and losing it is an outage

stage 3  load balancer, app pool    [ LB ] --> [ app ][ app ][ app ] --> [ db ]
         outgrown when: every read lands on the one database

stage 4  cache, read replicas       [ app pool ] --> [ cache ]
                                    [ app pool ] --> [ primary ] ==> [ replica ][ replica ]
         outgrown when: static files and slow work still sit on the request path

stage 5  CDN, async workers         users --> [ CDN ] --> [ LB ] --> [ app pool ] --> [ queue ] --> [ workers ]
         outgrown when: writes and data size outgrow one primary, and one region is too far for some users

stage 6  sharding, multi-region     region A: [ app pool ] --> [ shard 1 ][ shard 2 ][ shard 3 ]
                                    region B: [ app pool ] --> [ shard 1 ][ shard 2 ][ shard 3 ]
```

Each stage keeps everything from the stages before it. The useful interview move is to say which stage the requirements put you in, and which bottleneck pushes you to the next one, instead of jumping straight to stage 6.

## Common bottlenecks

Scaling work starts with finding the constraint, not with applying patterns:

- A single database primary absorbing every write
- Chatty synchronous service-to-service calls that multiply latency
- Hot keys and uneven partitioning that concentrate load on one shard
- Shared locks and contention on a common row, queue, or counter
- CPU-heavy endpoints served without caching

## Scaling by layer

Work through the request path in order. Each layer removes load from the one behind it, so fixing the outermost layer first is usually the cheapest win.

### Edge: serve it before it reaches you

- Push static and cacheable content to a [CDN](./06-cdn.md) so most reads never touch your infrastructure
- Terminate TLS and apply routing at a [reverse proxy](./04-proxies.md) rather than in application code

### Service tier: keep it stateless

- A stateless server keeps no per-client data between requests, so any replica can serve any request
- That is what makes replicas interchangeable, which is what makes adding a machine behind a [load balancer](./05-load-balancing.md) an actual capacity increase
- Move the state that used to live in process memory (sessions, uploads in progress, rate-limit counters) into a shared store such as Redis or the database
- Sticky sessions are the fallback when state cannot be externalized, at the cost of uneven load and lost state on restart

### Data tier: split reads from writes, then split the data

- **Read/write separation**: Send read-heavy traffic to [replicas](../04-distributed-systems/02-database-replication.md) and keep writes on the primary. Budget for replication lag and decide which reads must be read-your-writes consistent
- **Caching**: Put an [application cache](./03-caching.md) in front of expensive reads. Plan invalidation and stampede protection before you rely on it
- **Partitioning**: [Shard](../04-distributed-systems/03-database-partitioning.md) by a key that spreads load evenly, and expect to rebalance as traffic shifts

The data tier is usually the real ceiling. Application servers are easy to clone, but a single primary is not.

### Background: move slow work off the request path

- Push anything the user does not need to wait for (thumbnails, emails, indexing, analytics) onto a queue with dedicated workers
- Keeps user-facing latency flat while heavy work scales independently
- Trades immediate consistency for a job the user only sees the result of later

## Throughput, latency, and cost

A scalable design does more than survive more load. It also:

- Keeps latency within its SLO as load rises, including [p95/p99 tail latency](./01-latency-and-throughput.md)
- Maintains reliability under load instead of failing all at once
- Adds capacity without a linear (or worse) cost increase

If doubling traffic requires doubling every tier, the design scales but does not scale *economically*. That is usually a sign that a cache or an async path is missing.

## Capacity planning basics

- Estimate peak RPS/QPS, payload sizes, and growth rate. See [back-of-the-envelope calculations](../00-interview-playbook/02-back-of-the-envelope-calculations.md)
- Set explicit p95/p99 latency targets, not just averages
- Plan headroom (30-50% is a common starting point) so a node loss or a burst does not immediately saturate the rest
- Load test with realistic traffic shapes, including peaks and hot keys, not only average traffic

## Autoscaling

Autoscaling adds and removes instances automatically so capacity follows demand. It only works on a stateless tier, where a new instance can take traffic as soon as it is ready.

Three kinds of policy:

- **Target tracking**: Keep a metric near a target, such as 60% CPU, a request rate per instance, or queue depth per worker. For queue workers, queue depth or the age of the oldest message is the better signal, because CPU says nothing about a growing backlog
- **Scheduled**: Add capacity ahead of a known peak, such as a daily traffic curve or a planned launch
- **Predictive**: Forecast load from history and scale before it arrives. Useful when the pattern repeats and instances are slow to start

Reactive scaling is never instant:

```plaintext
spike    metric breaches    decision    instance boots    warm-up (caches, JIT, pools)    serving
  |-----------|----------------|---------------|-------------------------|------------------|
  |<------------------- several minutes of running hot on existing capacity ------------->|
```

What to get right:

- **Boot and warm-up time**: The time from decision to useful capacity is the gap your headroom has to cover. Smaller images, pre-warmed pools, and scheduled scaling shrink it
- **Cooldowns**: After a scaling action, wait before the next decision, so the group does not oscillate between adding and removing instances
- **Scale-in drains**: Removing an instance must stop new requests and let in-flight ones finish first. See [health checks](./05-load-balancing.md#health-checks) for connection draining
- **Minimum and maximum**: A minimum keeps enough instances across zones to survive a zone loss. A maximum bounds cost and protects downstream systems
- **It does not fix a saturated dependency**: More app instances mean more connections and more queries into the same database, which can make an overloaded database worse. The data tier needs its own plan (replicas, cache, sharding)

## Protecting the ceiling

Every system has a load it cannot serve. Scaling decides where that point is, and these decide what happens when you reach it:

- **[Rate limiting](./07-rate-limiting.md)**: Bounds what any single caller can consume, so one client cannot spend the whole fleet's capacity
- **Load shedding**: Drops low-priority work once the system is already saturated, protecting the critical paths
- **Autoscaling**: Adds capacity on a metric, but only as fast as instances boot, so it does not save you from a sudden spike on its own. See [autoscaling](#autoscaling)

Without these, the failure mode at the ceiling is a slow, total collapse instead of a partial, recoverable degradation.

## Scalability anti-patterns

- Splitting into microservices before a scaling or ownership problem exists
- One giant table with no partition strategy and no plan for when it stops fitting
- Tracking only average latency, so tail-latency regressions go unnoticed
- Unlimited retries under overload, which turns a slow dependency into an outage
- Caching without an invalidation plan, which trades a scale problem for a correctness one

## Interview talking points

- Start from bottleneck identification, not from a list of optimizations.
- Walk the scale path by layer: edge, service tier, data tier, background workers.
- Say which dimension is growing (traffic, data, compute, geography), because it determines the technique.
- Name the trade-offs you accept: consistency, operational complexity, and cost.
- Include observability and load testing as part of scale readiness, not as an afterthought.
