# Messaging and Processing

Moving work and data off the request path, then processing it: queues, events, and change streams first, then batch and stream processing, and finally the analytical stores where results land.

## Contents

### Messaging

| Topic                                                          | Key Concepts                                                                                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [Messaging Patterns](./01-messaging-patterns.md)               | Queues vs topics vs streams, subscriptions and fan-out, delivery semantics, DLQs, outbox, event schemas |
| [Event-Driven Architecture](./02-event-driven-architecture.md) | Events vs commands, notification vs state transfer, choreography vs orchestration                       |
| [Change Data Capture](./03-change-data-capture.md)             | Log tailing, snapshot plus stream bootstrapping, schema evolution, replication slot retention           |

### Processing and analytics

| Topic                                                        | Key Concepts                                                                                         |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| [Batch Processing and MapReduce](./04-batch-processing.md)   | Bounded jobs, idempotent reruns and backfills, map, shuffle, and reduce, data locality, skew         |
| [Stream Processing](./05-stream-processing.md)               | Event time vs processing time, windows, watermarks, stateful operators, checkpoints, Lambda vs Kappa |
| [Data Warehouses and OLAP](./06-data-warehouses-and-olap.md) | OLTP vs OLAP, columnar storage, star schemas, ETL vs ELT, lakehouses, real-time OLAP engines         |

---

**Tip**: Each topic ends with interview talking points, and most include links for deeper reading.
