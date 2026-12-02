# Scalability and Reliability

The quality attributes a design is judged on, and the building blocks that deliver them.

## Contents

| Topic                                                    | Key Concepts                                                                               |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Latency and Throughput](./01-latency-and-throughput.md) | Latency components, round-trip time, percentiles and tail latency, bandwidth-delay product |
| [Availability](./02-availability.md)                     | SLIs/SLOs/SLAs, availability composition, redundancy and failover, RTO/RPO, error budgets  |
| [Reliability](./03-reliability.md)                       | Correctness over time, MTTF/MTTR/MTBF, idempotency and deduplication, outbox pattern       |
| [Scalability](./04-scalability.md)                       | Vertical vs horizontal scaling, statelessness, data partitioning, hot keys                 |
| [Caching](./05-caching.md)                               | Cache-aside, read/write strategies, invalidation and eviction, cache failure modes         |
| [Proxies](./06-proxies.md)                               | Forward vs reverse proxy, sidecar proxies, TLS termination, request routing                |
| [Load Balancing](./07-load-balancing.md)                 | Load-balancing algorithms, layer 4 vs layer 7, health checks, session affinity             |
| [CDN](./08-cdn.md)                                       | Edge caching, push vs pull, cache-control directives, origin shielding, anycast routing    |
| [Rate Limiting](./09-rate-limiting.md)                   | Token bucket, leaky bucket, fixed/sliding window algorithms, distributed limits            |
| [Resilience](./10-resilience.md)                         | Cascading failures, timeouts and retries, circuit breakers, bulkheads, chaos engineering   |
| [Circuit Breaker](./11-circuit-breaker.md)               | Closed/open/half-open state machine, failure-rate thresholds, fail-fast                    |
| [Observability](./12-observability.md)                   | Metrics, logs, distributed tracing, sampling, RED/USE methods, alerting                    |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
