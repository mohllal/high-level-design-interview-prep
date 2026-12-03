---
title: "Interview template"
concepts:
  - delivery-framework
  - functional-and-non-functional-requirements
  - core-entities
  - api-design
  - high-level-design
  - deep-dives
related:
  - 00-interview-playbook/02-back-of-the-envelope-calculations.md
  - 01-communication/05-communication-patterns.md
  - 01-communication/06-rest-api.md
  - 09-case-studies/01-url-shortening-system.md
---

> **Note**: This template follows the structure of the [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). The steps, their order, and the time boxes come from that framework. The wording and the running example are my own.

# Interview template

The most common way to fail a system design interview is not a wrong technology choice. It is running out of time without a working design. Interviewers rarely call this out directly. It usually shows up in feedback as weak "communication" or "time management".

The fix is not to work faster. It is to spend the time on what the interviewer is actually evaluating, in a fixed order, so that a complete design exists early and the rest of the session improves it. A fixed structure also gives you somewhere to return to when a question throws you off.

## The steps at a glance

```plaintext
 0 min                                                                         ~45 min
 |                                                                                |
 [ Requirements ][Entities][   API   ][ Data flow ][   High-level design   ][ Deep dives ]
    ~5 min        ~2 min     ~5 min     optional        10-15 min             ~10 min
                                         ~5 min

 goal: a working, end-to-end design by the end of the high-level design step,
       then spend the remaining time making it meet the non-functional requirements
```

Each step produces something concrete that the next one builds on:

1. **Requirements** produce a short list of features and a few measurable qualities
2. **Core entities** produce the nouns the system stores and exchanges
3. **API** produces the endpoints, one per feature
4. **Data flow** (optional) produces the sequence of processing stages
5. **High-level design** produces a diagram that serves every endpoint
6. **Deep dives** produce the changes that make the design meet its qualities at scale

The running example below is a URL shortener. The full design is in the [URL shortening case study](../09-case-studies/01-url-shortening-system.md).

## 1. Requirements (about 5 minutes)

Start by agreeing on what you are building. Split the requirements into what the system does and how well it must do it, and keep both lists short.

### Functional requirements

Functional requirements are the features, written as "users should be able to..." statements. Ask the interviewer focused questions the way you would ask a product owner, then narrow the list to the top three or so.

For a URL shortener:

- Users should be able to submit a long URL and get back a short one
- Users should be able to open a short URL and be redirected to the long one
- Users should be able to choose a custom alias (optional, confirm with the interviewer)

Real products have dozens of features. Picking the few that matter is part of what is being evaluated, so a long list counts against you, not for you. Say out loud what you are leaving out (analytics, user accounts, link editing) so the interviewer can redirect you.

### Non-functional requirements

Non-functional requirements are the qualities, written as "the system should..." statements. Pick the three to five that actually shape this design, and put a number on each one. "Low latency" says nothing. "Redirects complete in under 100 ms at p99" is something you can design for.

A checklist to scan for the ones that matter:

- **Consistency vs availability**: During a network partition, is it worse to show stale data or to refuse requests? See [CAP and PACELC](../04-distributed-systems/06-cap-and-pacelc.md)
- **Scale**: How many users and requests, how bursty, and what is the read to write ratio
- **Latency**: Which operations are user-facing, and how fast they must be
- **Durability**: Which data must never be lost
- **Fault tolerance**: What must keep working when a component fails
- **Security**: Authentication, authorization, and abuse
- **Environment**: Constraints of the clients, such as mobile bandwidth or battery
- **Compliance**: Legal or regulatory rules about the data

For a URL shortener:

- The system should redirect in under 100 ms at p99
- The system should favor availability over consistency for redirects (a new link appearing a few seconds late is acceptable)
- The system should handle about 100 million new links a day and about 100 times as many redirects
- Short codes should be unique and not guessable in sequence

### Capacity estimation

Detailed estimation is often not worth the time. Computing storage and requests per second only to conclude "that is a lot" adds nothing to the design.

Tell the interviewer up front that you will do the math at the point where a number changes a decision. For a URL shortener that moment comes when choosing the short code length: 100 million links a day for several years means hundreds of billions of codes, which decides how many characters the code needs. When estimation does matter, [back-of-the-envelope calculations](./02-back-of-the-envelope-calculations.md) covers the techniques.

## 2. Core entities (about 2 minutes)

List the main things the system stores and the API exchanges. This is a quick first draft, not a schema. Fields and relationships come later, during the high-level design, and new entities usually appear as the design grows.

Two questions find them:

- Who are the actors, and are any of them the same thing?
- Which nouns do the functional requirements mention?

For a URL shortener:

- Link: the short code and the long URL it points to
- User: only if the interviewer kept accounts in scope

Choose clear names. Some interviewers notice naming, and a good name makes the rest of the discussion easier.

