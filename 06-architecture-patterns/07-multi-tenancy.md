---
title: "Multi-tenancy and cell-based architecture"
concepts:
  - tenant-isolation-models
  - pooled-data-isolation
  - tenant-context-propagation
  - noisy-neighbors
  - tenant-sharding
  - cell-based-architecture
related:
  - 04-distributed-systems/03-database-partitioning.md
  - 02-scalability-and-reliability/07-rate-limiting.md
  - 06-architecture-patterns/04-microservices-architecture.md
  - 07-security/02-oauth2.md
---

# Multi-tenancy and cell-based architecture

A **tenant** is a customer organization in a SaaS product: a company, a team, or a workspace whose users and data belong together. A multi-tenant system serves many tenants from one product, and usually from shared infrastructure.

Every multi-tenant design is pulled in two directions at once:

- **Share for cost**: One fleet, one database cluster, and one deployment for thousands of tenants is far cheaper to run and operate than thousands of copies
- **Isolate for safety**: Tenants expect their data to be invisible to others, their performance to be unaffected by a neighbor's traffic spike, and sometimes their data to live in a specific region or a dedicated environment

The design question is never "shared or isolated". It is **which layers are shared, which are isolated, and for which tenants**. This note covers the isolation models, how pooled data is kept separate, how tenant context flows through a system, how to contain noisy neighbors, and how cell-based architecture limits the blast radius of failures.

## Isolation models

There are three broad models. Real systems mix them by layer and by customer segment.

### Silo: a stack per tenant

Each tenant gets its own deployment, its own database, or both.

```plaintext
tenant A                    tenant B                    tenant C
+--------------+            +--------------+            +--------------+
|  app tier    |            |  app tier    |            |  app tier    |
+--------------+            +--------------+            +--------------+
|  database A  |            |  database B  |            |  database C  |
+--------------+            +--------------+            +--------------+
```

Isolation is as strong as it gets: a bug, a breach, or a traffic spike in one stack cannot reach another. The cost is linear in the number of tenants. Every tenant needs provisioning, monitoring, patching, and migrations, and most of that capacity sits idle. It works for tens or hundreds of large tenants, not for tens of thousands of small ones.

### Pool: shared everything

All tenants share the app tier and the database, and every row carries a `tenant_id`.

```plaintext
              tenants A, B, C, ... (thousands)
                           |
                 +-------------------+
                 |  shared app tier  |
                 +-------------------+
                 |  shared database  |
                 |  every row has    |
                 |  tenant_id        |
                 +-------------------+
```

This is the cheapest model to run, onboarding a tenant is just inserting a row, and one deployment upgrades everyone. Isolation is logical rather than physical, so it depends entirely on the code getting tenant scoping right on every query. A heavy tenant shares resources with everyone else, which is the noisy neighbor problem.

### Bridge: mix per layer or per tenant

The hybrid models share some layers and isolate others.

```plaintext
shared app tier                         pooled tier plus siloed premium tenants
+-----------------------------+         +-------------------------+  +-------------+
|        shared app tier      |         |     shared app tier     |  | app tier X  |
+---------+---------+---------+         +-------------------------+  +-------------+
| schema A| schema B| schema C|         |  shared DB (tenant_id)  |  | database X  |
+---------+---------+---------+         +-------------------------+  +-------------+
     one database, a schema               most tenants                enterprise tenant X
     or database per tenant
```

Common shapes:

- **Shared app tier, schema or database per tenant**: The code is shared, the data is separated physically
- **Pool for most tenants, silo for some**: Small and free-tier tenants share a pool, and enterprise tenants that pay for it (or require it for compliance) get a dedicated stack
- **Shared control plane, separate data plane**: Identity, billing, and tenant management are global, while the services that hold customer data are deployed per tenant or per group of tenants

### Comparing the models

| Dimension                | Silo                            | Pool                          | Bridge                            |
| ------------------------ | ------------------------------- | ----------------------------- | --------------------------------- |
| Cost per tenant          | Highest                         | Lowest                        | In between                        |
| Isolation                | Physical, strongest             | Logical, depends on code      | Physical for data, shared compute |
| Operational overhead     | Grows with tenant count         | Roughly constant              | Grows with the siloed parts       |
| Noisy neighbor risk      | None                            | Highest                       | Reduced for the isolated layers   |
| Onboarding speed         | Slow (provision a stack)        | Instant (insert a row)        | Moderate                          |
| Per-tenant customization | Easy (versions, config, region) | Hard (one deployment for all) | Possible for the siloed parts     |

## Data isolation in a pooled database

In the pool model, one bad query can show one tenant another tenant's data. That is the most serious failure a SaaS product can have, so tenant scoping has to be enforced structurally, not remembered by each developer.

- **`tenant_id` on every tenant-owned table**: Including join tables and child tables, so a query never has to join through a parent to find the owner
- **`tenant_id` first in every index and unique constraint**: An index on `(tenant_id, email)` keeps each tenant's lookups fast and makes uniqueness per tenant, so two tenants can each have a user `alice@example.com`
- **Foreign keys that include the tenant**: A composite key such as `(tenant_id, order_id)` makes it impossible to attach one tenant's line item to another tenant's order

