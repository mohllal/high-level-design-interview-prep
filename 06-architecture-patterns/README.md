# Architecture Patterns

Proven ways to structure services, separate reads from writes, and keep data consistent across services.

## Contents

### Structural patterns

| Topic                                                                      | Key Concepts                                                                                 |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [Layered Architecture](./01-layered-architecture.md)                       | Separation of concerns, dependency direction and inversion, anemic domain model              |
| [Hexagonal Architecture](./02-hexagonal-architecture.md)                   | Ports and adapters, application core isolation, testability without infrastructure           |
| [Microservices Architecture](./03-microservices-architecture.md)           | Business capability alignment, decentralized data management, service granularity            |
| [Backend for Frontend](./04-backend-for-frontend.md)                       | One gateway per client type, ownership boundaries, shared edge plus per-client BFFs          |
| [Service Infrastructure Patterns](./05-service-infrastructure-patterns.md) | API gateway, service discovery, service mesh and sidecar proxies, config/secret distribution |

### Data patterns

| Topic                                    | Key Concepts                                                                     |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| [Event Sourcing](./06-event-sourcing.md) | Event store and streams, aggregates, projections, snapshotting, schema evolution |
| [CQRS](./07-cqrs.md)                     | Command query separation, write model vs read model, eventual consistency        |

### Distributed transaction patterns

| Topic                                                | Key Concepts                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------ |
| [Two-Phase Commit](./08-two-phase-commit.md)         | Prepare and commit phases, coordinator and participants, in-doubt transactions |
| [Saga](./09-saga.md)                                 | Compensating transactions, choreography vs orchestration, eventual consistency |
| [Transactional Outbox](./10-transactional-outbox.md) | Dual-write problem, outbox table, relay/polling publisher, change data capture |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
