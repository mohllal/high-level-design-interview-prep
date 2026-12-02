---
title: "Client-server model"
concepts:
  - client-server-architecture
  - three-tier-architecture
  - stateless-vs-stateful-servers
  - session-state
  - server-concurrency-models
related:
  - 01-communication/02-networking-fundamentals.md
  - 02-scalability-and-reliability/04-scalability.md
  - 02-scalability-and-reliability/07-load-balancing.md
  - 01-communication/08-peer-to-peer-networks.md
---

# Client-server model

The client-server model is an architecture where clients (requesters) and servers (providers) communicate over a network to share resources and services.

Almost every high level design question starts from this shape, so it is worth being precise about what each side owns.

**Core characteristics:**

- **Role separation**: The client handles user interaction. The server owns data and business logic
- **Request-response interaction**: Clients initiate, servers respond. The server does not call the client unprompted
- **Independent scaling**: Clients and servers are deployed, versioned, and scaled separately

The last point is the reason the model dominates: because the server side is shared infrastructure, it can be scaled, secured, and fixed without touching the millions of clients in the field.

## Client-server vs peer-to-peer

The main alternative is peer-to-peer, where every node acts as both client and server. The differences that matter:

- **Roles**: Client-server roles are fixed, a requester and a provider. In peer-to-peer every node is both
- **Authority**: A server is the source of truth. Peers have no single authority, so state is replicated among them
- **Scaling cost**: Client-server capacity grows with the operator's infrastructure spend. Peer-to-peer capacity grows with the number of participants
- **Failure impact**: A server outage takes everyone down. Losing individual peers is usually tolerable

Interview systems are almost always client-server. Peer-to-peer is worth mentioning only when distribution cost is the dominant constraint (large file distribution, trustless networks). See [peer-to-peer networks](./08-peer-to-peer-networks.md) for how those systems actually find and exchange data.

## Roles in the model

### Client

- Initiates requests and waits for a response
- Renders the user experience and validates input for usability (never for security)
- Owns local state: UI state, caches, offline data, credentials
- Handles unreliability: timeouts, retries with backoff, and degraded rendering when a call fails

### Server

- Exposes an API contract that clients program against
- Executes business logic and enforces authorization (the client cannot be trusted)
- Reads and writes persistent data
- Is usually one of many identical instances behind a load balancer

### The network between them

The network is the part designers most often forget to budget for. It:

- Resolves a hostname to an address (DNS), then routes packets over IP to a port on the target machine
- Adds latency on every call, and can drop, reorder, or duplicate packets
- Can fail in the ambiguous way: a client that times out does not know whether the server processed the request

The mechanics of resolution, connection setup, and the protocol stack are covered in [networking fundamentals](./02-networking-fundamentals.md). The cost of each round trip is covered in [latency and throughput](../02-scalability-and-reliability/01-latency-and-throughput.md).

Because a timed-out request may or may not have been applied, write endpoints should be idempotent (or made idempotent with a client-supplied request key) so a retry cannot double-charge a card or create two orders.

## Tiers on the server side

"Server" is rarely a single machine. The common decomposition is three tiers, each scaled and failed over independently.

```mermaid
graph LR
    C[Client<br/>browser, mobile app, service] --> DNS[DNS]
    C --> E[Edge<br/>CDN, WAF, TLS termination]
    E --> LB[Load balancer / API gateway]
    LB --> A1[App server 1]
    LB --> A2[App server 2]
    A1 --> D[(Data tier<br/>database, cache)]
    A2 --> D
```

- **Presentation tier**: The client itself, plus any server-rendered UI
- **Edge**: [DNS](./03-dns.md) resolves the name, and a [CDN](../02-scalability-and-reliability/08-cdn.md) or edge proxy terminates TLS, serves cached content, and absorbs abuse close to the user
- **Application tier**: Stateless app servers running business logic behind a [load balancer](../02-scalability-and-reliability/07-load-balancing.md). Scaled horizontally by adding instances
- **Data tier**: Databases, caches, and object storage. Scaled with replicas, partitioning, or bigger instances

The tiers matter because they saturate at different times and for different reasons. Adding app servers does nothing if the bottleneck is a single primary database, so a good answer names which tier is the constraint before proposing to scale anything.

## How a server handles many clients

A server is not one request at a time. How it juggles thousands of concurrent requests decides how many it can hold, what happens when a dependency slows down, and whether long-lived connections are affordable.

The number to keep in mind is **Little's Law**: the average number of requests in flight equals throughput times latency.

