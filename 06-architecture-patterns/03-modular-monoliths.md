---
title: "Modular monoliths"
concepts:
  - modular-monolith
  - bounded-contexts
  - module-boundaries
  - monolith-first
  - strangler-fig
  - branch-by-abstraction
  - anti-corruption-layer
related:
  - 06-architecture-patterns/01-layered-architecture.md
  - 06-architecture-patterns/02-hexagonal-architecture.md
  - 06-architecture-patterns/04-microservices-architecture.md
  - 06-architecture-patterns/11-saga.md
---

# Modular monoliths

"Monolith or microservices?" is usually asked as if there were only two answers. There is a third one that most systems should start with: a **modular monolith**, a single deployable application whose code is split into modules along business boundaries, with those boundaries enforced as strictly as if they were network calls.

This note covers what a modular monolith is, how to keep its boundaries real, why it is the right starting point for most products, when a module should become a service, and how to migrate an existing system piece by piece without a big-bang rewrite.

## The spectrum

Architectures are not a binary choice. They sit on a spectrum of how strongly the code is divided and how independently the pieces are deployed.

```plaintext
big ball of mud      layered monolith       modular monolith        microservices
---------------      ----------------       ----------------        -------------
no structure         split by technical     split by business       split by business
                     layer (web, service,   capability, one         capability, one
                     data)                  deployable              deployable each

one deployable       one deployable         one deployable          many deployables
anything calls       layers call down,      modules call only       services call only
anything             but every feature      each other's public     each other's APIs,
                     touches every layer    APIs                    over the network
```

- **Big ball of mud**: No enforced structure. Any class can call any other and any code can query any table. Change is risky because nothing is isolated
- **Layered monolith**: Split by technical concern (see [layered architecture](./01-layered-architecture.md)). Better than nothing, but a single feature still cuts through every layer, and the "order" logic is spread across the whole codebase
- **Modular monolith**: Split by business capability (orders, payments, catalog), each module owning its logic and data, all deployed together. Modules may use layers or [hexagonal architecture](./02-hexagonal-architecture.md) internally
- **Microservices**: The same business split, but each module is its own deployable with its own data store, talking over the network (see [microservices architecture](./04-microservices-architecture.md))

The important observation is that the big step is from the second column to the third, not from the third to the fourth. Getting the **boundaries** right is the hard part. Putting a network between them is comparatively mechanical, once the boundaries are good.

## What makes a module

A module is not a folder. It is a unit with an explicit contract and private insides.

- **A bounded context**: A coherent piece of the business with its own language and rules, in the domain-driven design sense. "Order" means something specific inside the ordering module, and the billing module is free to model its own version of it
- **A public API**: An interface or facade that is the only thing other modules may call. It speaks in the module's own terms (`placeOrder`, `getOrderSummary`), not in database terms
- **Private internals**: Entities, repositories, and helpers that no other module can import
- **Its own data**: Tables (ideally a separate schema) that only this module reads and writes. Other modules get data by calling the API, never by querying the tables

```plaintext
+--------------------------------- one process, one deployable ---------------------------------+
|                                                                                                |
|   +---------- orders ----------+      +---------- payments --------+      +---- catalog ----+  |
|   | OrdersApi (public)         | ---> | PaymentsApi (public)       |      | CatalogApi      |  |
|   |----------------------------|  ok  |----------------------------|      |-----------------|  |
|   | domain, services (private) |      | domain, services (private) |      | (private)       |  |
|   | orders schema              |      | payments schema            |      | catalog schema  |  |
|   +----------------------------+      +----------------------------+      +-----------------+  |
|          |                                       ^                                ^            |
|          |  ok: call CatalogApi.getProduct       |                                |            |
|          +---------------------------------------)--------------------------------+            |
|          |                                       |                                             |
|          +--- FORBIDDEN: import payments.domain.PaymentEntity                                 |
|          +--- FORBIDDEN: SELECT ... FROM payments.charges JOIN orders.orders ...               |
|                                                                                                |
+------------------------------------------------------------------------------------------------+
```

The two forbidden arrows are what separates a modular monolith from a big ball of mud with nicer folders. A module reaching into another module's classes couples the code. A module joining across another module's tables couples the data, which is worse, because it blocks ever splitting the two apart.

## Enforcing boundaries

