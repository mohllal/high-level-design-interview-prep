---
title: "CDN"
concepts:
  - edge-caching
  - push-vs-pull-caching
  - cache-control-headers
  - cache-keys-and-invalidation
  - origin-shielding
  - signed-urls
related:
  - 02-scalability-and-reliability/03-caching.md
  - 02-scalability-and-reliability/04-proxies.md
  - 02-scalability-and-reliability/05-load-balancing.md
  - 01-communication/03-dns.md
---

# CDN

A CDN (content delivery network) is a geographically distributed network of caches and [reverse proxies](./04-proxies.md) that serve content from a point of presence (PoP) close to the user.

It exists to cut user-facing latency, absorb traffic that would otherwise hit the origin, and survive spikes that a single region cannot. Everything a single reverse proxy does (TLS termination, routing, caching, filtering), a CDN does too. The new ingredient is that it does it in hundreds of places at once.

## Why CDNs exist

Three constraints show up in almost every global product:

- **Physics**: A cross-continent round trip is [roughly 100-200 ms](../00-interview-playbook/02-back-of-the-envelope-calculations.md) before the origin does any work. Putting bytes in a nearby PoP removes most of that delay for cacheable content, and no amount of faster hardware at the origin substitutes for it.
- **Origin capacity**: A popular image, JS bundle, or video segment can be requested millions of times. Serving it once from origin and many times from edge is the difference between a viable architecture and a melted origin.
- **Blast radius**: DDoS, traffic spikes, and regional outages hit the edge first. A CDN is a large, shared front door with more bandwidth than a typical origin.

A CDN is a poor fit as the *only* scale story for highly personalized, write-heavy, or strongly consistent reads. Those still need origin design. The CDN helps with the cacheable and connection-heavy parts.

## Request flow

```mermaid
sequenceDiagram
    participant U as User
    participant DNS as DNS / Anycast
    participant E as Edge PoP
    participant O as Origin

    U->>DNS: Resolve www.example.com
    DNS-->>U: Nearest PoP address
    U->>E: GET /assets/app.8f3c.js
    alt Cache hit
        E-->>U: 200 from edge
    else Cache miss
        E->>O: Fetch (or revalidate)
        O-->>E: Response + cache headers
        E-->>U: 200 (stored for next request)
    end
```

1. DNS or anycast sends the client to a nearby PoP.
2. The edge looks up the object by **cache key** (usually scheme + host + path + selected headers/query).
3. **Hit**: serve from edge. **Miss**: fetch from origin (or from a shield PoP), store if headers allow, then respond.
4. Subsequent requests in that region skip the origin until TTL expires or the object is purged.

Even on a miss, the edge still helps. TLS is terminated nearby, connections to origin are reused, and HTTP/2 or HTTP/3 can multiplex many objects over one connection.

## Getting users to an edge

Step 1 above ("DNS or anycast sends the client to a nearby PoP") has two common implementations:

- **Anycast**: The same IP is announced from many PoPs, and BGP routes each client to the nearest announcement. Failover is fast with no DNS TTL to wait out, but routing is "BGP-near", not always "user-near".
- **GeoDNS**: DNS answers with a specific PoP address based on resolver location or latency measurements. Per-region steering and load shedding are easier, but a change propagates no faster than the record TTL.

Most providers combine both. The mechanics and trade-offs of each are covered in [DNS](../01-communication/03-dns.md). This is the same **user to region** decision described under [global load balancing](./05-load-balancing.md). The only difference is what happens next, since a CDN tries to answer at the edge rather than forward to a regional origin.

## Push vs pull

### Pull (origin fetch)

The CDN fetches from origin on the first miss and caches the result. It is simple (deploy to origin, set cache headers, done), and only popular objects occupy edge storage. The costs are a slow first request per PoP (a cold miss), and the risk that a sudden global miss stampedes the origin.

Pull is the default for websites, APIs, and most object storage frontends.

### Push (pre-position)

You upload content to the CDN (or to a storage bucket the CDN is built on) before users ask for it. The origin is then off the hottest path, and availability is predictable for known catalogs such as game patches and video libraries. It is operationally heavier, unused objects still cost storage, and updates require a republish rather than just an origin deploy.

Use push when the catalog is known and large, and an origin fetch would be too slow or too expensive.

## Cache policy

