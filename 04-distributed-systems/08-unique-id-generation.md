---
title: "Unique ID generation"
concepts:
  - id-requirements
  - ticket-servers-and-range-allocation
  - uuid-v4-and-v7
  - snowflake-ids
  - id-ordering-and-clock-skew
related:
  - 04-distributed-systems/03-database-partitioning.md
  - 04-distributed-systems/07-clocks-and-ordering.md
  - 03-data-storage/05-b-trees.md
---

# Unique ID generation

Every stored entity needs an identifier, and on a single database the answer is trivial: an auto-increment column. The problem appears the moment writes happen on many machines at once. Shards, regions, and stateless services all need to mint IDs independently, quickly, and without ever producing the same value twice.

"Design a unique ID generator" is a classic interview question because there is no single right answer. Each approach trades coordination, size, ordering, and safety differently, and the right choice depends on requirements that are easy to skip past.

## Requirements to clarify

Ask these before proposing anything. Each one rules approaches in or out.

- **Uniqueness scope**: Unique within one table, across all shards, or globally across every system that will ever merge data?
- **Ordering**: Is any order needed? Rough time order (IDs created later are usually larger) is cheap. Strict total order across machines is expensive and usually not actually required
- **Size**: Does it have to fit in 64 bits (a `BIGINT` column, a compact index, a number in JavaScript-safe range or not) or can it be 128 bits?
- **Throughput**: Thousands per second, or millions? Per machine or overall?
- **Coordination**: Can the hot path make a network call to get an ID, or must every node generate IDs locally?
- **Guessability**: Will the ID appear in URLs or APIs where enumerating neighbors is a security or privacy problem?
- **Index locality**: Will the ID be a primary key in a B-tree? Then time-ordered IDs keep inserts at the right edge of the index instead of scattering them (see [key choice and insert patterns](../03-data-storage/05-b-trees.md#key-choice-and-insert-patterns))

## Database auto-increment

The simplest generator is the database itself: an `AUTO_INCREMENT` or sequence column.

- **How it works**: The database hands out 1, 2, 3, and so on under a lock or an atomic counter
- **Pros**: Simple, compact (64 bits or less), strictly ordered, no extra component
- **Cons**: Every ID requires a round trip to one database, which becomes both a bottleneck and a single point of failure. It does not work once data is sharded across several databases, because each shard counts independently and collides with the others
- **When to use**: A single database that is not going to be sharded

### Multi-master with offsets

A common patch for several databases is to give each one a different starting point and step by the number of databases.

```plaintext
N = 3 databases, step = 3

db 1:  1, 4, 7, 10, 13, ...
db 2:  2, 5, 8, 11, 14, ...
db 3:  3, 6, 9, 12, 15, ...
```

- **Pros**: No coordination after setup, still compact integers
- **Cons**: Adding a fourth database means changing the step everywhere, which is a painful migration. IDs are not ordered across databases (db 1 may be at 1,000 while db 2 is at 50)
- **When to use**: A small, fixed number of databases that will not grow

## Ticket server

A ticket server is a dedicated database whose only job is to hand out numbers. Flickr popularized the pattern: a table with one row, and each request does an atomic `REPLACE INTO` that bumps the auto-increment and returns the new value.

```mermaid
graph LR
    A1[App server] --> T[Ticket server<br/>single counter]
    A2[App server] --> T
    A3[App server] --> T
    T --> ID[Next ID: 1001, 1002, ...]
```

- **Pros**: Compact, ordered, unique across every shard, easy to understand
- **Cons**: A network round trip per ID, and the ticket server is a single point of failure. Running two with odd and even numbers (Flickr's fix) restores availability but loses strict ordering
- **When to use**: Moderate throughput where a central component is acceptable

## Range allocation

Range (or block) allocation removes the round trip from the hot path. Each node asks a coordinator for a block of IDs, then hands them out from memory.

```plaintext
coordinator (database row or etcd key): next_block_start = 5001

node A requests a block  ->  gets 5001-6000, coordinator moves to 6001
node B requests a block  ->  gets 6001-7000, coordinator moves to 7001

node A hands out 5001, 5002, 5003, ... from memory
when it reaches about 80% of its block, it fetches the next block in the background
```

- **Pros**: One coordinator call per thousand IDs instead of per ID, compact integers, coordinator outages are survivable for as long as the current blocks last
- **Cons**: IDs are only ordered within a node, not across nodes. A node that crashes leaves the rest of its block unused, which creates gaps (usually harmless). Block size trades coordinator load against wasted IDs
- **When to use**: Compact integer IDs at high throughput, when rough ordering is not needed

## UUIDv4

A version 4 UUID is 128 bits, of which 122 are random. Any machine can generate one with no coordination at all.

- **Collision math in plain words**: With 122 random bits, you would need to generate about a billion UUIDs per second for roughly 85 years to reach a 50% chance of a single collision. In practice the risk comes from a broken random number generator, not from the math
- **Pros**: No coordination, no state, works offline and across organizations, not guessable
- **Cons**: 128 bits is twice the size of a `BIGINT`, which makes every index and foreign key larger. It has no order at all, so as a B-tree primary key it scatters inserts across every leaf page, causes constant page splits, and needs the whole index in memory to keep write throughput up
- **When to use**: IDs that must be generated anywhere without coordination and are not a clustered primary key, or when unguessability matters more than index performance

## UUIDv7 and ULID

Both fix UUIDv4's ordering problem by putting a timestamp first.

```plaintext
UUIDv7 (128 bits, RFC 9562)

| 48-bit unix timestamp in ms | ver | 12 random bits | var | 62 random bits |

ULID (128 bits)

| 48-bit unix timestamp in ms | 80 random bits |
  encoded as 26 characters of Crockford base32, for example 01ARZ3NDEKTSV4RRFFQ69G5FAV
```

- **How it works**: The leading timestamp makes IDs created later sort after IDs created earlier. The random bits keep IDs created in the same millisecond unique without coordination
- **Pros**: No coordination, roughly time-ordered, so B-tree inserts land near the right edge of the index. UUIDv7 fits existing `uuid` columns and libraries
- **Cons**: Still 128 bits. Ordering is only as good as the clocks of the machines generating them. The timestamp reveals when the record was created
- **When to use**: The modern default when you want UUIDs. Prefer UUIDv7 over UUIDv4 for primary keys

## Snowflake

Twitter's Snowflake packs a timestamp, a machine ID, and a per-machine counter into a single 64-bit integer. It is the standard answer when the interviewer wants compact, roughly ordered IDs with no coordination on the hot path.

```plaintext
 63  62                                          22 21          12 11              0
+---+----------------------------------------------+--------------+----------------+
| 0 |   41-bit timestamp (ms since custom epoch)   | 10-bit node  |  12-bit seq    |
+---+----------------------------------------------+--------------+----------------+
 sign bit, always 0 so the ID stays a positive signed 64-bit integer
```

The capacity math:

```plaintext
timestamp   2^41 ms              = about 69 years from the chosen epoch
node        2^10                 = 1,024 machines
sequence    2^12                 = 4,096 IDs per millisecond per machine
per machine 4,096 x 1,000        = about 4 million IDs per second
fleet       4 million x 1,024    = about 4 billion IDs per second
```

The custom epoch matters. Counting from 1970 would waste decades of the 69-year range, so systems pick an epoch near their launch date.

How each ID is generated:

1. Read the current time in milliseconds
2. If it is the same millisecond as the previous ID, increment the sequence. Otherwise reset the sequence to 0
3. If the sequence overflows past 4,095 within one millisecond, wait until the next millisecond
4. Combine timestamp, node ID, and sequence with bit shifts

The two operational problems:

- **Assigning node IDs**: Every generator needs a unique 10-bit node ID. It can come from static configuration, or be leased from ZooKeeper or etcd when the process starts. Two processes with the same node ID will produce duplicate IDs, so leasing with expiry is safer than hand-maintained config
- **Clocks moving backwards**: If NTP steps the clock back, the generator could reissue timestamps it already used. Implementations detect this and either refuse to generate IDs until the clock catches up, or wait if the jump is small. Never silently continue

Variants are everywhere: Instagram embeds a shard ID in the node bits so the ID itself says which shard holds the row, and Discord, Sony's Sonyflake, and many others shift the bit budget between timestamp, node, and sequence.

## Comparing the approaches

| Approach             | Size    | Ordering               | Coordination on hot path | Throughput            | Guessable |
| -------------------- | ------- | ---------------------- | ------------------------ | --------------------- | --------- |
| DB auto-increment    | 64 bit  | Strict (single DB)     | Every ID                 | Bounded by one DB     | Yes       |
| Multi-master offsets | 64 bit  | Per database only      | None after setup         | Scales with DB count  | Yes       |
| Ticket server        | 64 bit  | Strict (single server) | Every ID                 | Bounded by one server | Yes       |
| Range allocation     | 64 bit  | Per node only          | Once per block           | High                  | Yes       |
| UUIDv4               | 128 bit | None                   | None                     | Unlimited             | No        |
| UUIDv7 / ULID        | 128 bit | Rough time order       | None                     | Unlimited             | Partly    |
| Snowflake            | 64 bit  | Rough time order       | None (node ID at start)  | ~4M/s per node        | Partly    |

## Ordering caveats

Time-ordered IDs (UUIDv7, ULID, Snowflake) are ordered **per machine**, and only **roughly** across machines. Two servers whose clocks differ by 5 milliseconds can produce IDs where the one created second sorts first.

```plaintext
server A clock: 10:00:00.105   creates ID with timestamp 105
server B clock: 10:00:00.100   creates ID with timestamp 100, 2 ms later in real time

sorted by ID: B's ID comes first, although it was created after A's
```

That is fine for index locality and for "show newest first" feeds where a few milliseconds of disorder are invisible. It is not fine when correctness depends on order, such as deciding which of two conflicting writes wins. For that, use a single sequencer, a consensus log, or logical clocks (see [clocks and ordering](./07-clocks-and-ordering.md)).

## Exposing IDs publicly

An ID that appears in a URL is part of your API surface, and some IDs leak more than intended.

- **Sequential IDs are enumerable**: `/invoices/1001` invites someone to try `/invoices/1002`. Authorization must stop that regardless, but enumeration still reveals which IDs exist
- **Sequential IDs leak volume**: Creating two orders a day apart and subtracting the IDs tells a competitor how many orders you take per day
- **Time-ordered IDs leak creation time**: Anyone can decode the timestamp from a UUIDv7 or Snowflake ID

Common fixes are to keep a compact internal ID for joins and indexes and expose a separate random public ID, or to expose an encoded form (for example a reversible encoding with a secret key) that hides the underlying number.

## Short IDs

URL shorteners and share links want IDs that are short, not just unique. The usual approach is to generate a numeric ID with any method above, then encode it in base62 (`0-9`, `a-z`, `A-Z`).

```plaintext
base62 length vs capacity

6 characters   62^6  = about 57 billion values
7 characters   62^7  = about 3.5 trillion values
11 characters  enough for any 64-bit integer, including a Snowflake ID
```

A counter or range allocator gives the shortest codes, because the numbers start small. A Snowflake ID always encodes to about 11 characters. Hashing the long URL and truncating is the other common approach, but it needs collision handling. See the [URL shortening case study](../09-case-studies/01-url-shortening-system.md) for the full design.

## Design guidelines

- Default to UUIDv7 when 128 bits are acceptable, and Snowflake-style IDs when they must fit in 64 bits
- Avoid UUIDv4 as a clustered primary key. Its randomness fragments the index
- Keep coordination off the hot path. If a coordinator is needed, hand out blocks rather than single IDs
- Treat node ID assignment and clock-backwards handling as part of the design, not implementation details
- Never rely on ID order across machines for correctness
- Separate internal IDs from public IDs when enumeration or volume leakage matters

## Interview talking points

- Clarify uniqueness scope, ordering, size, throughput, and guessability before choosing
- Walk the options from simplest to most scalable: auto-increment, ticket server, range allocation, UUIDs, Snowflake
- Draw the Snowflake layout (41-bit timestamp, 10-bit node, 12-bit sequence) and do the capacity math: 4,096 per millisecond per node, about 69 years, 1,024 nodes
- Say how node IDs are assigned and what happens when the clock moves backwards or the sequence overflows
- Point out that time-ordered IDs are only roughly ordered across machines because of clock skew
- Mention B-tree locality: time-ordered keys append, random keys split pages everywhere

## Reference materials

- [RFC 9562 - Universally Unique IDentifiers (UUIDs)](https://www.rfc-editor.org/rfc/rfc9562)
- *Announcing Snowflake*, Twitter Engineering Blog, 2010
- *Ticket Servers: Distributed Unique Primary Keys on the Cheap*, Flickr Engineering Blog, 2010
- *Sharding and IDs at Instagram*, Instagram Engineering Blog, 2012
- [ULID specification](https://github.com/ulid/spec)
