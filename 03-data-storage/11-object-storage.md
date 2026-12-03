---
title: "Object storage"
concepts:
  - block-vs-file-vs-object-storage
  - flat-key-namespace
  - erasure-coding
  - presigned-urls
  - multipart-upload
  - metadata-in-database-bytes-in-bucket
  - storage-classes-and-lifecycle
related:
  - 02-scalability-and-reliability/06-cdn.md
  - 03-data-storage/12-distributed-file-systems.md
  - 03-data-storage/10-checksums.md
---

# Object storage

Object storage keeps data as whole, named blobs in a flat key space, behind an HTTP API. Amazon S3 is the reference design, and Google Cloud Storage, Azure Blob Storage, and MinIO follow the same model.

It is where almost every system design puts the bytes that do not belong in a database: images, videos, uploads, backups, logs, exports, and data lake files. The database holds what you query. The bucket holds what you store and serve.

The design questions are never "can it hold my data". They are how bytes get in without passing through your servers, how they get out cheaply and fast, how the bucket stays in sync with the metadata that points at it, and what it costs.

## Block vs file vs object storage

Three storage abstractions show up in designs, and they are not interchangeable.

| Aspect      | Block storage                           | File storage                                  | Object storage                           |
| ----------- | --------------------------------------- | --------------------------------------------- | ---------------------------------------- |
| Interface   | Raw blocks, mounted as a disk           | POSIX paths over NFS or SMB                   | HTTP API: `PUT`, `GET`, `DELETE` by key  |
| Mutability  | Overwrite any block in place            | Edit any byte range of a file                 | Whole object replaced, no in-place edits |
| Namespace   | None, the filesystem on top provides it | Hierarchical directories                      | Flat keys inside a bucket                |
| Scale       | One volume, attached to one machine     | One shared filesystem, limited by its servers | Effectively unlimited objects and bytes  |
| Latency     | Sub-millisecond                         | Low milliseconds                              | Tens of milliseconds per request         |
| Typical use | Database data files, VM disks           | Shared home directories, legacy apps          | Media, uploads, backups, data lakes      |
| Examples    | AWS EBS, local SSD                      | AWS EFS, NFS appliances                       | AWS S3, GCS, Azure Blob, MinIO           |

The trade is a narrow interface in exchange for scale and durability. You cannot append to an object or update byte 4,096 of it, but you can store billions of them across many data centers without thinking about disks.

## The object model

Using S3 as the example:

- **Bucket**: A named container with its own region, access policy, versioning setting, and lifecycle rules
- **Key**: The object's name inside the bucket, for example `users/42/avatars/2026-01-15.jpg`
- **Object**: The bytes plus metadata. System metadata (size, content type, `ETag`, last modified) and user-defined metadata (`x-amz-meta-*` headers)
- **Version ID**: When versioning is on, every write creates a new version instead of replacing the old one

### Keys are flat, prefixes are not directories

The slashes in a key are just characters. There is no directory object, no `mkdir`, and no rename.

```plaintext
bucket: media-prod

users/42/avatars/a.jpg        <- three separate keys that happen to share a prefix
users/42/avatars/b.jpg
users/42/uploads/report.pdf

LIST prefix="users/42/"  delimiter="/"   returns "avatars/" and "uploads/" as common prefixes
```

The console and the `LIST` API simulate folders by grouping keys on a delimiter. That has real consequences:

