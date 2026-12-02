# Communication

How clients and services find each other and exchange data, from the transport layer up to API styles.

## Contents

| Topic                                                      | Key Concepts                                                                                                             |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Client-Server Model](./01-client-server.md)               | Roles and tiers, stateless vs stateful servers, session state, server concurrency models, Little's Law                   |
| [Networking Fundamentals](./02-networking-fundamentals.md) | TCP/IP and OSI layers, TCP vs UDP, slow start, connection pooling, port exhaustion, TLS termination, request lifecycle   |
| [DNS](./03-dns.md)                                         | Hierarchy and resolution, record types, TTL and caching traps, GeoDNS and latency routing, anycast, DNS as a dependency  |
| [HTTP](./04-http.md)                                       | HTTP/1.1 to HTTP/3, multiplexing, head-of-line blocking, QUIC, L4 load balancing with long-lived connections             |
| [Communication Patterns](./05-communication-patterns.md)   | REST vs RPC vs GraphQL, webhooks, messaging, availability of call chains, tail latency, serialization formats            |
| [REST API](./06-rest-api.md)                               | Resource naming, idempotency keys, status codes, pagination, versioning, ETags, long-running operations, batch endpoints |
| [Real-Time Communication](./07-realtime-communication.md)  | Polling, long polling, SSE, WebSockets, WebRTC, connection capacity, backplanes, reconnect storms                        |
| [Peer-to-Peer Networks](./08-peer-to-peer-networks.md)     | DHTs, Kademlia routing, churn, gossip and SWIM, NAT traversal, BitTorrent, Sybil and eclipse attacks                     |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