The origin (or the CDN config) decides *what* is cacheable and *for how long*. HTTP headers are the contract. `Cache-Control` is the one that matters, and the others refine who may store the response, how long, and how to revalidate it.

### Who may store it

- `public` means a shared cache (the CDN, a reverse proxy) is allowed to store the response and reuse it for other users. Without it, some intermediaries will refuse to cache anything that looks user-specific.
- `private` means only the end user's browser may cache it. The CDN must not store a copy. Use this for HTML or JSON that is tied to a session.

### How long it may be reused

- `max-age=N` is the TTL in seconds, counted from when the response was generated. During that window a cache may serve the object without asking the origin. Short TTLs mean fresher content and more origin load.
- `s-maxage=N` is the same idea, but **only for shared caches**. Browsers still follow `max-age`. That split is how you give the CDN a longer (or shorter) life than the browser. Hashed JS might be `max-age=31536000` everywhere, while HTML is `max-age=0, s-maxage=60` so users always revalidate and the edge still absorbs most origin traffic.
- `immutable` tells the browser the bytes will not change during `max-age`, so a refresh should not revalidate.

### When it must not be served from cache

- `no-store` means do not write the response to any cache, browser or CDN. Use it for secrets, banking payloads, and anything that must not land on disk.
- `no-cache` does **not** mean "do not cache." It means a cache may store the response but must revalidate with the origin before each reuse. You still save a full download on `304`, but you do not save the origin round trip.
- `must-revalidate` applies once the TTL has expired. The cache must check origin and must not serve the stale body. Contrast with stale serving below, which *allows* a stale body on purpose.

### Cheap revalidation

When a TTL expires, the cache does not have to refetch the whole object. If the origin sent `ETag` (a content hash) or `Last-Modified`, the cache repeats the request with `If-None-Match` or `If-Modified-Since`.

An unchanged origin replies `304 Not Modified` with no body. Bandwidth drops, but origin QPS does not, unless the CDN is the one revalidating on behalf of many browsers.

### `Vary` and the cache key

The default cache key is roughly scheme + host + path + selected query params. `Vary` adds request headers to that key.

- `Vary: Accept-Encoding` is the common, correct case, because gzip and brotli are different objects. `Vary: Accept` or `Vary: Accept-Language` is reasonable for content negotiation, at the cost of more variants and a lower hit ratio.
- `Vary: Cookie` or `Vary: Authorization` is usually a mistake at the CDN. It explodes cardinality (one entry per user) and, if misconfigured, can leak one user's response to another. Personalized content belongs behind `private` or `no-store`, not behind a huge `Vary` list.

### How you change a cached object

TTL is the baseline safety net. After it expires, the next request is a miss or a revalidation.

**Versioned URLs** (`app.8f3c.js`) are the reliable strategy for static assets. A new build is a new cache key, so you can set a long TTL and never purge. The HTML that *references* those URLs keeps a short TTL (or `no-cache`) so users pick up the new filenames quickly.

**Purge (invalidation)** deletes or marks an object stale across PoPs. Treat it as eventually consistent, because some PoPs update in seconds and others lag. Do not rely on purge as the only safety net for legal or security takedowns. Combine it with a short TTL or token expiry.

### Serving stale on purpose

- `stale-while-revalidate=N` lets the edge return the expired object immediately and refresh it in the background within `N` seconds. Users see old content for one request, and they do not wait on origin.
- `stale-if-error=N` lets the edge keep serving that expired object for up to `N` seconds if origin is down or erroring.

Both improve tail latency and availability, at the cost of a bounded window of old content.

### Directive quick reference

| Directive                  | What it does                                                          | Typical use                               |
| -------------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| `public`                   | A shared cache (CDN, proxy) may store it and reuse it for other users | Static assets, public API bodies          |
| `private`                  | Only the end user's browser may store it                              | Session-specific HTML or JSON             |
| `no-store`                 | No cache may write it anywhere                                        | Secrets, payment payloads                 |
| `no-cache`                 | May be stored, but must revalidate before every reuse                 | HTML that must always be current          |
| `max-age=N`                | Freshness lifetime in seconds, for every cache                        | Hashed assets (`max-age=31536000`)        |
| `s-maxage=N`               | Freshness lifetime for shared caches only                             | Short edge TTL on otherwise uncached HTML |
| `must-revalidate`          | Once stale, check origin and do not serve the old body                | Correctness-critical responses            |
| `immutable`                | Body will not change during `max-age`, so skip revalidation           | Content-hashed assets                     |
| `stale-while-revalidate=N` | Serve stale now, refresh in the background                            | Latency-sensitive pages                   |
| `stale-if-error=N`         | Keep serving stale while origin is failing                            | Availability during an incident           |