Boundaries that are only documented will erode within months, because the shortcut is always one import away. Make them mechanical.

- **Build-time dependency rules**: Separate build modules or packages per business module, where only the API package is exported. Java modules, .NET assemblies with internal visibility, Go internal packages, and separate workspace packages in JavaScript all support this
- **Architecture tests**: Tests that fail the build when a forbidden dependency appears, for example "nothing outside `payments` may depend on `payments.internal`". Tools such as ArchUnit (Java) and import-linting rules in other ecosystems do this
- **Separate schemas per module**: Each module owns a database schema, and its database user only has rights on that schema. A cross-module join then fails at runtime instead of being merged quietly
- **No cross-module joins or foreign keys**: Refer to other modules' entities by ID only. If a screen needs data from two modules, compose it in the application layer or build a read model
- **Code ownership**: Each module has an owning team listed in the repository, so changes to a module's API get reviewed by its owners

## Communication inside the monolith

Modules talk in two ways, both in-process.

- **Synchronous calls through the module API**: For queries and for commands that need an immediate answer. A plain method call, with no network, no serialization, and no partial failure
- **In-process domain events**: For reactions that the caller should not know about. The orders module publishes `OrderPlaced` on an in-memory event bus, and the loyalty module subscribes to award points. The publisher does not depend on the subscriber

Domain events are the same decoupling idea described in [event-driven architecture](../05-messaging-and-processing/02-event-driven-architecture.md), without a broker. They are also the seam that makes later extraction easy: when loyalty becomes a separate service, the in-memory event becomes a message on a topic, and the orders code does not change.

One trap: an in-memory event dispatched after the transaction commits is lost if the process crashes in between. If a subscriber must reliably see every event, record events in an outbox table inside the same transaction, which is the same mechanism as the [transactional outbox](./12-transactional-outbox.md).

## Why start with a modular monolith

For a new product, or a team still learning its domain, the modular monolith keeps most of the benefits of services and avoids most of the costs.

- **One deployment**: One pipeline, one artifact, one thing to roll back. No version skew between services
- **No network between modules**: Calls cannot time out, retry, or fail halfway. No service discovery, no circuit breakers, no distributed tracing needed just to follow one request
- **Local transactions**: Placing an order and reserving stock can still commit atomically in one database transaction. Across services the same thing needs a [saga](./11-saga.md)
- **Cheap boundary changes**: Early on, the boundaries will be wrong. Moving a class between modules is a refactor. Moving a responsibility between services is a migration across two codebases, two data stores, and two deployment pipelines
- **Simple operations**: One process to monitor, scale, and debug

This is the "monolith first" advice: build the monolith with clean module boundaries, learn where the real seams are, and extract services only where there is a concrete reason. Teams that start with microservices usually draw the boundaries before they understand the domain, then pay for every wrong boundary with distributed changes.

## When to extract a service

Extract a module into a service when a concrete force demands independence, and name that force out loud.

- **Independent scaling**: One module needs very different resources from the rest (a CPU-heavy image pipeline next to a light CRUD app), and scaling the whole monolith for it is wasteful
- **Different release cadence**: One area changes many times a day while the rest is stable, and coupling their releases slows one or endangers the other
- **Team ownership and autonomy**: Several teams are blocked on one shared deployment pipeline, and giving one team its own deployable removes the coordination cost
- **Fault isolation**: A module can crash or exhaust memory, and that should not take down checkout with it
- **A different technology need**: The module genuinely needs a different runtime, language, or data store

"Microservices are the modern way" is not on the list. Each extraction converts in-process calls into network calls and local transactions into distributed ones, so it must buy something specific.

## Migration patterns

Most real migrations start from a monolith that is not modular at all. The rule is to migrate incrementally, one capability at a time, with the system working at every step. A big-bang rewrite that replaces everything at once is the most common way these projects fail.

### Strangler fig

Named after a vine that grows around a tree until it replaces it. A routing layer (a reverse proxy, an API gateway, or a facade inside the monolith) sits in front of the old system. Capabilities are reimplemented one at a time in the new service, and the router sends their traffic to the new code. The old system shrinks until it can be removed.

