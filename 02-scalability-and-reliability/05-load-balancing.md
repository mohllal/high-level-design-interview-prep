---
title: "Load balancing"
concepts:
  - load-balancing-algorithms
  - layer-4-vs-layer-7
  - health-checks
  - session-affinity
  - long-lived-connections
  - global-load-balancing
  - load-balancer-redundancy
related:
  - 02-scalability-and-reliability/02-scalability.md
  - 02-scalability-and-reliability/04-proxies.md
  - 02-scalability-and-reliability/06-cdn.md
  - 02-scalability-and-reliability/08-availability.md
  - 04-distributed-systems/01-hashing.md
---

# Load balancing

Load balancing distributes incoming requests across a pool of interchangeable servers so no single server becomes the bottleneck or the single point of failure.

Structurally, a Layer 7 load balancer *is* a [reverse proxy](./04-proxies.md). It sits in the same position in the path, terminates TLS the same way, and can inspect requests. The difference is emphasis. A reverse proxy is described by the cross-cutting concerns it owns, and a load balancer by how it chooses a backend. This document is about that choice.

**Core benefits:**

- Prevents any one server from being overloaded while others sit idle
- Improves availability, because a failed backend is detected and removed from rotation
- Makes [horizontal scaling](./02-scalability.md) usable, since adding a machine actually adds capacity
- Enables zero-downtime deploys by draining and rotating backends

## What load balancing requires from your services

Distribution only works if the backends are genuinely interchangeable. That means the service tier is **stateless**: no per-client data kept in process memory between requests, so any replica can serve any request. Sessions, in-progress uploads, and counters belong in a shared store.