### Row-level security

The database can enforce scoping itself. In Postgres, row-level security (RLS) attaches a policy to a table, and every query is filtered by it automatically.

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- at the start of each request or transaction
SET LOCAL app.tenant_id = '6f1c...';
SELECT * FROM orders WHERE status = 'open';   -- only this tenant's rows come back
```

One trap: RLS does not apply to the table's owner or to superusers. If the application connects as the role that owns the tables, every policy is silently ignored. Connect as a separate, non-owner role, or add `ALTER TABLE orders FORCE ROW LEVEL SECURITY` so the owner is filtered too.

The application sets the tenant once per transaction, and a forgotten `WHERE tenant_id = ...` returns nothing instead of everything. RLS is a backstop, not a replacement for scoped queries: the policy adds a predicate to every query, the connection pool must reset the setting between requests, and admin roles that bypass RLS need tight control.

### Schema per tenant

Putting each tenant in its own schema gives cleaner separation (a missing filter cannot cross schemas) and makes per-tenant backup, restore, and deletion simple. It stops scaling at thousands of tenants:

- **Catalog bloat**: Thousands of schemas times dozens of tables means hundreds of thousands of tables, which slows the planner, backups, and tooling
- **Migrations**: Every schema change must run against every schema, and a migration that fails halfway leaves tenants on different versions
- **Connection handling**: Switching `search_path` per request interacts badly with connection pooling

Schema per tenant suits hundreds of tenants with strong separation needs. For thousands of small tenants, a pooled schema with `tenant_id` and RLS is the usual answer.

## Tenant context

Every request has to know which tenant it belongs to, and every layer has to respect it.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant S as Service
    participant Q as Queue
    participant W as Worker
    participant DB as Database

    C->>G: request (acme.app.com, token with tenant claim)
    G->>G: resolve tenant, check token tenant matches
    G->>S: request + tenant_id header
    S->>DB: SET app.tenant_id, then query
    S->>Q: job message with tenant_id
    Q->>W: deliver job
    W->>DB: SET app.tenant_id from the message, then query
```

- **Resolve it once, at the edge**: From the subdomain (`acme.app.com`), a path prefix, or a claim in the access token (see [OAuth 2.0](../07-security/02-oauth2.md)). If a request carries both, check that they agree
- **Never trust a tenant ID the client sends in the body**: Derive it from authentication, or a user can simply change it
- **Propagate it everywhere**: Service-to-service headers, message envelopes for async jobs, scheduled tasks, and log and trace context. A background job with no tenant context is where leaks usually happen
- **Enforce it at the data layer**: A repository layer or ORM scope that always adds the tenant filter, plus RLS as a backstop, so correctness does not depend on every query author remembering

## Noisy neighbors

In shared infrastructure, one tenant's bulk import, runaway integration, or viral moment can consume the capacity everyone else needs. The defenses work at different levels.

- **Per-tenant rate limits and quotas**: Key limits by tenant as well as by user, so one tenant cannot exhaust the shared API. See [rate limiting](../02-scalability-and-reliability/07-rate-limiting.md)
- **Per-tenant concurrency limits**: Cap in-flight requests and running jobs per tenant, so a tenant with 10,000 queued exports does not occupy every worker
- **Fair queuing**: Instead of one FIFO queue for all background work, round-robin across per-tenant queues, so a small tenant's single job is not stuck behind a big tenant's backlog
- **Tiered resources**: Separate pools of workers or databases per plan, so free-tier load cannot affect paying tenants
- **Move the heavy tenant**: When a tenant consistently outgrows its share, give it its own shard or cell. This is the escape hatch that makes the pool model safe

```plaintext
one shared FIFO queue                     fair queuing across tenants

[A][A][A][A][A][A][A][B][C]               queue A: [A][A][A][A][A][A]
 tenant B and C wait behind A's backlog   queue B: [B]
                                          queue C: [C]
                                          workers take A, B, C, A, A, ...
```

## Sharding by tenant

When one database is no longer enough, the tenant is the natural partition key. Almost every query is scoped to one tenant, so a tenant's data lives together on one shard and queries never fan out. See [database partitioning](../04-distributed-systems/03-database-partitioning.md).

Two problems come with it:

- **Whales**: Tenant sizes follow a long tail. Most tenants are tiny, and a few are larger than everyone else combined. Hashing tenants across shards spreads tenant counts evenly but not load, so one whale can saturate a shard. Large tenants get placed deliberately, on a dedicated shard, or split by a second key such as `(tenant_id, project_id)`
- **Moving tenants**: Rebalancing means moving a whole tenant from one shard to another while it is live, which requires copying its data, catching up on changes, and cutting over

Both are much easier with a **tenant directory**: a small, highly available lookup table that maps each tenant to its shard (or cell). Routing reads the directory instead of computing a hash, so any tenant can be placed anywhere and moved by updating one row.