```plaintext
in-flight requests  =  requests per second  x  seconds per request

1,000 rps x 0.2 s  =    200 requests in flight
1,000 rps x 2.0 s  =  2,000 requests in flight   <- a slow dependency, same traffic
```

Whatever the server uses to hold a request (a thread, a coroutine, a callback) has to exist 2,000 times in the second case. The models differ in how expensive that is.

```plaintext
thread per request                         event loop
-------------------                        ----------
req 1 -> [thread 1: work..wait DB..work]   req 1 \
req 2 -> [thread 2: work..wait DB..work]   req 2  -> [one thread: epoll/kqueue] -> runs whichever
req 3 -> [thread 3: work..wait DB..work]   req 3 /                                 request is ready
  each waiting request holds a thread        waiting requests hold only a small state object
```

| Model                             | Examples                                     | Cost per in-flight request             | Breaks when                                              |
| --------------------------------- | -------------------------------------------- | -------------------------------------- | -------------------------------------------------------- |
| Process or thread per connection  | Classic Apache, CGI                          | A process or OS thread (MBs of stack)  | Thousands of concurrent connections                      |
| Bounded thread pool, blocking I/O | Tomcat, most classic Java and Python servers | One pool thread while waiting          | A slow dependency pins every thread and requests queue   |
| Event loop, non-blocking I/O      | Node.js, nginx, Netty, Redis                 | A small state object                   | One CPU-heavy request blocks every other request         |
| Lightweight threads / coroutines  | Go goroutines, Java virtual threads, Erlang  | KBs per task, scheduled by the runtime | Rarely the limit. Downstream pools become the bottleneck |

What this means in a design:

- **Long-lived connections need cheap waiting.** WebSockets, SSE, and long polling hold a connection for minutes. A thread-per-connection server cannot hold a million of them, but an event loop can. See [real-time communication](./07-realtime-communication.md)
- **Slow dependencies exhaust the server, not just the request.** In a thread-pool server, one slow downstream call can pin every thread and take the whole instance down. Timeouts and per-dependency limits (bulkheads) are the fix. See [resilience](../02-scalability-and-reliability/10-resilience.md)
- **Scaling out does not fix a saturated dependency.** More app servers mean more concurrent calls into the same database. Size connection pools and concurrency limits from the dependency's capacity backwards

## State management

The key question is where per-user session and workflow state lives. "Stateless" refers to this session state, not to data in general: a stateless server still reads and writes a database, it just keeps nothing about a specific client between requests.

### Stateless servers

Each request carries all the context needed to serve it, for example an auth token plus parameters.

Pros:

- Any instance can serve any request, so load balancing and horizontal scaling are trivial
- Failover, autoscaling, and rolling deploys are just adding and removing instances
- No session data is lost when an instance dies

Cons:

- Metadata such as tokens and identifiers is repeated on every request
- Context that would have been cached in memory must be re-fetched or re-validated per request

### Stateful servers

The server keeps session or workflow state in memory between requests.

Pros:

- Avoids re-fetching context on every request
- Necessary for genuinely long-lived connections such as WebSockets, game sessions, or streaming

Cons:

- Requests must be routed back to the instance holding the state
- Losing an instance loses the sessions it held
- Scaling and deploys are disruptive, because draining an instance means migrating or dropping live sessions

### Where session state can live

- **In-process memory**: State lives on the instance that handled the request. It is the fastest option, but the session dies with the instance
- **Sticky sessions**: State stays in-process, and the load balancer pins each client to one instance. It keeps the speed, but it skews load and still loses state when the instance fails
- **Shared session store**: State lives in an external cache or database such as Redis or DynamoDB. Any instance can serve any request, at the cost of a network hop
- **Client-held token**: The client carries the state in a signed token or cookie. The server stores nothing, but the token is hard to revoke early and limited in size

The usual default is a shared session store or a signed token, which keeps app servers stateless. Sticky sessions are a fallback when neither is practical.

## Interview talking points

- Who is the client, and what are the request patterns (requests per second, burstiness, payload sizes)?
- Where does session state live, and what breaks when an app server is lost?
- How are ambiguous failures handled (timeouts, retries with backoff, idempotency keys)?
- Which tier saturates first, and how do the application and data tiers scale independently?
- Does anything require a long-lived connection, and does that force statefulness?
- How many requests are in flight (throughput times latency), and what holds each one: a thread, or something cheaper?

## Reference materials

- [The C10K problem - Dan Kegel](http://www.kegel.com/c10k.html)
- [Little's Law - Wikipedia](https://en.wikipedia.org/wiki/Little%27s_law)
