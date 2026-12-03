# Architecture Patterns

Proven ways to structure an application and its services, separate reads from writes, and keep data consistent when one local transaction is no longer enough.

## Contents

### Structural patterns

| Topic                                                                      | Key Concepts                                                                                                |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [Layered Architecture](./01-layered-architecture.md)                       | Separation of concerns, dependency direction and inversion, anemic domain model                             |
| [Hexagonal Architecture](./02-hexagonal-architecture.md)                   | Ports and adapters, application core isolation, testability without infrastructure                          |
| [Modular Monoliths](./03-modular-monoliths.md)                             | Modules along business boundaries, enforced interfaces, monolith first, strangler fig, extracting services  |
| [Microservices Architecture](./04-microservices-architecture.md)           | Business capability alignment, decentralized data, service granularity, the platform services assume        |
| [Service Infrastructure Patterns](./05-service-infrastructure-patterns.md) | API gateway, service discovery, service mesh and sidecars, config and secret distribution                   |
| [Backend for Frontend](./06-backend-for-frontend.md)                       | One gateway per client type, ownership boundaries, shared edge plus per-client BFFs                         |
| [Multi-Tenancy and Cells](./07-multi-tenancy.md)                           | Silo, pool, and bridge isolation, tenant context, noisy neighbors, tenant sharding, cell-based architecture |

### Data patterns

| Topic                                    | Key Concepts                                                                     |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| [Event Sourcing](./08-event-sourcing.md) | Event store and streams, aggregates, projections, snapshotting, schema evolution |
| [CQRS](./09-cqrs.md)                     | Command query separation, write model vs read model, eventual consistency        |

### Distributed transaction patterns

| Topic                                                | Key Concepts                                                                      |
| ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| [Two-Phase Commit](./10-two-phase-commit.md)         | Prepare and commit phases, coordinator and participants, in-doubt transactions    |
| [Saga](./11-saga.md)                                 | Compensating transactions, choreography vs orchestration, eventual consistency    |
| [Transactional Outbox](./12-transactional-outbox.md) | Dual-write problem, outbox table, relay or polling publisher, change data capture |

---

**Tip**: Each topic ends with interview talking points, and most include links for deeper reading.
