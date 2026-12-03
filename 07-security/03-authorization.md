---
title: "Authorization"
concepts:
  - rbac-abac-rebac
  - relationship-based-access-control
  - enforcement-points
  - object-level-authorization
  - policy-engines
  - authorization-auditing
related:
  - 07-security/01-authentication.md
  - 07-security/02-oauth2.md
  - 07-security/04-api-security.md
  - 06-architecture-patterns/07-multi-tenancy.md
---

# Authorization

Authorization answers one question on every request: **can this principal perform this action on this resource, in this context?**

```plaintext
principal   alice (user 42, tenant acme, role editor)
action      update
resource    document 917 (owned by tenant acme, in folder 12)
context     10:32 UTC, from the corporate network, MFA used

decision    allow or deny, and why
```

It comes after [authentication](./01-authentication.md). Authentication establishes who the caller is. Authorization decides what that identity may do. Mixing them up is the root of many security bugs: a valid login is not permission to read every record.

The design questions in an interview are which model expresses the rules, where the checks run, and how to keep them fast, correct, and auditable as the product grows.

## Authorization models

### Access control lists (ACLs)

Each resource stores the list of principals allowed to act on it and how.

```plaintext
document 917
  alice   read, write
  bob     read
  group:finance  read
```

- **Good for**: File systems, shared documents, object storage buckets, anything where sharing is per item
- **Limits**: Answering "what can Alice access?" means scanning every resource. Changing access for a whole department means touching every ACL. Lists grow large on popular resources

### Role-based access control (RBAC)

Users get roles, and roles get permissions. Checks ask whether any of the user's roles grants the permission.

```plaintext
user alice  -->  role editor   -->  documents:read, documents:write
user bob    -->  role viewer   -->  documents:read
user carol  -->  role admin    -->  documents:*, users:*, billing:*
```

- **Good for**: Most business applications. Roles map to job functions, are easy to explain, and are easy to audit
- **Limits**: Roles cannot express conditions on the resource. "Editors may edit only their own team's documents" does not fit. Teams then create a role per combination (`editor-team-a-eu`, `editor-team-b-us`), which is called **role explosion**
- **Common extension**: Scope roles to a container, such as "editor in workspace 7", so one user can hold different roles in different workspaces or tenants

### Attribute-based access control (ABAC)

Rules are evaluated over attributes of the principal, the resource, the action, and the environment.

```plaintext
allow if
  principal.department == resource.department
  and action in [read, update]
  and environment.time between 08:00 and 20:00
  and principal.clearance >= resource.classification
```

- **Good for**: Fine-grained, contextual rules, regulated environments, and rules that depend on data such as region, classification, or ownership
- **Limits**: Policies are harder to read and test than a role table. Answering "who can access this record?" requires evaluating the rule against every user. Attribute data must be fresh and trustworthy, or the decision is wrong

### Relationship-based access control (ReBAC)

Permissions follow relationships between objects, stored as a graph.

```mermaid
graph LR
    A[user: alice] -->|editor| F[folder: 12]
    F -->|parent| D[document: 917]
    T[team: finance] -->|viewer| F
    B[user: bob] -->|member| T
```

Rules are written over the graph: an editor of a folder is an editor of every document in it, and a member of a team inherits the team's relations. So Alice can edit document 917, and Bob can view it, without either being listed on the document.

- **Good for**: Collaboration products (documents, drives, project tools), nested containers, sharing, and organizations with teams and groups
- **Reference design**: Google's Zanzibar, the system behind Drive, Calendar, and YouTube permissions. It stores relation tuples such as `document:917#parent@folder:12` and answers checks by walking the graph
- **Open-source implementations**: OpenFGA and SpiceDB follow the Zanzibar model
- **Limits**: Deep or wide graphs make checks slower. The tuple store becomes a critical, high-traffic dependency. Writes to the application must also write relationship tuples, which is a dual-write problem

A subtle correctness issue is the **new enemy problem**. If Alice removes Bob from a folder and then adds a secret document, a stale replica might still see Bob's old access when checking the new document. Zanzibar solves it with consistency tokens (called zookies) that make a check at least as fresh as a given content change.

