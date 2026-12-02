---
title: "Networking fundamentals"
concepts:
  - tcp-ip-model
  - tcp-vs-udp
  - tcp-slow-start
  - connection-pooling
  - tls-termination
  - request-lifecycle
related:
  - 01-communication/03-dns.md
  - 01-communication/04-http.md
  - 02-scalability-and-reliability/01-latency-and-throughput.md
  - 02-scalability-and-reliability/06-proxies.md
---

# Networking fundamentals

Network protocols define how two machines exchange data across a network. The [client-server model](./01-client-server.md) assumes a network sits between the client and the server. This note is about what that network actually does, and what it costs.

Two things matter most in a design discussion: which transport you pick (TCP or UDP), and how many round trips you spend before the first byte of useful data arrives.

## TCP/IP network model

The TCP/IP model splits communication into four layers. Each layer talks only to the layer directly above and below it, so a change at one layer (swapping Wi-Fi for Ethernet, or TCP for QUIC) does not force changes everywhere else.

```mermaid
graph TD
    A[Application layer<br/>HTTP, HTTPS, FTP, SMTP, DNS] --> B[Transport layer<br/>TCP, UDP]
    B --> C[Internet layer<br/>IP, ICMP, ARP]
    C --> D[Link layer<br/>Ethernet, Wi-Fi, PPP]
```

### The four layers

| Layer       | Responsibility                                                                            | Addresses by     | Protocols                       |
| ----------- | ----------------------------------------------------------------------------------------- | ---------------- | ------------------------------- |
| Application | Defines message semantics and data formats for a specific service                         | Hostname and URL | HTTP/HTTPS, FTP, SMTP, DNS, SSH |
| Transport   | Delivers data to the right process on the host, with or without ordering and flow control | Port number      | TCP (reliable), UDP (fast)      |
| Internet    | Routes packets hop by hop across networks, handling addressing and fragmentation          | IP address       | IP (IPv4/IPv6), ICMP, ARP       |
| Link        | Moves frames across one physical hop                                                      | MAC address      | Ethernet, Wi-Fi, PPP            |

The OSI model is the older seven-layer version of the same idea. Real systems are described in TCP/IP terms, but the OSI **numbers** stuck, so it is worth knowing how they map:

```plaintext
OSI layer              number   TCP/IP layer    what people mean when they say it
---------------------  ------   -------------   -------------------------------------------
Application            7        Application     "L7": sees HTTP paths, headers, cookies
Presentation           6        (folded in)     encoding, TLS is often placed here loosely
Session                5        (folded in)
Transport              4        Transport       "L4": sees IPs and ports, not the request
Network                3        Internet        "L3": IP routing, BGP, anycast
Data link              2        Link            "L2": MAC addresses, switches, ARP
Physical               1        Link            cables, radio
```

"Layer 4" and "layer 7" are the two labels that come up constantly, because they describe what a [load balancer](../02-scalability-and-reliability/07-load-balancing.md) or [proxy](../02-scalability-and-reliability/06-proxies.md) can see and therefore what it can route on.

## TCP vs UDP

The transport layer is the first real design choice. TCP gives you a reliable, ordered byte stream at the cost of setup and retransmission. UDP gives you unreliable datagrams and lets the application decide what reliability it actually needs.

| Aspect             | TCP                                                | UDP                                                    |
| ------------------ | -------------------------------------------------- | ------------------------------------------------------ |
| Connection         | Handshake before any data is sent                  | Connectionless, so data is sent immediately            |
| Delivery           | Guaranteed, retransmitted on loss                  | Best effort, so packets may be lost                    |
| Ordering           | Bytes arrive in send order                         | No ordering guarantee                                  |
| Congestion control | Built in, slows down under loss                    | None by default. The application must behave           |
| Overhead           | 20-byte header plus connection state per peer      | 8-byte header, no per-peer state                       |
| Failure mode       | Delay (a lost packet stalls everything behind it)  | Loss (missing data simply never arrives)               |
| Typical use        | HTTP/1.1 and HTTP/2, databases, RPC, file transfer | DNS, video and voice, gaming, metrics, QUIC and HTTP/3 |

The distinction that matters in an interview is the failure mode, not the feature list. TCP converts packet loss into latency, because everything behind a lost segment waits for the retransmission. UDP converts packet loss into missing data, which is the right trade for a live voice call where a 200 ms-old audio frame is worthless anyway.

"UDP is unreliable" does not mean "UDP is unusable". QUIC, the transport under [HTTP/3](./04-http.md), runs on UDP and rebuilds reliability, ordering, and congestion control in user space, where it can apply them per stream instead of to one connection-wide byte stream.

## TCP behaviors that shape designs

Most of TCP is invisible to a system designer. Three behaviors are not, and each one explains a common design rule.

### New connections start slow