```plaintext
tenant directory                 shards
tenant   -> location
acme     -> shard 1             shard 1: acme, globex, ... (many small tenants)
globex   -> shard 1             shard 2: initech, ...
initech  -> shard 2             shard 7: megacorp only (a whale, placed deliberately)
megacorp -> shard 7
```

## Cell-based architecture

Sharding the database limits how much data one failure affects. **Cell-based architecture** applies the same idea to the whole stack.

A **cell** is a complete, independent copy of the system (load balancers, services, databases, queues, caches) that serves a subset of tenants. Cells share nothing with each other. A thin **cell router** at the front maps each tenant to its cell using a tenant directory.

```mermaid
graph TD
    U[Clients] --> R[Cell router<br/>tenant directory]
    R --> C1
    R --> C2
    R --> C3
    subgraph C1[Cell 1: tenants A-F]
        A1[Services] --> D1[(Databases)]
    end
    subgraph C2[Cell 2: tenants G-M]
        A2[Services] --> D2[(Databases)]
    end
    subgraph C3[Cell 3: enterprise tenant X]
        A3[Services] --> D3[(Databases)]
    end
```

What it buys:

- **Bounded blast radius**: A bad deploy, a poison message, a database failure, or an overload affects one cell's tenants, not all of them
- **Safe rollouts**: Deploy to one cell, watch it, then roll out cell by cell. A bad release is caught while it affects a small fraction of tenants
- **Predictable scaling**: Each cell has a known, tested maximum size. Growth means adding cells, not making one system ever larger
- **Placement flexibility**: A whale or a tenant with residency requirements gets its own cell, or a cell in a specific region

What it costs:

- **The router is critical**: It must be simple, highly available, and as close to stateless as possible, because it is the one shared component
- **Cross-cell work is hard**: Anything that spans tenants (global search, platform analytics, admin tools) has to aggregate across cells
- **More moving parts**: Many copies of every component to deploy, monitor, and keep on the same version
- **Moving tenants between cells**: Needs the same live migration machinery as moving between shards

Large cloud providers use cell-based architecture for their own services, precisely because limiting how many customers a single failure can affect matters more at their scale than the cost of running many copies.

## Operations

Multi-tenancy changes day-to-day operations as much as the architecture.

- **Per-tenant observability**: Tag metrics, logs, and traces with the tenant ID, so "is it just one customer?" is answerable in seconds. Watch label cardinality, since a metric label with thousands of tenants is expensive
- **Cost attribution**: Measure resource use per tenant to price plans correctly and to find tenants that cost more than they pay
- **Backups and restore**: In a pooled database, restoring one tenant's data after their mistake means extracting rows from a full backup. Plan for it before the first support ticket asks
- **Deletion and offboarding**: Deleting a tenant must remove every row in every store, including caches, search indexes, object storage, and analytics copies. Right-to-erasure requests make this a compliance requirement, not a cleanup task
- **Data residency**: Some tenants must have their data stored in a specific region. Region-specific cells or silos are the usual answer
- **Migrations at scale**: With schema or database per tenant, a migration runs thousands of times. It needs tooling that runs in batches, tracks progress per tenant, and tolerates tenants being on different versions for a while

## Design guidelines

- Choose the isolation model per layer and per customer segment, not once for the whole product
- Default to the pool model with strict, structural tenant scoping (`tenant_id` everywhere, a scoped data layer, RLS as a backstop)
- Silo the tenants that need it: large enterprises, regulated customers, and tenants with residency requirements
- Resolve the tenant at the edge from authentication, and propagate it through every service, job, and log line
- Put per-tenant limits on everything shared: request rates, concurrency, queues, and storage
- Use a tenant directory for routing, so tenants can be moved between shards or cells without code changes
- Adopt cells once a single failure affecting every customer becomes unacceptable

## Common anti-patterns

- **Tenant filtering by convention**: Relying on every developer to add `WHERE tenant_id = ?` by hand. One missed filter is a data leak
- **Trusting the client's tenant ID**: Taking the tenant from a request parameter instead of from the authenticated identity
- **One global queue for background work**: Lets one tenant's backlog starve everyone else
- **Hashing whales like everyone else**: Assumes tenants are similar in size, which they never are
- **Silo by default**: Gives every small tenant a dedicated stack, so costs and operational load grow linearly with signups
- **Forgetting the async path**: Tenant context is enforced on API requests but not in jobs, consumers, and scheduled tasks

## Interview talking points

- Name the isolation model explicitly (silo, pool, or bridge) and say which layers are shared. Most real answers are a mix: pool for most tenants, silo for the largest or most regulated
- In a pooled database, put `tenant_id` on every row and first in every index, enforce scoping in the data layer, and mention row-level security as a backstop
- Resolve the tenant once from authentication, never from client input, and carry it through async jobs
- Bring up noisy neighbors unprompted: per-tenant rate limits, concurrency caps, and fair queuing
- Shard by tenant, use a tenant directory for placement, and handle whales deliberately
- For large platforms, propose cells to bound the blast radius of failures and deployments, and call out the router as the component that must stay simple
- Do not forget offboarding, data residency, and per-tenant cost attribution