### Comparing the models

| Model | Rules are based on             | Expressiveness | "Who can access X?"            | Typical fit                      |
| ----- | ------------------------------ | -------------- | ------------------------------ | -------------------------------- |
| ACL   | A list stored on each resource | Low            | Easy (read the list)           | Files, buckets, per-item sharing |
| RBAC  | Roles assigned to users        | Medium         | Easy for role, hard per object | Business apps, admin consoles    |
| ABAC  | Attributes and conditions      | High           | Hard (evaluate per user)       | Regulated data, contextual rules |
| ReBAC | Relationships in a graph       | High           | Possible with graph queries    | Collaboration, nested sharing    |

Real systems combine them. A common shape is RBAC for coarse capabilities (who can see the billing page), ReBAC or ownership for object access (which documents), and a few ABAC conditions for context (only from an approved region).

## Where to enforce

Authorization runs at more than one layer, and each layer can only check what it can see.

```mermaid
graph TD
    C[Client] --> G[API gateway]
    G -->|authenticated, token valid, scope orders:read| S[Order service]
    S -->|is order 123 owned by this user's tenant?| D[(Order database)]
    UI[UI] -.->|hides buttons only, never trusted| C
```

- **UI**: Hides actions the user cannot take. This is a usability feature, not security. Anyone can call the API directly
- **Gateway**: Coarse checks that need no business data. Is the token valid? Does it carry the scope for this route? Is this client allowed to call this API at all? See [service infrastructure patterns](../06-architecture-patterns/05-service-infrastructure-patterns.md#api-gateway)
- **Service**: Fine-grained checks against the actual resource. Only the service that owns orders knows who owns order 123, which tenant it belongs to, and what state it is in
- **Database**: A backstop, such as row-level security that filters every query by tenant

The gateway cannot do object-level checks because it does not have the data. Pushing order ownership into the gateway would mean duplicating the order store there, or calling the order service from the gateway, which just moves the check back to where it belongs.

## Object-level authorization

The most common serious API vulnerability is **broken object level authorization (BOLA)**, also called insecure direct object reference (IDOR). It is the top item on the OWASP API Security Top 10.

```plaintext
GET /orders/123      Authorization: Bearer <alice's valid token>

vulnerable   token is valid, so return order 123
             (order 123 belongs to Bob, and Alice just read it)

correct      token is valid, AND order 123 belongs to Alice's account
             otherwise 404 (or 403)
```

The bug is checking that the caller is logged in, and forgetting to check that the caller is allowed to touch this specific object. Sequential IDs make it trivial to exploit, but random IDs only hide it. They do not fix it.

The robust fix is to scope every query by the owner or tenant instead of fetching by ID and checking afterwards:

```sql
-- fetch by ID alone, then remember to check ownership: easy to forget
SELECT * FROM orders WHERE id = 123;

-- scope the query itself: a missing row means "not yours"
SELECT * FROM orders WHERE id = 123 AND account_id = :caller_account_id;
```

Put that scoping in the data access layer so individual handlers cannot forget it, and add database-level enforcement as a backstop in multi-tenant systems. See [multi-tenancy](../06-architecture-patterns/07-multi-tenancy.md).

Return `404` rather than `403` when the caller should not even learn that the object exists.

## OAuth scopes are not permissions

[OAuth 2.0](./02-oauth2.md) scopes limit what a **client application** may do on the user's behalf, such as `orders:read`. They answer "did the user let this app read orders?", not "may this user read order 123?".

```plaintext
effective access  =  what the user is allowed to do
                     intersected with
                     what the user delegated to this client (scopes)
```

A token with `orders:read` still needs the per-resource ownership check. Scopes narrow access. They never grant access the user does not have.

## Policy engines

As rules grow, hardcoding them across services makes them inconsistent and impossible to audit. A **policy engine** decouples the decision from the code.

```plaintext
service code                         policy engine
------------                         -------------
allowed = authz.check(               evaluates policy against
  principal = alice,                 principal, action, resource,
  action    = "update",              and context attributes
  resource  = "document:917")   -->  returns allow or deny, with reasons
if not allowed: return 403
```

- **OPA (Open Policy Agent)** with the Rego language: General purpose, used for API authorization, Kubernetes admission, and infrastructure policies
- **AWS Cedar**: A policy language designed for application authorization, with a focus on being analyzable
- **Zanzibar-style services** (OpenFGA, SpiceDB): Specialized for relationship checks

Where the engine runs is the main architecture decision:

- **Central policy decision point (a separate service)**: One place to update and audit. Every check is a network call, so it adds latency and becomes a dependency whose outage blocks every request
- **Local evaluation (a library or a sidecar next to each service)**: Fast and available, with policies and data pushed to each node. The cost is distributing policy updates and the data the rules need, and accepting brief staleness

A common answer is local evaluation for latency-sensitive checks, with central management of the policies themselves. Whichever you choose, decide explicitly whether a failed check **fails closed** (deny) or open. For authorization, fail closed is the safe default.

## Performance

Authorization runs on every request, so it is on the hot path.

- **Cache decisions** for a short time, keyed by principal, action, and resource. Keep the time short, because a cached allow outlives a revoked permission
- **Precompute permission sets** for common checks, such as the list of workspace IDs a user can access, stored with the session or token, or in a fast store
- **Filter in the query, not after**: For list endpoints, push the authorization filter into the database query rather than fetching 1,000 rows and discarding most of them
- **Bound graph depth** in ReBAC. Deeply nested groups make each check walk many edges. Flatten common paths or cap nesting

The trade-off is always freshness against latency. A user removed from a project should lose access within a bounded, stated time.

## Auditing

Log every authorization decision that matters, and every denial:

- Who (principal and how they authenticated)
- What (action)
- Which resource
- The decision, and the rule or role that produced it
- When, and from where (request ID, IP, client)

Audit logs answer "who accessed this customer's data?" during an incident, satisfy compliance requirements, and show which rules are never used. Store them append-only, separately from application logs, with access to the logs themselves restricted. See [observability](../02-scalability-and-reliability/12-observability.md).

## Common pitfalls

- **Authorization only in the UI**: Hidden buttons do not stop direct API calls
- **Default allow**: A new endpoint with no rule should be denied, not open
- **Role names checked in code everywhere**: `if user.role == "admin"` scattered across handlers makes rules impossible to change or audit. Check permissions, not role names, through one function
- **Fetch then forget**: Loading an object by ID and never checking ownership (BOLA)
- **Forgetting background jobs and async consumers**: A job acting on behalf of a user must carry and check that user's identity and tenant, not run with superuser rights
- **Trusting client-supplied attributes**: A tenant ID or role taken from the request body instead of the verified token
- **Stale permissions**: Long-lived tokens or caches that keep granting access after a role is removed
- **Admin backdoors without audit**: Support tools that bypass checks and leave no trace

## Design guidelines

- Pick the model from the product: RBAC for most business apps, ReBAC when sharing and nesting are core, ABAC conditions where context matters
- Enforce coarse checks at the gateway and object-level checks in the owning service, every time
- Scope data access queries by owner or tenant in a shared layer, with database enforcement as a backstop
- Centralize policy logic behind one check function or engine, and fail closed
- Make revocation timely: short-lived tokens, short decision caches, and a stated maximum delay
- Audit decisions and denials

## Interview talking points

- Separate authentication (who) from authorization (what), and say that a valid token is not permission to access every object
- Name the model and why: RBAC by default, ReBAC (Zanzibar style) for document sharing, ABAC for contextual rules, usually combined
- Put coarse checks at the gateway and object-level checks in the service that owns the data. The gateway cannot know who owns order 123
- Call out BOLA/IDOR as the most common API vulnerability, and fix it by scoping queries by owner or tenant
- Scopes limit what a client may do. They do not replace per-resource permission checks
- Discuss policy engines (OPA, Cedar), local vs central evaluation, and fail closed
- Mention caching with bounded staleness, and audit logging for every decision

## Reference materials

- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OpenFGA documentation](https://openfga.dev/docs)
