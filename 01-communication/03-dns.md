---
title: "DNS"
concepts:
  - dns-resolution
  - ttl-and-caching
  - dns-traffic-steering
  - anycast
  - dns-service-discovery
related:
  - 01-communication/02-networking-fundamentals.md
  - 02-scalability-and-reliability/08-cdn.md
  - 02-scalability-and-reliability/07-load-balancing.md
  - 04-distributed-systems/04-multi-region-replication.md
---

# DNS

The Domain Name System turns a name (`api.example.com`) into the data needed to reach it, usually an IP address. It is a globally distributed, hierarchical, heavily cached key-value database, and it is the first hop of almost every request in every design.

That makes it more than plumbing. In a design discussion DNS is:

- **The first steering decision**: Which region, which PoP, which load balancer a user reaches is often decided before a single TCP packet is sent
- **A failover mechanism with a built-in delay**: Every answer is cached for its TTL, so changing an answer is never instant
- **A dependency**: If your names do not resolve, nothing behind them matters

The resolution step inside a full page load is covered in [networking fundamentals](./02-networking-fundamentals.md#step-1-dns-resolution). This note covers how DNS works, how it is used to steer traffic, and how it fails.

## The hierarchy

Names are read right to left. Each label is delegated by the zone above it, so no single server holds the whole namespace.

```plaintext
                         . (root)
                         13 named root server identities, hundreds of anycast instances
                         |
          +--------------+--------------+
          |              |              |
        com.           org.            io.        TLD servers: know which name servers
          |                                       are authoritative for each domain
     example.com.
          |                                       authoritative servers: hold the actual
    +-----+------+                                records for example.com and its subdomains
    |            |
  www         api
```

- **Root servers**: Know where every top-level domain's servers are. There are 13 root server identities, each served from many anycast locations
- **TLD servers**: Run by registries (`.com` by Verisign). They hold the `NS` records that delegate `example.com` to its authoritative servers
- **Authoritative servers**: Run by you or your DNS provider (Route 53, Cloudflare, NS1). They hold the real answers
- **Zone**: The part of the tree one set of authoritative servers is responsible for. `example.com` can delegate `eu.example.com` to a different provider with its own `NS` records

## Resolution

Two kinds of resolver do the work, and confusing them is the source of most DNS misconceptions.

- **Stub resolver**: The tiny client in the OS. It asks one question of one server and trusts the answer
- **Recursive resolver**: The ISP's, the corporate network's, or a public one (`8.8.8.8`, `1.1.1.1`). It walks the hierarchy on the stub's behalf and caches everything it learns

```mermaid
sequenceDiagram
    participant App as Application
    participant Stub as OS stub resolver
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as example.com authoritative

    App->>Stub: resolve api.example.com
    Stub->>R: api.example.com A?
    Note over R: cache miss
    R->>Root: api.example.com A?
    Root-->>R: referral: ask the .com servers
    R->>TLD: api.example.com A?
    TLD-->>R: referral: ask ns1.example-dns.net
    R->>Auth: api.example.com A?
    Auth-->>R: 203.0.113.10, TTL 60
    R-->>Stub: 203.0.113.10
    Stub-->>App: 203.0.113.10
```

The stub's query is **recursive** ("give me the final answer"). The resolver's queries are **iterative** ("give me the answer or tell me who to ask next"). The root and TLD referrals are themselves cached for days, so in practice a resolver usually goes straight to the authoritative server, and most lookups never leave the resolver at all.

### Caching layers

An answer can come from any of these, and each layer honors the TTL independently:

```plaintext
application / runtime cache    (some runtimes and HTTP clients cache on their own terms)
        |
browser cache                  (short, typically capped at about a minute)
        |
OS stub resolver cache
        |
recursive resolver cache       (shared by every user of that resolver)
        |
authoritative server           (only reached on a miss everywhere above)
```

The practical consequence: when you change a record, different users see the new answer at different times, bounded by the TTL **only if every layer behaves**.

## Record types

| Type           | Maps a name to                                          | Where it shows up in a design                                    |
| -------------- | ------------------------------------------------------- | ---------------------------------------------------------------- |
| `A` / `AAAA`   | An IPv4 / IPv6 address                                  | The answer most lookups end at                                   |
| `CNAME`        | Another name (an alias)                                 | Pointing `www` at a CDN or load balancer hostname                |
| `NS`           | The authoritative name servers for a zone               | Delegation, moving DNS providers, splitting subdomains           |
| `SOA`          | Zone metadata, including the negative-caching TTL       | Rarely touched, but it controls how long "does not exist" sticks |
| `MX`           | Mail servers, with priority                             | Email delivery                                                   |
| `TXT`          | Arbitrary text                                          | Domain ownership verification, SPF/DKIM/DMARC                    |
| `SRV`          | Host, port, priority, and weight for a service          | Service discovery (Consul, Kubernetes, SIP, XMPP)                |
| `CAA`          | Which certificate authorities may issue for the domain  | Limiting who can mint TLS certificates for you                   |
| `HTTPS`/`SVCB` | Connection hints: ALPN protocols, alternative endpoints | Advertising HTTP/3 before the first connection                   |

Two details come up often:

- **No `CNAME` at the zone apex.** `example.com` itself must carry `SOA` and `NS` records, and a `CNAME` cannot coexist with other records. Providers work around this with `ALIAS`/`ANAME` records or "CNAME flattening", which resolve the target server-side and return plain `A` records
- **A `CNAME` chain costs lookups.** `www.example.com -> example.cdn.net -> edge-17.cdn.net` is three names to resolve unless the resolver returns the chain in one response, which most do

## TTL and caching

The TTL on each record is the knob that trades **change agility** against **resolution latency and load**.

- **30-60 seconds**: For records you may need to repoint quickly, such as failover targets. You pay with more cache misses, more queries to your provider, and more resolution latency
- **5-60 minutes**: For typical stable service records. A repoint takes about that long to reach most users
- **Hours to days**: For `NS` records and records that effectively never change. A mistake is cached for just as long

Things that make real propagation slower than the TTL suggests:

- **Long-lived connections do not re-resolve.** A connection pool, a WebSocket, or an HTTP/2 connection opened before the change keeps talking to the old IP until it is closed. DNS failover only moves *new* connections
- **Runtimes that cache on their own terms.** Some language runtimes and clients cache lookups beyond the TTL, historically including the JVM under certain security settings. Check the client, not just the record
- **Resolvers that clamp TTLs.** Some resolvers enforce a minimum TTL, so a 5-second TTL may be cached for 30 or more
- **Negative caching.** An `NXDOMAIN` ("no such name") is cached too, for the duration set in the zone's `SOA`. Querying a record before you create it can make it "not exist" for some users for that long

**Planned migrations**: lower the TTL a full old-TTL period before the change, make the change, verify, then raise the TTL again.

```plaintext
t0            t0 + old TTL            t1 (change)          t1 + new TTL
|-- lower TTL --|-- caches now hold --|-- repoint record --|-- nearly everyone
   to 60s          the short TTL                              on the new IP
```

## Steering traffic with DNS

An authoritative server does not have to give everyone the same answer. That makes DNS the cheapest global load balancer there is. The common routing policies:

- **Round-robin**: Returns several `A` records and rotates their order. It is crude spreading across a few servers
- **Weighted**: Returns each target in proportion to a configured weight. Used for canary releases, blue-green cutovers, and gradual migrations
- **Geolocation (GeoDNS)**: Picks a target by the requester's country or region. Used for data residency and pinning users to a region
- **Latency-based**: Picks the region with the lowest measured latency from the requester. Used for multi-region active-active setups
- **Failover**: Returns the primary while its health check passes, and the secondary otherwise. Used for active-passive disaster recovery

Limitations that every one of these shares:

- **The server sees the resolver, not the user.** Geo and latency decisions are made on the recursive resolver's IP. A user in Madrid on a resolver in Frankfurt is routed as if they were in Frankfurt. The EDNS Client Subnet extension passes a truncated client subnet to fix this, but not every resolver sends it
- **Health awareness is only as fast as the TTL.** A failover policy can withdraw a dead target from new answers within seconds, but caches keep handing out the old answer until it expires
- **Round-robin is not load balancing.** Clients cache one answer and stick to it, some always pick the first record, and there are no health checks. Put real load balancers behind the names and use DNS to choose between them

For how this fits with global and regional load balancing, see [load balancing](../02-scalability-and-reliability/07-load-balancing.md). For its role in region failover and RTO, see [multi-region replication](../04-distributed-systems/04-multi-region-replication.md).

## Anycast

Anycast is a routing technique, not a DNS feature, but the two are constantly compared because they solve the same problem: get each user to a nearby location.

With anycast, the **same IP address** is announced over BGP from many locations, and the internet's routing delivers each packet to the nearest announcement (nearest in network terms, not miles).

```mermaid
graph TD
    U1[User in Paris] -->|BGP picks closest| P1[PoP Paris<br/>announces 198.51.100.1]
    U2[User in Tokyo] -->|BGP picks closest| P2[PoP Tokyo<br/>announces 198.51.100.1]
    U3[User in Dallas] -->|BGP picks closest| P3[PoP Dallas<br/>announces 198.51.100.1]
```

| Aspect           | GeoDNS                                        | Anycast                                                       |
| ---------------- | --------------------------------------------- | ------------------------------------------------------------- |
| Who decides      | Your authoritative DNS server                 | Internet routing (BGP)                                        |
| Failover speed   | Bounded by DNS TTLs and client caching        | Seconds: withdraw the route and traffic shifts                |
| Control          | Fine-grained: per country, weight, health     | Coarse: you influence routing but do not dictate it           |
| Steering signal  | Resolver location (or client subnet)          | The user's actual network path                                |
| Long connections | Unaffected by routing changes                 | A route change mid-connection can land packets on another PoP |
| Who uses it      | Cloud DNS routing policies, multi-region apps | Root servers, public resolvers, CDNs, DDoS scrubbing          |

Anycast suits short, stateless exchanges (DNS queries themselves) and edges that terminate connections close to the user. Large CDNs combine both: anycast to reach the edge, GeoDNS or latency maps to steer between edge clusters. See [CDN](../02-scalability-and-reliability/08-cdn.md#getting-users-to-an-edge).

## DNS as a dependency

Every name you serve depends on your authoritative DNS, and every service you call depends on your resolvers. Both fail.

- **Authoritative outage**: In October 2016 a DDoS against the DNS provider Dyn made many large sites unreachable for hours, although their own servers were healthy. The sites were fine, but their names were not
- **Resolver outage**: An internal resolver or a Kubernetes DNS pod under load turns into timeouts on every outbound call, which looks like every dependency failing at once

Mitigations:

- **Use more than one authoritative provider.** Publish the same zone on two providers and list both in the `NS` records. Resolvers try another name server when one fails
- **Do not make every TTL tiny.** Short TTLs make failover fast but also make an outage of your DNS provider visible within seconds. Keep short TTLs for the records that actually need to move
- **Serve stale.** Resolvers that support serving expired answers when the authoritative server is unreachable (RFC 8767) turn a provider outage into stale-but-working resolution
- **Cache locally inside the cluster.** A node-local DNS cache cuts resolver load and latency, and survives brief resolver hiccups

## Internal DNS and service discovery

The same mechanism serves internal names: `orders.prod.svc.cluster.local` in Kubernetes, `orders.service.consul` in Consul. It needs no client library, which is why it is the default first step for service discovery.

Its limits are the same caching and metadata limits as public DNS: a client that resolved before a deploy keeps a stale list, a record says nothing about readiness, and `SRV` records are the most metadata you get. When convergence time starts causing errors during deploys, move to client-side discovery or a service mesh. See [DNS-based discovery](../06-architecture-patterns/05-service-infrastructure-patterns.md#dns-based-discovery).

## Security

- **Spoofing and cache poisoning**: Classic DNS over UDP has no authentication, so an attacker who can guess the query ID and port can inject a forged answer into a resolver's cache. Randomized source ports made this far harder, and DNSSEC solves it properly
- **DNSSEC**: Signs records so a validating resolver can prove an answer came from the zone owner and was not altered. It provides **integrity, not privacy**: queries and answers are still visible
- **DNS over HTTPS / DNS over TLS**: Encrypt the stub-to-resolver hop, which provides **privacy from the network**, not integrity from the zone. The two are complementary
- **Registrar and account takeover**: The most damaging real attacks change the `NS` records at the registrar. Lock the domain and protect the registrar account like production credentials

## Interview talking points

- DNS is the first hop of every request. Say what it is doing in your design: steering to a region, to a CDN, or just naming a load balancer
- A DNS change is not instant. Name the TTL, and mention that open connections ignore it entirely
- DNS steering sees the resolver, not the user, and round-robin DNS is not load balancing
- Compare GeoDNS (control, slow failover) with anycast (fast failover, coarse control) when the question is global routing
- Treat DNS as a dependency with its own availability: two providers, sensible TTLs, serve-stale, local caching
- For internal discovery, DNS is the simplest start. Say when you would outgrow it

## Reference materials

- [RFC 1034 - Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 - Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2782 - A DNS RR for specifying the location of services (SRV)](https://www.rfc-editor.org/rfc/rfc2782)
- [RFC 7871 - Client Subnet in DNS Queries](https://www.rfc-editor.org/rfc/rfc7871)
- [RFC 8767 - Serving Stale Data to Improve DNS Resiliency](https://www.rfc-editor.org/rfc/rfc8767)
- [RFC 9460 - Service Binding and Parameter Specification via the DNS (SVCB and HTTPS)](https://www.rfc-editor.org/rfc/rfc9460)
- [Cloudflare Learning Center - What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