TCP does not know how much bandwidth a path has, so it probes. **Slow start** begins with a small congestion window (commonly 10 segments, about 14 KB) and roughly doubles it every round trip until it sees loss.

```plaintext
round trip     1        2        3         4
window        14 KB    28 KB    56 KB    112 KB      (doubling until loss, then backing off)
cumulative    14 KB    42 KB    98 KB    210 KB

a 100 KB response on a fresh connection needs about 4 round trips of data transfer,
on top of the TCP and TLS handshakes -- regardless of how fast the link is
```

Design consequences:

- **Reuse connections.** A warm connection has already grown its window, so it skips both the handshakes and slow start. This is the real reason keep-alive and connection pools matter so much
- **Keep the first response small.** On a fresh connection the first ~14 KB arrives in one round trip and everything after that costs more. This is why critical HTML and API responses are kept lean and why compression pays off
- **Latency, not bandwidth, bounds short transfers.** A faster link does not help a small response on a cold connection. Fewer round trips do

Flow control (the receiver's advertised window, so a fast sender cannot overrun a slow receiver) and congestion control (the sender's own window, so it does not overrun the network) are separate mechanisms that both cap the sending rate. Either can be the limit.

### Connections should be pooled

Between services, every new connection costs a handshake, a TLS handshake if encrypted, and a slow-start ramp. A **connection pool** keeps a set of warm connections per destination and hands them out per request.

Pool sizing is a real design parameter: too small and requests queue for a connection, too large and the downstream service (especially a database) is overwhelmed by idle connections it must keep memory for. This is why databases sit behind poolers such as PgBouncer when there are many app instances.

### Closed connections linger

The side that closes a TCP connection first keeps it in `TIME_WAIT` for a while (60 seconds on Linux) so late packets from the old connection cannot be mistaken for a new one. A connection is identified by `(source IP, source port, destination IP, destination port)`, and the client side picks its source port from an **ephemeral range** (about 28,000 ports by default on Linux).

```plaintext
ephemeral ports per (client IP -> server IP:port)   ~28,000
time each closed port is unusable (TIME_WAIT)        60 s
sustainable new connections per second                ~28,000 / 60  =  ~470/s
```

A proxy or service that opens a fresh connection per request to a single backend hits that ceiling quickly and starts failing with "cannot assign requested address". The fixes are the same as above: keep-alive and pooling first, then more source IPs or backend addresses.

## Where TLS terminates

TLS has to end somewhere so that something can read the request. Where it ends is a security and operations decision.

- **At the edge or CDN**: The fastest handshake for users, since TLS ends close to them. The provider sees plaintext, and traffic to the origin is re-encrypted or sent in the clear
- **At the load balancer**: Simple certificate management and full L7 routing. Traffic inside the network is then plaintext and readable by anything on that network
- **At the load balancer, then re-encrypted**: L7 routing plus encryption in transit, at the cost of more CPU and more certificates to manage
- **Passthrough to the app**: TLS stays end to end. The load balancer can then only route on L4 information (or the SNI hostname), and every app owns its certificates
- **Mutual TLS between services**: Both sides present certificates, which gives every hop a service identity as well as encryption. A service mesh usually handles it

The common shape is to terminate at the edge or load balancer for routing and to use mutual TLS inside, so a network position alone never grants access. See [proxies](../02-scalability-and-reliability/06-proxies.md) and [service infrastructure patterns](../06-architecture-patterns/05-service-infrastructure-patterns.md).

## Data encapsulation

Data travels down the stack on the way out and back up on the way in. Each layer wraps the unit from the layer above with its own header (and, at the link layer, a trailer), then hands it down.

```mermaid
graph TD
    A["Application data<br/>(HTTP request)"] --> B["TCP segment<br/>[TCP header | data]"]
    B --> C["IP packet<br/>[IP header | TCP segment]"]
    C --> D["Ethernet frame<br/>[Ethernet header | IP packet | trailer]"]
```

The unit has a different name at each layer: a **message** at the application layer, a **segment** (TCP) or **datagram** (UDP) at the transport layer, a **packet** at the internet layer, and a **frame** at the link layer. Each header buys one thing. Ports deliver data to the right process, sequence numbers give ordering, IP addresses route across networks, and MAC addresses cross one physical hop.

Two practical consequences:

- First, headers are pure overhead: a 100-byte API response carries about 40 bytes of TCP and IPv4 headers on top of it, more with IPv6 or TCP options, which is why chatty protocols waste bandwidth (see [goodput](../02-scalability-and-reliability/01-latency-and-throughput.md)).
- Second, every link has a maximum transmission unit (typically 1500 bytes on Ethernet). Packets larger than the smallest MTU on the path get fragmented or dropped, which is a classic source of "works on my network" bugs.

## What happens when you type `example.com` in your browser?

This is the most common networking interview question, and it is really a question about how many round trips a page load costs.