## Origin protection

A CDN that misses badly can *increase* origin load, because every PoP stampedes at once. Design the origin as if the CDN will fail open.

```mermaid
graph LR
    E1[PoP A] --> S[Origin shield]
    E2[PoP B] --> S
    E3[PoP C] --> S
    S --> O[Origin]
```

Patterns:

- **Origin shield**: One (or a few) regional caches talk to origin, and other PoPs fetch from the shield. This collapses duplicate misses.
- **Request coalescing**: One in-flight miss per object per PoP, while the others wait. It is the same idea as [cache stampede](./03-caching.md) protection.
- **Restrict origin**: Allowlist CDN egress IPs, or require a shared secret header, so clients cannot bypass the CDN.
- **Tiered TTLs**: HTML short, hashed assets long, so origin sees mostly HTML and API traffic.

Hit ratio is a multiplier on origin load, and the relationship is not linear in the direction people expect. At 20,000 read RPS reaching the edge:

```plaintext
hit ratio    misses reaching origin
95%          1,000 RPS
90%          2,000 RPS     a five-point drop doubles origin traffic
80%          4,000 RPS
```

That is why a cache-key change (a new query parameter, an over-broad `Vary`) is an origin capacity incident, not a performance nit. See [back-of-the-envelope calculations](../00-interview-playbook/02-back-of-the-envelope-calculations.md) for deriving the edge number in the first place.

Monitor **origin request rate** and **cache hit ratio**, not only edge traffic. A 99% hit ratio on bytes can still melt origin if the 1% are uncacheable, huge, or thundering.

## Dynamic content and private files

Not everything is a public image.

- **Uncacheable or personalized responses**: These can still terminate at the edge for TLS, WAF, [rate limits](./07-rate-limiting.md), and geo routing, then be proxied to origin.
- **Signed URLs or cookies**: Grant time-limited access to private objects (downloads, video) without putting the origin on the hot path. The edge checks the signature, and origin never sees most requests.
- **Edge compute** (workers, functions): Runs small logic at the PoP, such as A/B cookies, header rewrites, auth checks, and HTML assembly from fragments. Keep it tiny. Heavy work belongs at origin, and the edge is for latency-sensitive, stateless decisions.
- **APIs**: Cache GET responses only when the body is shareable (public catalog, config, featured lists). Authenticated, user-specific JSON is usually `private` or `no-store`. If you cache it, the cache key must include the authorization dimension, or you will leak data across users.

## Large files and video

Video and software downloads are why CDNs exist at terabit scale.

- Split media into **segments** (HLS/DASH). Each segment is a small, immutable, highly cacheable object.
- Support **range requests** so a miss does not refetch an entire multi-GB file.
- Prefetch the next segment at the edge when the player pipeline is sequential and predictable.

The architectural lesson is to turn a huge, sequential object into many small, independently cacheable objects with stable keys.

## Common pitfalls

- Caching authenticated or `Vary`-incorrect responses (a data leak)
- Query-string cache keys that explode cardinality (`?utm_...`) and destroy hit ratio
- Purging as the only deploy strategy for JS/CSS instead of hashed filenames
- Assuming purge is globally instantaneous
- Treating a CDN as high availability for writes, or for data the origin never stored durably

## Design guidelines

- Default static assets to a long TTL plus content-hashed URLs
- Keep HTML and API TTLs short unless the body is truly shareable
- Put an origin shield or coalescing in front of any origin that cannot absorb a global miss
- Lock the origin so clients cannot bypass the CDN
- Measure hit ratio, origin QPS, and purge lag as product metrics
- Decide staleness explicitly (`stale-while-revalidate` vs `must-revalidate`)

## Interview talking points

- A CDN is a **global reverse-proxy cache**. Hits cut latency and origin load, and misses still help through TLS termination and connection reuse.
- Name the **cache key, TTL, and invalidation** strategy (hashed assets vs purge).
- Call out **origin protection**: shield, coalescing, allowlisting.
- Separate **static and public** content from **personalized** content, and do not cache the latter at a shared edge.
- For video, talk about **segments and range requests**, not one giant file.

## Reference materials

- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