- **Renaming a "folder" is a copy of every object under it plus a delete of each original**, not one metadata change
- **Listing is a scan over a sorted key range**, paged 1,000 keys at a time
- **Key design matters for performance**, because request capacity is allocated per prefix (see [performance](#performance))

### Objects are immutable

A `PUT` to an existing key replaces the whole object. There is no partial update and no append. To change one field in a large file you write a new object.

This immutability is what makes caching and replication simple. A common pattern is to make keys content-addressed or versioned (`avatars/42/v7.jpg`, or a hash of the content), so a given key never changes. Then every cache can keep it forever, exactly like hashed asset names behind a [CDN](../02-scalability-and-reliability/06-cdn.md).

### Versioning

With versioning enabled, an overwrite creates a new version and a delete adds a **delete marker** instead of removing data. Older versions can be restored.

It protects against accidental deletes and buggy overwrites, at the cost of paying for every version you keep. Pair it with a lifecycle rule that expires noncurrent versions after a set number of days.

## Durability

Durability is the probability that a stored object is not lost. Availability is the probability that you can read it right now. They are separate numbers, and object stores quote both.

S3 is designed for 99.999999999% durability (the "eleven nines"), which means losing roughly one object in 10 million every 10,000 years. Its availability target is far lower, around 99.99% for the standard class. An object can be temporarily unreachable without being at any risk of loss.

Two techniques get durability that high.

### Replication

Store complete copies on separate devices, racks, and availability zones. Three copies survive the loss of any two. It is simple and reads are fast, but it costs 3x the raw bytes.

### Erasure coding

Split each object into `k` data shards, compute `m` parity shards from them, and store all `k + m` shards on different devices or zones. Any `k` of the shards are enough to rebuild the object (Reed-Solomon coding is the classic scheme).

```plaintext
object (10 MB) -> split into k = 10 data shards of 1 MB, plus m = 4 parity shards

  d1  d2  d3  d4  d5  d6  d7  d8  d9  d10   p1  p2  p3  p4
  |---------------- data -----------------|  |-- parity --|

stored: 14 shards on 14 different devices, spread across zones
survives: the loss of ANY 4 shards (any 10 of the 14 rebuild the object)
overhead: 14 / 10 = 1.4x the raw bytes

compare 3x replication: survives the loss of 2 copies, at 3.0x the raw bytes
```

Erasure coding is why object storage can be both very durable and cheap per gigabyte. The cost is CPU to encode and decode, and slower repair, because rebuilding a lost shard means reading `k` other shards across the network.

Durability also depends on things the storage layer cannot fix. A bug in your code that deletes or overwrites objects is replicated perfectly. Versioning, object lock, and cross-region copies are the defenses against that.

## Consistency

Since December 2020, S3 provides **strong read-after-write consistency** for every `PUT`, `DELETE`, and `LIST`. A successful write is immediately visible to any subsequent read or list.

Older designs and older blog posts assumed eventual consistency (a new object might not appear in a `LIST` for a while, an overwrite might return the old bytes). If you see workarounds for that in an existing system, they are no longer needed on S3, though other object stores may still behave differently.

Strong consistency covers a single object. There are still no transactions across objects, and no conditional multi-key operations, so anything that must update a file and a database row together needs the pattern in [metadata in a database, bytes in a bucket](#metadata-in-a-database-bytes-in-a-bucket).

## Uploads and downloads

### Presigned URLs

The worst way to accept a 2 GB video is to stream it through your API servers. They spend bandwidth, memory, and connection time relaying bytes that only need to land in the bucket.

A **presigned URL** is a time-limited URL, signed with your credentials, that authorizes exactly one operation (for example `PUT` to one key) for a few minutes. The client uploads directly to the object store with it.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as App server
    participant DB as Database
    participant S as Object store

    C->>API: POST /uploads {filename, size, type}
    API->>API: authorize user, pick key uploads/42/u_9f.mp4
    API->>DB: insert upload row (status = pending, key)
    API-->>C: presigned PUT URL, valid 15 minutes
    C->>S: PUT bytes directly to the presigned URL
    S-->>C: 200 OK, ETag
    S->>API: event: object created (uploads/42/u_9f.mp4)
    API->>DB: mark upload complete
```

The app server only handles a tiny authorization request. The same idea works for downloads: hand out short-lived presigned `GET` URLs for private objects instead of proxying the bytes.

Constrain what a presigned upload can do: fix the key, the content type, and a maximum size in the signed policy, so a client cannot write somewhere else or upload something larger than you expect.

### Multipart upload

Large objects are uploaded in parts:

1. Initiate the upload and get an upload ID
2. Upload parts in parallel (S3 parts are 5 MB to 5 GB each, up to 10,000 parts)
3. Complete the upload with the list of part numbers and their `ETag`s, and the store assembles the object

The benefits are parallelism (several parts in flight at once), resumability (a failed part is retried alone, not the whole file), and the ability to start uploading before the total size is known.

The operational catch is that **abandoned multipart uploads keep their parts, and you pay for them** until they are aborted. Add a lifecycle rule that aborts incomplete multipart uploads after a few days.

### Range GETs

A `GET` can request a byte range (`Range: bytes=0-1048575`). This lets a client resume an interrupted download, lets a video player fetch only the segment it needs, and lets analytics engines read just the footer or one column chunk of a large Parquet file.

## Metadata in a database, bytes in a bucket

This is the standard architecture for any feature that stores files, and it is worth drawing explicitly in an interview.

```plaintext
             +----------------------------+          +------------------------------+
             | Database (query layer)     |          | Object store (byte layer)    |
             |                            |          |                              |
             | photos                     |          | bucket: photos-prod          |
             |  id         = p_123        |  key --> |  photos/42/p_123/orig.jpg    |
             |  owner_id   = 42           |          |  photos/42/p_123/thumb.jpg   |
             |  key        = photos/42/.. |          |                              |
             |  status     = ready        |          |                              |
             |  size, type, created_at    |          |                              |
             +----------------------------+          +------------------------------+
                    ^   queries, joins,                       ^   bytes only, served
                    |   permissions, listings                 |   via CDN or presigned GET
```

- The database is where you search, filter, paginate, check permissions, and list "all photos for user 42". The object store has no indexes and no queries beyond key lookups and prefix listing
- The row stores the object **key**, not a URL. URLs are generated at read time (a CDN URL for public content, a presigned URL for private content), so you can change domains or signing without a data migration
- Reads of public or shareable content go through a [CDN](../02-scalability-and-reliability/06-cdn.md) with the bucket as the origin, which cuts latency and egress cost

The two stores are not updated atomically, so decide what happens when they disagree:

- **Write order**: Create the row as `pending`, upload the object, then mark the row `ready` (often from the object-created event). Readers only show `ready` rows
- **Orphans**: An upload that never completes leaves a `pending` row, and a crash can leave an object with no row. A periodic reconciliation job cleans up both
- **Deletes**: Delete or soft-delete the row first so the file disappears from the product, then delete the object asynchronously

## Event notifications

Object stores can emit an event when an object is created or deleted, to a queue, a topic, or a serverless function. This is the natural trigger for processing pipelines.

```mermaid
graph LR
    C[Client] -->|presigned PUT| B[(Bucket: uploads)]
    B -->|object created event| Q[Queue]
    Q --> W1[Thumbnail worker]
    Q --> W2[Virus scan worker]
    W1 -->|PUT thumbnails| B2[(Bucket: derived)]
    W1 --> DB[(Metadata DB)]
```

Treat these events like any other at-least-once message: they can be delayed or delivered twice, so workers must be idempotent (writing the same thumbnail key twice is harmless). Keep originals and derived files under separate prefixes or buckets so a derived object does not retrigger the pipeline that created it.

## Storage classes and lifecycle

Not every object is read often, and object stores price that difference.

- **Standard (hot)**: Highest storage price, no retrieval fee, millisecond access. For recently uploaded and frequently read data
- **Infrequent access**: Cheaper storage, but a per-gigabyte retrieval fee and a minimum storage duration. For data read a few times a month, such as older user uploads
- **Archive (for example S3 Glacier classes)**: Far cheaper storage, with retrieval fees and, for the deepest tiers, retrieval delays of minutes to hours. For backups, compliance data, and raw logs you hope never to read

**Lifecycle rules** move objects between classes and expire them automatically by age or prefix, for example: move `logs/` to infrequent access after 30 days, to archive after 90, and delete after 400. Rules also expire noncurrent versions and abort incomplete multipart uploads.

The cost model has three parts, and the first one is rarely the biggest:

- **Storage**: Price per gigabyte per month, by class
- **Requests**: Price per thousand `PUT`, `GET`, and `LIST` calls. Millions of tiny objects make request cost dominate
- **Egress**: Price per gigabyte transferred out to the internet or across regions. For media-heavy products this is usually the largest line, which is a strong argument for serving through a CDN

## Performance

### Request rate per prefix

S3 scales request capacity per key prefix. AWS documents at least 3,500 `PUT`/`COPY`/`POST`/`DELETE` and 5,500 `GET`/`HEAD` requests per second per prefix, and the service splits busy prefixes automatically over time.

Because capacity is per prefix, spread hot traffic across many prefixes (for example `uploads/{user_id}/...` rather than `uploads/2026-01-15/...`, where every write of the day lands in one prefix). A sudden spike on a brand-new prefix can see `503 Slow Down` responses until the split happens, so clients need retries with backoff.

### The small-files problem

Every object carries a per-request cost and per-object overhead, regardless of size. Ten million 1 KB objects are far more expensive to write, list, and process than ten 1 GB objects holding the same bytes.

When a workload produces many small records (events, log lines, sensor readings), batch them into larger objects before writing, for example one compressed file per minute per shard. Data lakes do exactly this with Parquet files sized in the hundreds of megabytes.

### LIST is not a query

`LIST` returns keys in sorted order, 1,000 per page, and costs a request per page. Listing a bucket with a hundred million objects takes a hundred thousand requests and a long time.

Never design a feature that lists the bucket on a user request. Keep your own index of what exists (the metadata database above), and use the store's inventory reports for bulk audits.

## Relation to file systems and checksums

Object storage and [distributed file systems](./12-distributed-file-systems.md) share their internals: both chunk data, spread it across many machines, and replicate or erasure-code it. They differ in the interface.

A distributed file system offers a hierarchical namespace, appends, and file semantics for compute frameworks that need them. Object storage gives up those semantics for an HTTP API, unlimited scale, and simpler operations. Modern data lakes mostly run on object storage, with table formats such as Iceberg or Delta adding the transactional layer on top.

Upload integrity is where [checksums](./10-checksums.md) come in. Send a checksum (for example `Content-MD5` or a CRC32C or SHA-256 checksum header) with the upload, and the store rejects the write if the bytes it received do not match. The `ETag` of a simple upload is often the MD5 of the content, but not for multipart uploads or encrypted objects, so do not rely on it as a general content hash.

## Design guidelines

- Keep bytes in the object store and everything you query in the database, linked by the object key
- Upload and download through presigned URLs, never by streaming bytes through app servers
- Use multipart upload for anything large, and a lifecycle rule to abort incomplete uploads
- Make keys immutable (versioned or content-addressed) so they can be cached forever
- Serve public reads through a CDN, both for latency and for egress cost
- Spread hot traffic across prefixes, and retry `503 Slow Down` with backoff
- Batch small records into larger objects
- Plan lifecycle rules (storage class transitions, expirations, noncurrent versions) from day one
- Turn on versioning or object lock for data you cannot afford to lose to a bug

## Common pitfalls

- Storing file bytes in the database as BLOBs, which bloats backups and replication for no query benefit
- Proxying uploads through the API tier, which turns a bandwidth problem into a compute problem
- Storing full URLs in rows instead of keys, which breaks when the domain or signing scheme changes
- Listing the bucket to answer user requests
- Forgetting egress in the cost estimate
- Ignoring the window where the row and the object disagree, which leaves broken images and orphaned files

## Interview talking points

- Name the split explicitly: metadata and permissions in the database, bytes in object storage, reads through a CDN.
- Upload directly with a presigned URL and multipart upload, then trigger processing from the object-created event.
- Distinguish durability (eleven nines, from erasure coding across zones) from availability (a much lower number).
- Explain erasure coding in one sentence: `k` data plus `m` parity shards, any `k` rebuild the object, at far less overhead than 3x replication.
- S3 is strongly consistent for single objects since 2020, but there are still no multi-object transactions, so say how the row and the object stay in sync.
- Bring up cost: egress and request counts usually matter more than storage, and lifecycle rules move cold data to cheaper classes.

## Reference materials

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- *Erasure Coding in Windows Azure Storage* by Cheng Huang et al., USENIX ATC 2012
- *f4: Facebook's Warm BLOB Storage System* by Subramanian Muralidhar et al., OSDI 2014