```mermaid
sequenceDiagram
    participant B as Browser
    participant DNS as DNS resolver
    participant S as Web server

    Note over B,DNS: 1. DNS resolution
    B->>DNS: Query example.com
    DNS->>B: 192.0.2.146

    Note over B,S: 2. TCP connection (three-way handshake)
    B->>S: SYN
    S->>B: SYN-ACK
    B->>S: ACK

    Note over B,S: 3. TLS handshake (HTTPS only)
    B->>S: ClientHello (TLS version, cipher suites, key share, SNI, ALPN)
    S->>B: ServerHello + certificate + key share
    Note over B,S: Both sides derive the same session keys
    S->>B: Finished (encrypted)
    B->>S: Finished (encrypted)

    Note over B,S: 4-6. Request, server processing, response
    B->>S: HTTP request
    S->>B: HTTP response

    Note over B,S: 7. Connection reused or closed
```

### Step 1: DNS resolution

The browser needs an IP address before it can open a connection. It checks a chain of caches first: browser cache, OS resolver cache, then the configured recursive resolver (usually the router or the ISP). Only a cache miss goes to the network.

On a miss, the recursive resolver walks the hierarchy: a root server points it at the `.com` TLD servers, which point it at the authoritative name server for `example.com`, which returns the A record (IPv4) or AAAA record (IPv6). Each record carries a TTL that controls how long it can be cached. Short TTLs make failover and traffic shifting fast, and long TTLs cut resolution latency.

DNS runs over UDP by default, precisely because a single small query and reply do not justify a TCP handshake. Record types, caching traps, and how DNS is used to steer traffic between regions are covered in [DNS](./03-dns.md).

### Step 2: TCP connection establishment

The three-way handshake (SYN, SYN-ACK, ACK) synchronizes sequence numbers and confirms both directions work before any application data is sent. It costs one round trip: the client can send its request along with the final ACK.

### Step 3: TLS handshake (HTTPS only)

TLS negotiates a cipher suite, authenticates the server through its certificate chain, and derives session keys. TLS 1.3 completes this in one round trip (TLS 1.2 needed two), and can resume a previous session in zero round trips.

Two fields in the `ClientHello` matter for high level design:

- **SNI (Server Name Indication)**: Names the host being requested, so one IP can terminate TLS for many domains
- **ALPN (Application-Layer Protocol Negotiation)**: Agrees on the application protocol during the handshake, which is how a client and server settle on HTTP/2 instead of HTTP/1.1 without an extra round trip

### Steps 4-6: Request, processing, response

The browser sends an HTTP request (method, path, and headers such as `Host`, `Accept`, cookies, and auth tokens). The server routes it, runs business logic, queries databases and caches, and returns a status code, headers, and body. The browser then follows redirects, applies caching directives, decompresses the body (gzip or brotli), and parses and renders it, issuing further requests for the subresources it discovers.

### Step 7: Connection reuse or close

Modern clients keep the connection open and send subsequent requests on it, because the DNS, TCP, and TLS costs above are paid per connection, not per request. How that reuse works (keep-alive, multiplexed streams, or QUIC) is what separates the HTTP versions, covered in [HTTP](./04-http.md).

### The round-trip budget

Adding it up on a link with a 50 ms round-trip time (RTT), a cold HTTPS page load spends roughly:

| Phase                     | Round trips                | Cost at 50 ms RTT |
| ------------------------- | -------------------------- | ----------------- |
| DNS resolution            | 1 (0 when cached)          | 50 ms             |
| TCP handshake             | 1                          | 50 ms             |
| TLS 1.3 handshake         | 1 (0 on resumption)        | 50 ms             |
| HTTP request and response | 1                          | 50 ms             |
| Total before first byte   | 4 (1 when fully warmed up) | 200 ms            |

That is 200 ms of pure waiting before the server has done any work at all, and it is why connection reuse, DNS and TLS session caching, and edge termination via a [CDN](../02-scalability-and-reliability/08-cdn.md) move the needle so much. See [latency and throughput](../02-scalability-and-reliability/01-latency-and-throughput.md) for how to reason about these numbers.

## Interview talking points

- Does this workload want TCP or UDP, and is the tolerable failure mode delay or loss?
- How many round trips does a cold request cost, and which of them can be cached, reused, or moved to the edge?
- Are connections reused and pooled? Cold connections pay handshakes and slow start, and fresh-connection-per-request designs run out of ephemeral ports
- What DNS TTL does failover require, and what does that TTL cost in resolution latency?
- Where is TLS terminated (at the edge, the load balancer, or the origin), and is traffic re-encrypted after that?
- Is the bottleneck the network path itself or the server behind it? Naming the wrong one leads to the wrong fix.

## Reference materials

- [RFC 9293 - Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 - User Datagram Protocol (UDP)](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 791 - Internet Protocol (IPv4)](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 8200 - Internet Protocol, Version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 1034 - Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 - Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 8446 - The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9000 - QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
