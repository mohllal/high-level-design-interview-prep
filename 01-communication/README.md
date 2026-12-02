# Communication

How clients and services find each other and exchange data, from the transport layer up to API styles.

## Contents

| Topic                                                              | Key Concepts                                                                                     |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| [Client-Server Model](./01-client-server.md)                       | Client-server roles, stateless vs stateful servers, sticky sessions, three-tier architecture     |
| [Network Protocols](./02-network-protocols.md)                     | TCP/IP stack, TCP vs UDP, DNS resolution, TCP/TLS handshakes, request lifecycle                  |
| [HTTP Versions](./03-http-versions.md)                             | HTTP/1.1 to HTTP/3, multiplexing, header compression, head-of-line blocking, QUIC                |
| [REST API](./04-rest-api.md)                                       | REST constraints, resource naming, HTTP methods and idempotency, pagination, versioning, caching |
| [Communication Patterns](./05-communication-patterns.md)           | REST, RPC, GraphQL, webhooks, server push, sync vs async messaging                               |
| [Real-Time Communication](./06-realtime-communication-patterns.md) | Short/long polling, SSE, WebSockets, heartbeats, reconnect backoff, connection fan-out           |
| [Peer-to-Peer Networks](./07-peer-to-peer-networks.md)             | DHTs, Kademlia routing, gossip protocol, churn handling, NAT traversal                           |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
