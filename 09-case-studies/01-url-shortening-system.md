---
title: "URL shortening system"
concepts:
  - short-code-generation
  - base62-encoding
  - redirect-semantics
  - read-heavy-caching
  - key-value-partitioning
  - link-expiration
related:
  - 00-interview-playbook/01-interview-template.md
  - 04-distributed-systems/08-unique-id-generation.md
  - 02-scalability-and-reliability/03-caching.md
  - 04-distributed-systems/03-database-partitioning.md
---

# URL shortening system

Design a URL shortener like TinyURL or bit.ly: a service that turns a long URL into a short code, and redirects anyone who opens the short code to the long URL.

It looks trivial, which is why it is a popular interview question. The interesting parts are generating short codes that are unique and hard to guess without a coordination bottleneck, and serving a very read-heavy redirect path fast and reliably.

This walkthrough follows the steps of the [interview template](../00-interview-playbook/01-interview-template.md), with the same numbers the template uses for its running example.

## 1. Requirements (about 5 minutes)

### Functional requirements

- Users should be able to submit a long URL and get back a short URL
- Users should be able to open a short URL and be redirected to the long URL
- Users should be able to choose a custom alias instead of a generated code (optional)
- Users should be able to set an expiration time on a link (optional, with a default such as 5 years)

Out of scope, said out loud so the interviewer can pull something back in:

- User accounts and link management dashboards
- Analytics beyond a simple click counter (covered as an extension in the deep dives)
- Billing, paid plans, custom domains, and link previews

### Non-functional requirements

- The system should redirect in under 100 ms at p99
- The system should favor availability over consistency for redirects. A new link becoming visible a few seconds late is acceptable, a redirect outage is not
- The system should handle about 100 million new links a day and about 100 times as many redirects
- Short codes should be unique and not guessable in sequence
- Links should be durable for their whole lifetime. Losing a mapping breaks every place the short URL was shared

### Capacity estimation

Most of the arithmetic does not change the design, so only two calculations are worth doing: how long the code must be, and roughly how much storage the mappings need.

**Code length.** Links live for up to 5 years:

```plaintext
links over 5 years    100M per day x 365 x 5          = ~183 billion codes

base62 code length    62^6 = ~57 billion              too small
                      62^7 = ~3.5 trillion            enough, about 5% of the space used
                      62^8 = ~218 trillion            about 0.08% of the space used
```

Seven characters is the shortest length that fits. With 5% of the space in use, a random guess hits a live link about once in 20 tries. If guessing must be much harder, an eighth character makes live codes very sparse at the cost of one more character in every URL.

**Storage and traffic.**

```plaintext
creates      100M per day / 86,400 s              = ~1,200 writes/s, ~3,500 at a 3x peak
redirects    100 x creates                        = ~120,000 reads/s, ~350,000 at peak

per link     code, long URL, timestamps, owner    = ~500 bytes
per day      100M x 500 bytes                     = ~50 GB
5 years      50 GB x 365 x 5                      = ~90 TB, before replication
```

Those two results drive the design: 350,000 redirects a second means the redirect path has to be served mostly from memory, and 90 TB means the mapping store has to be partitioned.

## 2. Core entities (about 2 minutes)

- **Link**: short code, long URL, creation time, expiration time, and optionally the creator
- **User**: only if accounts come back into scope

## 3. API or system interface (about 5 minutes)

```plaintext
POST /v1/links
Idempotency-Key: 7f9c2b...
body:    { "longUrl": "https://example.com/very/long/path",
           "alias": "spring-sale",               (optional)
           "expiresAt": "2031-01-01T00:00:00Z" } (optional)

201 Created   { "shortUrl": "https://sho.rt/aB3x9Z7", "expiresAt": "..." }
400           invalid URL or alias
409           alias already taken
429           rate limit exceeded

GET /{shortCode}

302 Found     Location: https://example.com/very/long/path
404           code does not exist
410 Gone      link has expired
```

Decisions worth stating:

- **Idempotency key on create.** A client that times out and retries must not create a second link. The server stores the key with the result and replays it. See [REST API](../01-communication/06-rest-api.md)
- **302, not 301.** A `301 Moved Permanently` lets browsers cache the redirect and never ask the service again. That is cheaper, but the service can no longer count clicks, expire the link, or change its target. A `302 Found` keeps every click passing through the service, and sending it with `Cache-Control: no-store` stops browsers and proxies from caching it anyway. Pick `301` only if none of those matter
- **410 for expired links.** It tells clients and crawlers the link is gone for good, which is different from a code that never existed
- **Identity from the auth token**, if accounts are in scope, never from a user ID in the body