If state cannot be externalized, you fall back to [session affinity](#session-affinity-sticky-sessions), which works but costs you even distribution. See [scalability](./02-scalability.md) for the broader scale-up vs scale-out trade-off that leads here.

## Load balancing algorithms

Algorithms fall into two families:

- **Static**: The mapping from request to server follows fixed rules decided in advance. Cheap, predictable, and blind to current conditions.
- **Dynamic**: The decision uses live signals such as connection counts, response times, or server metrics. More accurate, with more overhead.

### Static algorithms

**Round robin**

```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2
    participant S3 as Server 3

    LB->>S1: Request 1
    LB->>S2: Request 2
    LB->>S3: Request 3
    LB->>S1: Request 4 (cycle repeats)
```

Round robin hands requests to servers in turn. It is simple and predictable, and works well when servers are equal and requests cost about the same. It ignores capacity and current load, so a slow backend still receives its full share.

**Use case**: Equal-capacity servers, stateless applications, requests of similar cost.

**Weighted round robin**

Each server gets a weight based on its capacity, and more powerful servers receive proportionally more requests. That handles heterogeneous server sizes, but static weights do not adapt to real-time conditions, so a struggling large server keeps its large share.

**Use case**: Mixed instance types, or gradually shifting traffic to a new version.

**IP hash**

```mermaid
sequenceDiagram
    participant ClientA as Client A (IP: 192.168.1.10)
    participant ClientB as Client B (IP: 192.168.1.20)
    participant LB as Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2

    ClientA->>LB: Request (IP 192.168.1.10)
    LB->>S1: Hash(IP) -> Server 1

    ClientB->>LB: Request (IP 192.168.1.20)
    LB->>S2: Hash(IP) -> Server 2

    ClientA->>LB: Next Request (same IP)
    LB->>S1: Hash(IP) -> Server 1 (consistent mapping)
```

The client IP is hashed to pick a server, so the same client deterministically lands on the same server. That maintains affinity without the load balancer storing any session state.

The costs are uneven distribution when many clients sit behind one NAT or a few large ISPs, and remapping when the pool changes. A naive `hash(ip) % N` remaps almost every client when `N` changes. Use [consistent hashing](../04-distributed-systems/01-hashing.md) so a pool change only moves a `1/N` share.

**Use case**: Affinity to a local cache or session, and any case where "same key, same backend" improves hit ratio.

### Dynamic algorithms

**Least connections**

Each request goes to the server with the fewest active connections. It adapts to varying request processing times without configuration and naturally avoids servers stuck on slow requests. It requires per-server connection tracking, and a newly added (empty) server can be flooded until it catches up.

**Use case**: Long-lived connections, or endpoints whose cost varies widely per request.

**Least response time**

This combines active connection count with recently observed response time, so it steers away from degraded servers before they fail outright. It has more bookkeeping overhead, and it can oscillate if the measurement window is too short.

**Use case**: Latency-sensitive services with heterogeneous backend performance.

**Resource-based (adaptive)**

Servers report metrics such as CPU, memory, or a custom load score, and the load balancer routes on them. This gives the most accurate picture of real capacity and adapts to noisy neighbours and heterogeneous hardware. It also requires a metrics pipeline and tuning, and a stale or wrong metric misroutes everything.

**Use case**: Critical services on heterogeneous infrastructure where the cheaper signals are not good enough.

> **Tip:** "Power of two choices" is a common middle ground. Sample two servers at random and send the request to the less loaded one. It gets most of the benefit of least-connections with almost none of the global-state cost.

## Load balancer types

The same pool can be fronted by very different load balancers. Four independent axes matter.

### By decision layer

| Aspect               | Layer 4 (transport)                                 | Layer 7 (application)                                        |
| -------------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| Routes on            | Source and destination IP, port, protocol (TCP/UDP) | URL path, host header, cookies, other request metadata       |
| Sees the request?    | No, it forwards the connection without parsing it   | Yes, it parses HTTP and can rewrite it                       |
| Unit it balances     | Connections                                         | Individual requests                                          |
| Protocols            | Any TCP or UDP protocol                             | HTTP, HTTPS, gRPC                                            |
| Can retry a request? | No, it does not understand request boundaries       | Yes, an idempotent request can be retried on another backend |
| Extra capabilities   | None beyond forwarding                              | TLS termination, WAF, auth checks, rate limiting, canaries   |
| Cost                 | Very high throughput, very low added latency        | More CPU per request (parsing, buffering, TLS), more latency |

Layer 7 is what enables path-based routing, API version routing, canary and blue/green releases, and per-request observability. It can also apply [rate limiting](./07-rate-limiting.md) before a request reaches a backend.

### By deployment model

- **Hardware load balancers** (F5, Citrix NetScaler): Dedicated appliances with high throughput and TLS offload, but expensive, locked to a vendor, and capped at a capacity you must buy ahead of time
- **Software load balancers** (Nginx, HAProxy, Envoy): Cheap, configurable, and versioned with the rest of your infrastructure, but bounded by the host's capacity, and you own patching and operations
- **Cloud load balancers** (AWS ALB/NLB, Google Cloud Load Balancer): Fully managed and auto-scaling, integrated with the provider's health checks, certificates, and logging, at the cost of vendor lock-in, per-request pricing, and less control over edge cases

### By traffic visibility

**External (public) load balancers**

- Internet-facing entry point for web and mobile clients
- Usually handle TLS termination, DDoS protection, and DNS integration
- Expose only the required public endpoints, hiding backend node details

**Internal (private) load balancers**

- Route traffic inside private networks (service-to-service, or east-west, traffic)
- Not reachable from the public internet
- Useful for microservices and tier-to-tier communication

### By geographic scope

**Regional load balancers**

- Route traffic within one region across availability zones
- Simpler to operate, with no cross-region data transfer cost
- If the whole region fails, recovery depends on a separate disaster-recovery plan

**Global load balancers**

- Steer traffic across regions using geo, latency, or policy-based rules, typically via anycast or GeoDNS (see [DNS](../01-communication/03-dns.md))
- Provide automatic multi-region failover and a better experience for a global user base
- Add operational complexity and make data-locality and consistency decisions unavoidable

Global load balancing is the same **user to region** decision a [CDN](./06-cdn.md) makes, and often the same infrastructure. The difference is what happens after. A CDN tries to answer at the edge, while a global load balancer forwards to a regional origin.

## Long-lived connections

Most algorithms assume many short requests. Long-lived connections break that assumption, and they are now common: HTTP/2 and gRPC keep one connection open for hours, and WebSockets or SSE hold one per client for as long as the user stays.

The core problem is that an **L4 load balancer balances connections, not requests**. It makes one decision when the connection opens and never revisits it. A client that sends all its traffic down one HTTP/2 connection is therefore pinned to one backend, however unevenly the load spreads afterwards. New backends added by autoscaling receive no traffic from existing connections at all.

```plaintext
L4, balancing connections                   L7, balancing requests
client A ==== one HTTP/2 connection ===>    client A ---> req 1 ---> backend 1
              backend 1 gets everything               \--> req 2 ---> backend 2
                                                       \-> req 3 ---> backend 3
```

Options, roughly in order of preference:

- **L7 per-request balancing**: An L7 load balancer or proxy terminates the client's connection and spreads individual requests (or gRPC calls) across backends over its own pooled connections
- **Least connections**: For connections that genuinely must stay pinned (WebSockets, SSE), balance on open connection count rather than round robin, so new connections go to the least loaded node
- **Client-side load balancing**: The client gets the backend list from service discovery and balances across several connections itself. Common for gRPC between internal services
- **Maximum connection age**: Close connections after a set lifetime (with a graceful close) so clients reconnect and get redistributed, including onto newly added backends

The HTTP side of this is covered in [HTTP design implications](../01-communication/04-http.md#design-implications), and the stateful-connection side (backplanes, reconnect storms) in [real-time communication](../01-communication/07-realtime-communication.md).

## Health checks

An algorithm is only as good as its list of healthy backends. Health checking is what turns "distribute traffic" into "improve availability".

- **Active checks**: The load balancer probes each backend on an interval (for example `GET /healthz` every 5s). This detects a dead backend even when no user traffic is flowing.
- **Passive checks (outlier detection)**: The load balancer watches real traffic and ejects a backend that returns errors or times out. It is free, and it reflects what users actually experience.

Most production setups run both: active checks for reachability, passive ejection for the failures a synthetic probe never reproduces.

**What the endpoint should report:**

- **Liveness**: Is the process alive? Failing this should restart the instance.
- **Readiness**: Can it serve traffic *right now*? Failing this should only remove it from rotation, for example during warm-up or while a connection pool is exhausted.

Keep the check shallow enough that a shared dependency cannot fail every backend at once. A readiness probe that queries the primary database makes one database blip look like a total outage.

**Tuning that matters:**

- **Thresholds**: Require N consecutive failures before ejection and N successes before return, so a single blip does not flap a backend in and out of rotation.
- **Connection draining**: On removal or deploy, stop sending new requests but let in-flight ones finish before terminating.
- **Slow start**: Ramp traffic to a returning or newly added backend rather than sending it a full share while caches and pools are cold.
- **Panic mode**: If nearly all backends look unhealthy, send traffic to everything anyway. A broken health check should degrade the service, not black-hole it.

## Session affinity (sticky sessions)

Affinity pins a client to one backend for the duration of a session.

- **Cookie-based**: The load balancer sets its own cookie naming the chosen backend. Precise, and survives client IP changes on mobile networks.
- **IP hash**: No cookie needed, but breaks for clients behind shared NAT and for clients whose IP changes mid-session.

Affinity is a workaround, not a goal. It costs you even distribution, it strands session state when a backend dies, and it makes deploys and autoscaling visibly disruptive. Prefer externalizing state to a shared store and keeping the tier stateless. Use affinity only when that is genuinely impractical, or when you want cache locality rather than correctness.

## Redundancy topologies

Redundancy defines how multiple load balancers are arranged so the load balancer itself is not the single point of failure.

```mermaid
graph TD
    subgraph "Active-Active"
        A1[Client] --> LB1[Load Balancer 1]
        A1 --> LB2[Load Balancer 2]
        LB1 --> S1[Server 1]
        LB1 --> S2[Server 2]
        LB2 --> S1
        LB2 --> S2
    end

    subgraph "Active-Passive"
        A2[Client] --> LB3[Active LB]
        LB4[Passive LB] -.-> LB3
        LB3 --> S3[Server 1]
        LB3 --> S4[Server 2]
    end
```

### Active-active

**Model**: Two or more load balancers serve traffic simultaneously, with clients spread across them by DNS or anycast/BGP.

- Delivers strong availability and higher aggregate throughput
- Uses infrastructure efficiently because no node sits idle
- Requires consistent configuration across nodes and careful health checking
- Partial failures are harder to reason about, because some clients are affected and some are not

### Active-passive

**Model**: One load balancer serves traffic while a secondary stays on standby, promoted on failure.

- Simpler to operate and reason about
- Standby capacity is idle and paid for during normal operation
- Recovery time is bounded by failure detection plus promotion, so it is never instant

In both cases the client is steered by something above the load balancer: DNS, anycast, or a virtual IP. That layer has its own failover time, and it is frequently the real recovery bottleneck. A DNS record with a 300s TTL cannot fail over faster than its TTL.

## Interview talking points

- Name the layer first: Layer 4 for raw throughput and non-HTTP protocols, Layer 7 for anything that needs to look at the request.
- Say that Layer 7 load balancing and reverse proxying are the same component wearing different hats, then pick which responsibility you mean.
- Justify the algorithm with the traffic shape. Uniform cheap requests suit round robin, and variable-cost or long-lived connections suit least connections.
- For HTTP/2, gRPC, or WebSockets, say how long-lived connections are rebalanced, since an L4 balancer pins them.
- Do not stop at the algorithm. Health checks, draining, and slow start are what actually deliver the availability benefit.
- Call out statelessness as the precondition, and treat sticky sessions as a trade-off you are consciously accepting.
- Remember the load balancer is itself a single point of failure, and say how it is made redundant and how fast that failover is.

## Reference materials

- [DNS Support for Load Balancing (RFC 1794)](https://datatracker.ietf.org/doc/html/rfc1794)
- [Google SRE - Load Balancing at the Frontend](https://sre.google/sre-book/load-balancing-frontend/)
- [Google SRE - Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