## 3. API or system interface (about 5 minutes)

Define the contract between the system and its clients. In most designs each functional requirement maps to one or two endpoints.

Choose the style without overthinking it:

- **REST** is the default for most products. See [REST API](../01-communication/06-rest-api.md)
- **GraphQL** fits when many different clients need different shapes of the same data
- **gRPC** fits internal, latency-sensitive calls between services
- **WebSockets or SSE** are added for real-time features once the core API is in place. See [real-time communication](../01-communication/07-realtime-communication.md)

The choice is covered in [communication patterns](../01-communication/05-communication-patterns.md).

For a URL shortener:

```plaintext
POST /v1/links                      body: { "longUrl": "...", "alias": "..." (optional) }
                                    returns: { "shortUrl": "https://sho.rt/aB3x9Z" }

GET  /{shortCode}                   returns: 302 redirect to the long URL
```

Two habits worth keeping:

- **Use plural nouns for resources** (`/links`, not `/link` or `/createLink`)
- **Take the caller's identity from the auth token**, not from a user ID in the body or path. A user ID in the request is something the client can change

## 4. Data flow (optional, about 5 minutes)

This step only applies to systems that are mostly a processing pipeline, such as a web crawler, a video transcoding service, or an analytics ingestion system. For those, write the stages as a numbered list before drawing anything, and use it to drive the high-level design.

A web crawler, for example:

1. Take URLs from the frontier
2. Fetch each page
3. Extract text and outgoing links
4. Store the content
5. Add new links back to the frontier and repeat

A URL shortener is a request-response system with no long pipeline, so this step is skipped.

## 5. High-level design (10 to 15 minutes)

Draw the components and the arrows between them: clients, services, databases, caches, and queues. The goal is a design that satisfies every endpoint, and therefore every functional requirement.

How to build it:

- **Go one endpoint at a time.** Take the first endpoint, draw what serves it, then the next. Walk through each request from arrival to response, saying which components it touches and what state changes
- **Add data model detail where the data lands.** When a request reaches a database, write the important fields next to it. Only the fields the design depends on, with no types and no full schema
- **Start simple.** Satisfy the functional requirements first with the plainest design that works. When you see a scaling or reliability issue, say so out loud and note it on the side, then keep going. Those notes become the deep dives
- **Know your drawing tool.** In a virtual interview you draw in a shared tool such as Excalidraw. Find out which one in advance and practice with it

For a URL shortener, the first version:

```plaintext
create:    client --POST /v1/links--> [ Link service ] --insert--> [ Links DB ]
                                                                    short_code (PK)
                                                                    long_url
                                                                    created_at

redirect:  client --GET /aB3x9Z--> [ Link service ] --lookup by short_code--> [ Links DB ]
                                          |
                                          +--> 302 Location: <long_url>
```

This already works end to end. It does not yet meet the latency or scale requirements, and that is fine at this point.

The most common mistake in this step is adding caches, queues, and sharding before the basic design is complete, and running out of time with nothing that works.

## 6. Deep dives (about 10 minutes)

Use the remaining time to make the design meet the non-functional requirements. Go through them one by one, find the bottlenecks and failure points, and handle the edge cases.

For a URL shortener:

- Redirect latency and read volume: Redirects outnumber creates about 100 to 1, so put a cache in front of the database, keyed by short code. See [caching](../02-scalability-and-reliability/03-caching.md)
- Unique, non-sequential codes at scale: Compare hashing the long URL, a counter encoded in base62, and pre-allocated ID ranges. See [unique ID generation](../04-distributed-systems/08-unique-id-generation.md)
- Data growth: Hundreds of billions of rows need partitioning by short code. See [database partitioning](../04-distributed-systems/03-database-partitioning.md)
- Availability: Replicas and multiple zones so redirects survive a node or zone failure. See [availability](../02-scalability-and-reliability/08-availability.md)

The interviewer will also steer this step toward what they want to see. Leave room for their questions instead of talking through every possible improvement. Talking over the interviewer costs more than missing one detail.

## What changes with seniority

- **Mid-level**: The bar is a complete, working design. Delivering the high-level design in time matters more than depth, and it is fine for the interviewer to point out what needs improving in the deep dives
- **Senior and above**: You are expected to find the weak points yourself and lead the deep dives, while still leaving room for the interviewer to steer

## Common mistakes

- Listing too many features instead of choosing the few that matter
- Non-functional requirements without numbers
- Spending ten minutes on capacity math that never changes a decision
- Writing a full schema before the design exists
- Taking user identity from the request body instead of the auth token
- Adding complexity before the simple design works end to end
- Talking through the deep dives without letting the interviewer steer

## Reference materials

- [Hello Interview - Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Video walkthrough (YouTube)](https://www.youtube.com/watch?v=FkLAEAcQXcc)