## 4. Data flow (optional, about 5 minutes)

Skipped. A URL shortener is a request-response system with no multi-stage processing pipeline.

## 5. High-level design (10 to 15 minutes)

Build it one endpoint at a time.

**Create a link.** The service validates the URL, generates a short code, and inserts the mapping. The insert is conditional ("only if this code does not exist"), so a collision or a taken alias fails cleanly instead of overwriting another link.

```plaintext
client --POST /v1/links--> [ Link service ] --conditional insert--> [ Links DB ]
                                                                     short_code (PK)
                                                                     long_url
                                                                     created_at
                                                                     expires_at
```

**Redirect.** The service looks up the code, checks the expiration, and returns a `302`.

```plaintext
client --GET /aB3x9Z7--> [ Link service ] --get by short_code--> [ Links DB ]
                                |
                                +--> 302 Location: long_url   (or 404, or 410 if expired)
```

This version works end to end. It cannot yet serve 350,000 redirects a second or store 90 TB, which is what the deep dives fix. The design they lead to:

```mermaid
graph LR
    C[Client] --> LB[Load balancer and rate limiter]
    LB --> W[Create service]
    LB --> R[Redirect service]
    W --> K[Code generator]
    W --> DB[(Links store, partitioned by short_code)]
    R --> RC[(Redirect cache)]
    RC -.miss.-> DB
    R -.click event.-> Q[Event log]
    Q --> A[Click aggregator]
```

Creates and redirects are split into separate services because their load differs by two orders of magnitude and they scale independently.

## 6. Deep dives (about 10 minutes)

### Generating short codes

The core problem is producing about 1,200 unique, hard-to-guess 7-character codes a second (3,500 at peak) across many servers, without a single coordinator on every request. The general approaches are covered in [unique ID generation](../04-distributed-systems/08-unique-id-generation.md). Applied to short codes:

| Approach           | How it works                                                        | Unique without a check                       | Guessable                             | Coordination                   |
| ------------------ | ------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------- | ------------------------------ |
| Hash and truncate  | SHA-256 of the long URL, base62-encode, keep the first 7 characters | No, collisions need a check and retry        | No                                    | None                           |
| Random code        | 7 random base62 characters, conditional insert, retry on collision  | No, about a 5% retry rate at 5 years of data | No                                    | None                           |
| Counter in ranges  | Each server leases a range of IDs, encodes each in base62           | Yes                                          | Yes, unless the ID is scrambled first | Once per range                 |
| Pre-generated pool | A background job generates unused codes, servers claim them         | Yes                                          | No                                    | Every claim, or once per batch |

Notes on each:

- **Hash and truncate** gives the same code for the same URL, which deduplicates repeated submissions. That is wrong when two users shorten the same URL with different expirations, so the input usually includes something extra (the user or a nonce). Truncating 256 bits to 7 characters throws away collision resistance, so the conditional insert is still required
- **Random codes** are the simplest correct answer. The retry rate rises as the space fills (about 5% by year 5 with 7 characters), which is fine. The conditional insert does the uniqueness work
- **Counter in ranges** removes collisions entirely. A coordinator (ZooKeeper, etcd, or a database row) hands each server a block such as one million IDs, and the server counts through it locally.
- **The catch with counters** is that base62 of a counter is sequential and enumerable, which violates the "not guessable" requirement. Passing the counter through a keyed, reversible permutation (a small block cipher over the ID space) before encoding fixes that while keeping uniqueness
- **A pre-generated pool** moves generation off the request path. The hard part is the claim: two servers must never take the same code. Claiming in batches (a server atomically moves 1,000 codes from "free" to "assigned to server 7") keeps the claim off the per-request path

```plaintext
base62 alphabet:  0-9, a-z, A-Z   (62 characters, all URL-safe)

id 125  ->  125 = 2 x 62 + 1  ->  digits [2, 1]  ->  "21"
```

A reasonable interview answer: random codes with a conditional insert for simplicity, or counter ranges with a scrambling step when collision retries are not acceptable. Custom aliases go through the same conditional insert and return `409` when taken. Reserve words such as `api` and `admin` so an alias cannot shadow a route.

### Serving 350,000 redirects a second

Redirects are reads of an immutable mapping with a heavily skewed distribution: a small share of links (a viral post, a campaign) takes most of the clicks. That is the ideal case for caching. See [caching](../02-scalability-and-reliability/03-caching.md).

