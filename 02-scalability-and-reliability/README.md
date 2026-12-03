# Scalability and Reliability

The quality attributes a design is judged on, and the building blocks that deliver them. The first half is about serving more load faster. The second half is about staying correct and available while things fail.

## Contents

### Scale and performance

| Topic                                                    | Key Concepts                                                                                                      |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [Latency and Throughput](./01-latency-and-throughput.md) | Latency components, percentiles and tail latency, bandwidth-delay product, Little's Law, queueing and utilization |
| [Scalability](./02-scalability.md)                       | Vertical vs horizontal scaling, how a system grows, scaling by layer, autoscaling, capacity planning              |
| [Caching](./03-caching.md)                               | Cache-aside, write strategies, invalidation, eviction, stampede and penetration, sizing a cache                   |
| [Proxies](./04-proxies.md)                               | Forward, reverse, and sidecar proxies, TLS termination, request routing, proxy vs gateway vs load balancer        |
| [Load Balancing](./05-load-balancing.md)                 | Algorithms, layer 4 vs layer 7, health checks, session affinity, long-lived connections, redundancy               |
| [CDN](./06-cdn.md)                                       | Edge caching, push vs pull, cache-control directives, origin shielding, signed URLs, video segments               |
| [Rate Limiting](./07-rate-limiting.md)                   | Token bucket, leaky bucket, window algorithms, distributed limits, client retry behavior                          |

### Reliability

| Topic                                      | Key Concepts                                                                                          |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| [Availability](./08-availability.md)       | SLIs, SLOs, and SLAs, the nines, composing availability, disaster recovery strategies, release safety |
| [Reliability](./09-reliability.md)         | Correctness over time, MTTF and MTTR, idempotency, deduplication, data correctness controls           |
| [Resilience](./10-resilience.md)           | Cascading failures, timeouts, retries and backoff, bulkheads, load shedding, chaos engineering        |
| [Circuit Breaker](./11-circuit-breaker.md) | Closed, open, and half-open states, failure accounting, trial requests, granularity, anti-patterns    |
| [Observability](./12-observability.md)     | Metrics, logs, and traces, RED and USE methods, sampling, cardinality, SLO burn-rate alerting         |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