```mermaid
graph LR
    subgraph "Stage 1: proxy in front"
        C1[Clients] --> P1[Router]
        P1 --> M1[Monolith<br/>all capabilities]
    end
    subgraph "Stage 2: one capability moved"
        C2[Clients] --> P2[Router]
        P2 -->|/catalog| S2[Catalog service]
        P2 -->|everything else| M2[Monolith]
    end
    subgraph "Stage 3: monolith retired"
        C3[Clients] --> P3[Router]
        P3 --> S3a[Catalog service]
        P3 --> S3b[Orders service]
        P3 --> S3c[Payments service]
    end
```

The router is what makes this safe. A capability can be moved for a small percentage of traffic first, compared against the old path, and switched back instantly if something is wrong. See [service infrastructure patterns](./05-service-infrastructure-patterns.md#api-gateway) for the gateway that usually plays this role.

### Branch by abstraction

Used when the code to replace sits deep inside the monolith rather than at the edge where a router can intercept it.

1. Introduce an abstraction (an interface) in front of the existing implementation, and move all callers to the abstraction
2. Build the new implementation behind the same abstraction, for example a client that calls the new service
3. Switch callers to the new implementation with a feature flag, gradually
4. Remove the old implementation and, if it no longer earns its place, the abstraction

The codebase stays releasable throughout, because both implementations exist side by side until the switch is complete.

### Anti-corruption layer

A translation layer between the new service and the legacy system, so the old system's model does not leak into the new one. The new service speaks its own clean domain language, and the anti-corruption layer converts to and from the legacy model, field names, and quirks. Without it, the new service inherits the legacy design it was supposed to escape.

### Extracting the data

Moving code is the easy half. The data usually lives in shared tables that half the monolith reads, and it must end up owned by the new service. A typical sequence:

1. **Give the data one owner inside the monolith first**: Route every read and write of those tables through the module's API, so nothing else touches them directly
2. **Create the new store and keep it in sync**: Backfill it, then stream ongoing changes from the old tables with [change data capture](../05-messaging-and-processing/03-change-data-capture.md)
3. **Move reads**: Point reads at the new service, compare results against the old path, and fix differences
4. **Move writes**: Switch the source of truth to the new service, and if other parts of the monolith still need the data, sync it back the other way for a transition period
5. **Delete the old tables** once nothing reads them

### The transactions you lose

Once a business operation spans two services, it can no longer commit in one database transaction. An order and its stock reservation used to be atomic and now are two writes in two systems. Plan for it explicitly:

- Model the multi-step operation as a [saga](./11-saga.md) with compensating actions
- Publish events reliably with the [transactional outbox](./12-transactional-outbox.md), so a committed change always produces its event
- Make consumers idempotent, since messages will be delivered more than once

This is the main cost of extraction, and the main reason not to extract modules that change together inside one transaction.

## Common anti-patterns

- **The distributed monolith**: Services that must be deployed together, share a database, or call each other synchronously in long chains. It has all the costs of microservices and none of the independence. Usually the result of splitting along technical layers or extracting before the boundaries were understood
- **Extracting too early**: Splitting into services on day one, before the domain is understood, then paying for every wrong boundary with cross-service changes and distributed transactions
- **A shared database across "services"**: Several deployables reading and writing the same tables. They are coupled through the schema, so no service can change its data model alone
- **Modules that reach into each other's tables**: The modular monolith version of the same mistake. It feels harmless inside one process, and it is exactly what makes later extraction impossible
- **Folders instead of modules**: A `modules/` directory with no enforced visibility. Within a few months every module imports every other one
- **The big-bang rewrite**: Freezing the old system to rebuild everything at once. The new system chases a moving target and the business waits years for value

## Interview talking points

- Present the spectrum: layered monolith, modular monolith, microservices. The hard part is drawing business boundaries, not adding a network
- Default to a modular monolith for a new product, with modules owning their data and talking through public APIs or in-process events
- Enforce boundaries mechanically: package visibility, architecture tests, a schema per module, no cross-module joins
- Extract a service only for a named reason: independent scaling, release cadence, team autonomy, fault isolation, or a different technology need
- Migrate incrementally with the strangler fig and branch by abstraction, and protect the new model with an anti-corruption layer
- Say what extraction costs: local transactions become sagas, events need an outbox, and consumers must be idempotent
- Name the distributed monolith as the failure mode to avoid

## Reference materials

- [Martin Fowler - Monolith First](https://martinfowler.com/bliki/MonolithFirst.html)
- [Martin Fowler - Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Martin Fowler - Branch By Abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)