- **Redirect cache**: A Redis or Memcached tier keyed by short code, read with cache-aside. Mappings never change, so the only invalidation events are deletion and expiration
- **Sizing**: An entry is about 200 bytes (code, URL, expiry). If the hottest 500 million links take most of the traffic, that is about 100 GB, a handful of cache nodes. Measure the hit rate and grow until the curve flattens
- **Cache TTL**: Never longer than the link's own remaining lifetime, so an expired link is never served from cache
- **Negative caching**: Cache "not found" briefly, so scans of random codes do not all fall through to the database
- **Edge caching**: A CDN can cache the redirect response itself for very hot links, cutting latency for global users. It conflicts with counting every click and with fast deletion, so cache at the edge only with a short TTL. See [CDN](../02-scalability-and-reliability/06-cdn.md)

With a 95% hit rate, the database sees about 17,500 reads a second at peak, which a partitioned store handles comfortably.

### Storing 90 TB of mappings

The access pattern is a pure key-value lookup by short code: no joins, no range scans, no cross-link transactions. That fits a key-value store such as DynamoDB or Cassandra, or a sharded relational database. See [DynamoDB](../08-deep-dives/02-dynamodb.md).

- **Partition by short code** with hash partitioning, so traffic spreads evenly. Random and scrambled codes are already uniformly distributed. See [database partitioning](../04-distributed-systems/03-database-partitioning.md)
- **No hot partition from new links**: Because codes are random rather than time-ordered, today's links do not all land on one partition
- **Primary key is the short code**: A lookup is a single-partition read. A secondary index on `expires_at` is only needed for the cleanup job, and many stores replace it with native TTL

### Availability and replication

- **Replicate each partition** across availability zones (three replicas is typical). See [database replication](../04-distributed-systems/02-database-replication.md)
- **Redirects read from any replica.** The requirement accepts a few seconds of staleness, so redirects do not need the leader or a quorum
- **The creator should see their own link**: The create response already contains the short URL. If the creator clicks it immediately and a replica has not caught up, fall back to the primary on a miss before returning `404`
- **Multiple regions**: Replicate the mapping table to every region for local redirects, and generate codes from per-region ID ranges so two regions never mint the same code. See [multi-region replication](../04-distributed-systems/04-multi-region-replication.md)

### Expiration and deletion

- **Check on read**: The redirect path compares `expires_at` with the current time and returns `410`. This alone guarantees correctness, whatever the cleanup job is doing
- **Clean up lazily**: Use the store's native TTL (DynamoDB and Cassandra both support it), or a background job that deletes expired rows in batches. Cleanup only reclaims space
- **Deletion must reach every copy**: Delete the database row, then delete the cache key, and purge the CDN if the redirect is cached at the edge
- **Do not reuse codes** soon after expiry. A recycled code sends old shared links to a new destination

### Abuse protection

- **Rate limit creates** per IP, user, or API key, so one client cannot burn through the code space or flood the store. See [rate limiting](../02-scalability-and-reliability/07-rate-limiting.md)
- **Check destinations** against malware and phishing lists before creating a link, and re-check periodically, since a shortener hides where a link really goes
- **Resist enumeration**: Random or scrambled codes, sparse enough that guessing is slow, plus rate limits on `404` responses from the same client

### Extension: counting clicks

If the interviewer adds a click counter, keep it off the redirect's critical path. The redirect service returns the `302` immediately and emits a click event (code, timestamp, referrer, country) to a log such as Kafka.

A stream processor aggregates counts per code per minute and writes them to a counter store or an analytics database. See [stream processing](../05-messaging-and-processing/05-stream-processing.md) and [data warehouses and OLAP](../05-messaging-and-processing/06-data-warehouses-and-olap.md).

Counts lag by seconds, which is fine for a dashboard. This is also the second reason to prefer `302`: with a `301`, repeat clicks never reach the service and cannot be counted.

## Key takeaways

- The two calculations that matter: 7 base62 characters fit 5 years of links, and 350,000 redirects a second must come from a cache
- Code generation is the core trade-off: random codes with a conditional insert, counter ranges with a scrambling step, or a pre-generated pool with batched claims. Plain base62 of a counter is guessable
- Uniqueness comes from a conditional insert, not from hoping a hash does not collide
- Use `302` so clicks stay countable and links stay expirable, and `410` for expired links
- The data is a key-value lookup by short code: partition by code, replicate across zones, read from replicas
- Expiration is enforced on read, and cleanup only reclaims space
- Click counting goes through an event log, never on the redirect path

## Reference materials

- [Hello Interview - Design a URL shortener like Bit.ly](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly)
- [Design a URL Shortener (Bitly) - System Design Interview](https://www.youtube.com/watch?v=qSJAvd5Mgio)
- [Beginner System Design Interview: Design Bitly](https://www.youtube.com/watch?v=iUU4O1sWtJA)
