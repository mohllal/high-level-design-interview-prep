# High Level Design Interview Preparation

> [!NOTE]
> This is part of my personal interview prep. I also have separate repos for:
>
> - [Coding](https://github.com/mohllal/coding-interview-prep)
> - [Low-level design](https://github.com/mohllal/low-level-design-interview-prep)

These are my learning notes from preparing for high level design interviews. They started as scattered notes while I studied, and grew into the set of topics I keep coming back to: the concepts I want fresh in my head before an interview.

They are not a textbook. Each note focuses on what tends to come up in a design discussion (or at least my belief is that it does): the core idea, the trade-offs, the numbers worth remembering, and the mistakes worth avoiding. The goal is to refresh a topic in a few minutes, not to learn it from scratch.

## Contents

- [Interview Playbook](./00-interview-playbook/README.md)
  - [Interview Template](./00-interview-playbook/01-interview-template.md)
  - [Back-of-the-Envelope Calculations](./00-interview-playbook/02-back-of-the-envelope-calculations.md)
- [Communication](./01-communication/README.md)
  - [Client-Server Model](./01-communication/01-client-server.md)
  - [Networking Fundamentals](./01-communication/02-networking-fundamentals.md)
  - [DNS](./01-communication/03-dns.md)
  - [HTTP](./01-communication/04-http.md)
  - [Communication Patterns](./01-communication/05-communication-patterns.md)
  - [REST API](./01-communication/06-rest-api.md)
  - [Real-Time Communication](./01-communication/07-realtime-communication.md)
  - [Peer-to-Peer Networks](./01-communication/08-peer-to-peer-networks.md)
- [Scalability and Reliability](./02-scalability-and-reliability/README.md)
  - [Latency and Throughput](./02-scalability-and-reliability/01-latency-and-throughput.md)
  - [Scalability](./02-scalability-and-reliability/02-scalability.md)
  - [Caching](./02-scalability-and-reliability/03-caching.md)
  - [Proxies](./02-scalability-and-reliability/04-proxies.md)
  - [Load Balancing](./02-scalability-and-reliability/05-load-balancing.md)
  - [CDN](./02-scalability-and-reliability/06-cdn.md)
  - [Rate Limiting](./02-scalability-and-reliability/07-rate-limiting.md)
  - [Availability](./02-scalability-and-reliability/08-availability.md)
  - [Reliability](./02-scalability-and-reliability/09-reliability.md)
  - [Resilience](./02-scalability-and-reliability/10-resilience.md)
  - [Circuit Breaker](./02-scalability-and-reliability/11-circuit-breaker.md)
  - [Observability](./02-scalability-and-reliability/12-observability.md)
- [Data Storage](./03-data-storage/README.md)
  - [Relational Databases](./03-data-storage/01-relational-databases.md)
  - [Non-Relational Databases](./03-data-storage/02-non-relational-databases.md)
  - [SQL vs NoSQL](./03-data-storage/03-sql-vs-nosql.md)
  - [Database Indexes](./03-data-storage/04-database-indexes.md)
  - [B-Trees](./03-data-storage/05-b-trees.md)
  - [Bloom Filters](./03-data-storage/06-bloom-filters.md)
  - [LSM Trees](./03-data-storage/07-lsm-trees.md)
  - [Wide-Column Databases](./03-data-storage/08-wide-column-databases.md)
  - [Search Engines](./03-data-storage/09-search-engines.md)
  - [Checksums](./03-data-storage/10-checksums.md)
  - [Object Storage](./03-data-storage/11-object-storage.md)
  - [Distributed File Systems](./03-data-storage/12-distributed-file-systems.md)
- [Distributed Systems](./04-distributed-systems/README.md)
  - [Hashing](./04-distributed-systems/01-hashing.md)
  - [Database Replication](./04-distributed-systems/02-database-replication.md)
  - [Database Partitioning](./04-distributed-systems/03-database-partitioning.md)
  - [Multi-Region Replication](./04-distributed-systems/04-multi-region-replication.md)
  - [Consistency Models](./04-distributed-systems/05-consistency-models.md)
  - [CAP and PACELC](./04-distributed-systems/06-cap-and-pacelc.md)
  - [Clocks and Ordering](./04-distributed-systems/07-clocks-and-ordering.md)
  - [Unique ID Generation](./04-distributed-systems/08-unique-id-generation.md)
  - [Concurrency Control](./04-distributed-systems/09-concurrency-control.md)
  - [Leader Election](./04-distributed-systems/10-leader-election.md)
  - [Consensus](./04-distributed-systems/11-consensus.md)
- [Messaging and Processing](./05-messaging-and-processing/README.md)
  - [Messaging Patterns](./05-messaging-and-processing/01-messaging-patterns.md)
  - [Event-Driven Architecture](./05-messaging-and-processing/02-event-driven-architecture.md)
  - [Change Data Capture](./05-messaging-and-processing/03-change-data-capture.md)
  - [Batch Processing and MapReduce](./05-messaging-and-processing/04-batch-processing.md)
  - [Stream Processing](./05-messaging-and-processing/05-stream-processing.md)
  - [Data Warehouses and OLAP](./05-messaging-and-processing/06-data-warehouses-and-olap.md)
- [Architecture Patterns](./06-architecture-patterns/README.md)
  - [Layered Architecture](./06-architecture-patterns/01-layered-architecture.md)
  - [Hexagonal Architecture](./06-architecture-patterns/02-hexagonal-architecture.md)
  - [Modular Monoliths](./06-architecture-patterns/03-modular-monoliths.md)
  - [Microservices Architecture](./06-architecture-patterns/04-microservices-architecture.md)
  - [Service Infrastructure Patterns](./06-architecture-patterns/05-service-infrastructure-patterns.md)
  - [Backend for Frontend](./06-architecture-patterns/06-backend-for-frontend.md)
  - [Multi-Tenancy and Cells](./06-architecture-patterns/07-multi-tenancy.md)
  - [Event Sourcing](./06-architecture-patterns/08-event-sourcing.md)
  - [CQRS](./06-architecture-patterns/09-cqrs.md)
  - [Two-Phase Commit](./06-architecture-patterns/10-two-phase-commit.md)
  - [Saga](./06-architecture-patterns/11-saga.md)
  - [Transactional Outbox](./06-architecture-patterns/12-transactional-outbox.md)
- [Security](./07-security/README.md)
  - [Authentication](./07-security/01-authentication.md)
  - [OAuth 2.0](./07-security/02-oauth2.md)
  - [Authorization](./07-security/03-authorization.md)
  - [API Security](./07-security/04-api-security.md)
  - [Encryption and Key Management](./07-security/05-encryption-and-key-management.md)
- [Deep Dives](./08-deep-dives/README.md)
  - [PostgreSQL](./08-deep-dives/01-postgres.md)
  - [DynamoDB](./08-deep-dives/02-dynamodb.md)
  - [Cassandra](./08-deep-dives/03-cassandra.md)
  - [Redis](./08-deep-dives/04-redis.md)
  - [Kafka](./08-deep-dives/05-kafka.md)
- [Case Studies](./09-case-studies/README.md)
  - [URL Shortening System](./09-case-studies/01-url-shortening-system.md)
  - [OCR File Processing System](./09-case-studies/02-ocr-file-processing-system.md)
  - [Sensor Data Analytics](./09-case-studies/03-sensor-data-analytics.md)

## Additional resources

### Books

*Not all of these have been read cover to cover. This list mixes books I have read, partially read, or heard consistently good things about.*

#### Software architecture

- *Patterns of Enterprise Application Architecture* by Martin Fowler
- *Building Microservices* by Sam Newman
- *Software Architecture Patterns* by Mark Richards
- *Designing Distributed Systems* by Brendan Burns

#### Distributed systems

- *Designing Data-Intensive Applications* by Martin Kleppmann
- *Understanding Distributed Systems* by Roberto Vitillo
- *Database Internals* by Alex Petrov
- *Distributed Systems: Principles and Paradigms* by Andrew S. Tanenbaum, Maarten van Steen
- *Patterns of Distributed Systems* by Unmesh Joshi
- *Release It!* by Michael Nygard
- *Site Reliability Engineering* by Google (free to read online)

### Interactive practice

- [System Designer](https://systemdesigner.io/) - Free browser game for practising system design by drawing an architecture and running a simulated day of traffic through it

## Contributing

This repository reflects personal learning and interview preparation. It is primarily for personal use, learning and sharing knowledge, but suggestions and improvements are welcome through issues and pull requests.
