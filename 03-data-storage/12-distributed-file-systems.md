---
title: "Distributed file systems"
concepts:
  - metadata-vs-data-plane
  - chunking-and-replication
  - pipelined-writes-and-leases
  - rack-aware-placement
  - erasure-coding
  - small-files-problem
related:
  - 03-data-storage/11-object-storage.md
  - 03-data-storage/10-checksums.md
  - 05-messaging-and-processing/04-batch-processing.md
  - 04-distributed-systems/02-database-replication.md
---

# Distributed file systems

A distributed file system (DFS) presents one shared file namespace across many machines, while storing the data in chunks on a cluster of commodity servers.

It is designed for large files, high throughput, and fault tolerance. It is not designed for low-latency random small writes.

Common use cases:

- Big data storage for batch analytics (HDFS with MapReduce or Spark)
- Shared storage for compute clusters
- Large log, media, and archive datasets
- On-premises data lake foundations

## Why not a single server or NAS?

Traditional NFS and SAN approaches hit limits:

- A single server has a capacity and throughput ceiling
- Storage and bandwidth are hard to scale independently
- Fault tolerance is weak for very large datasets, where some disk is always failing

A DFS spreads **metadata routing**, **data blocks**, and **replication** across many nodes, so capacity and bandwidth grow with the number of machines.

## GFS and HDFS architecture

The classic model comes from the Google File System (GFS) and its open-source descendant, Hadoop HDFS. The design splits the system into a small control plane and a large data plane.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Metadata server (NameNode)
    participant D1 as DataNode 1
    participant D2 as DataNode 2

    C->>M: Where are the blocks of /logs/day1?
    M-->>C: B1 on D1, D2, D3 and B2 on D2, D1, D3
    Note over M: Metadata only, never file data

    C->>D1: Read block B1
    D1-->>C: B1 data
    C->>D2: Read block B2
    D2-->>C: B2 data
```

The control plane (the metadata server) holds:

- The file namespace (paths and directories)
- The mapping from each file to its list of block IDs
- The location of every block replica
- Lease coordination for writes

The data plane (the storage nodes) does the heavy lifting:

- Stores fixed-size blocks (64 MB in GFS, 128 MB by default in HDFS)
- Serves reads and writes directly to clients
- Sends heartbeats and block reports to the metadata server

The key design decision is that **file data never flows through the metadata server**. A client asks it where the blocks are, then talks to the storage nodes directly. That keeps the single metadata server from becoming a bandwidth bottleneck, although it remains the bottleneck for metadata operations.

## Fixed-size chunks

A DFS optimizes for sequential reads and writes on big files.

The typical pattern:

- Split each file into large chunks
- Replicate each chunk, with a replication factor of 3 as the common default
- Favor append-heavy workloads over random in-place edits

Why large chunks help:

- Replication and recovery happen per chunk, which keeps the bookkeeping coarse and cheap
- The metadata server tracks far fewer objects, so it can keep everything in memory
- Compute can be scheduled next to the data, which is the data locality that [MapReduce](../05-messaging-and-processing/04-batch-processing.md) depends on

What they cost:

- Many small random updates are a poor fit, since each one touches a whole chunk's replica set
- A small file still occupies a full metadata entry, which leads to the small-files problem below

## Read path

1. The client asks the metadata server for the file's block list
2. The metadata server returns block IDs and replica locations, sorted by network distance to the client
3. The client reads each block from the nearest healthy replica and reassembles the file

Clients cache block locations, so a large sequential read costs one metadata lookup followed by direct reads from storage nodes.

## Write path

Writes are where the interesting coordination happens. GFS (and HDFS in a similar form) uses a **lease** to pick one replica as the primary for a chunk, and a **pipeline** to move the data.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Metadata server
    participant P as Primary replica
    participant S1 as Secondary replica 1
    participant S2 as Secondary replica 2

    C->>M: Which replicas hold chunk 7, and who is primary?
    M->>P: Grant lease on chunk 7
    M-->>C: Primary P, secondaries S1 and S2

    Note over C,S2: Phase 1: push data along a pipeline
    C->>P: Data
    P->>S1: Data (forwarded while still receiving)
    S1->>S2: Data
    Note over P,S2: Data is buffered, not yet applied

    Note over C,S2: Phase 2: commit in the primary's order
    C->>P: Write request
    P->>P: Assign serial number, apply
    P->>S1: Apply in serial order
    P->>S2: Apply in serial order
    S1-->>P: Done
    S2-->>P: Done
    P-->>C: Success
```

The two ideas that make this work:

- **The lease gives one replica authority over ordering.** Concurrent writes to the same chunk are serialized by the primary, so every replica applies mutations in the same order. Leases expire (60 seconds in GFS), so a dead primary blocks writes only until the metadata server grants a new lease elsewhere
- **Data flow is separated from control flow.** The data travels along a chain of replicas, each forwarding bytes as soon as they arrive, so every link's bandwidth is used once instead of the client sending three full copies. The small commit message then goes through the primary

If any replica fails to apply the write, the client gets an error and retries. That retry can leave duplicate or partial records in some replicas, which is why these systems favor append-only writes and ask applications to tolerate duplicates.

## Replication and fault tolerance

Each block is stored on several storage nodes. When a node fails:

1. Missed heartbeats tell the metadata server the node is dead
2. The metadata server marks that node's replicas as lost
3. Under-replicated blocks are re-copied from surviving replicas until each block is back at its target replication factor

Re-replication is prioritized by risk. A block down to one replica is copied before a block down to two.

Every block also carries checksums, verified on read and by background scrubbing, so a corrupted replica is detected and replaced from a good one. See [checksums](./10-checksums.md) for why per-block verification matters at this scale.

### Rack-aware placement

Replicas are spread across failure domains. The default HDFS policy for three replicas is:

```plaintext
replica 1   on the writer's node (or a random node in its rack)
replica 2   on a node in a different rack
replica 3   on a different node in that same remote rack

rack A                rack B
[ node 1: r1 ]        [ node 4: r2 ]
[ node 2     ]        [ node 5: r3 ]
[ node 3     ]        [ node 6     ]
```

This survives the loss of a whole rack (a top-of-rack switch or power failure) while sending only one copy of the data across the rack boundary. Putting all three replicas in different racks would be safer, but it would triple cross-rack write traffic.

### Erasure coding

Three-way replication stores every byte three times, a 200% storage overhead. Erasure coding gets similar or better durability for much less.

With a Reed-Solomon scheme such as RS(6,3), each group of 6 data blocks gets 3 parity blocks. Any 6 of the 9 blocks are enough to rebuild the group, so it survives the loss of any 3 blocks while storing only 50% extra.

```plaintext
3x replication     data data data                      200% overhead, survives 2 lost copies
RS(6,3)            d1 d2 d3 d4 d5 d6  p1 p2 p3          50% overhead, survives any 3 lost blocks
```

The costs are CPU for encoding and decoding, and expensive repairs. Rebuilding one lost block means reading 6 others over the network. HDFS supports erasure coding per directory, and the common practice is to keep hot data replicated and move cold data to erasure coding.

## Consistency model

GFS and HDFS style systems usually provide:

- **Strong metadata consistency**: One active metadata server orders every namespace change
- **Relaxed data consistency for concurrent writers**: Concurrent writes to the same region may interleave, and failed writes can leave regions inconsistent across replicas

Practical implications:

- A single writer appending to a file is well supported
- Concurrent writers to the same file region need coordination in the application
- HDFS is write-once in practice. A file is visible as written once it is closed, and readers may not see an in-progress block until then

This is not a POSIX file system, and applications must be written for its weaker guarantees.

## The metadata server

The metadata layer is the critical control point, and metadata scaling is usually harder than data scaling.

High availability:

- An active metadata server with a hot standby. In HDFS, both share an edit log through a quorum of journal nodes, and a coordination service handles failover
- Checkpointing: The namespace image is periodically saved, and the edit log since the checkpoint is replayed on restart

Scaling:

- **Federation**: Several independent metadata servers, each owning part of the namespace
- **Bigger blocks and fewer files**: Every file and block costs memory on the metadata server, so the cheapest scaling lever is to keep the object count down

### The small-files problem

Because the metadata server keeps every file and block in memory, the number of files, not their total size, is what runs out first. As a rough rule each file, directory, and block costs on the order of 150 bytes of NameNode heap.

```plaintext
1 PB as 128 MB files   ~8 million files    a few GB of metadata, fine
1 PB as 1 MB files     ~1 billion files    hundreds of GB of metadata, does not fit
```

Millions of tiny files also make batch jobs slow, since each file becomes its own task and its own metadata lookup. The fixes are to pack small files into larger container files (sequence files, Parquet, archives), to compact them in a periodic job, or to store small objects in an object store or database instead.

## DFS vs object storage

Most new systems in the cloud use [object storage](./11-object-storage.md) where an on-premises design would have used a DFS. The two overlap but make different promises.

| Aspect            | Distributed file system (HDFS)              | Object storage (S3 style)                               |
| ----------------- | ------------------------------------------- | ------------------------------------------------------- |
| Namespace         | Hierarchical directories, renames are cheap | Flat keys with prefixes, a "rename" is copy plus delete |
| Mutation          | Append to files                             | Replace whole objects                                   |
| Access            | File system client, cluster-local           | HTTP API from anywhere                                  |
| Compute placement | Co-located with storage for data locality   | Separated, data is read over the network                |
| Scaling limit     | Metadata server memory                      | Effectively unlimited, managed by the provider          |
| Operations        | You run the cluster                         | Fully managed                                           |

The cloud shift away from DFS happened because networks became fast enough that data locality matters less, and separating compute from storage lets each scale and be paid for independently.

## Design guidelines

- Optimize for large sequential reads and writes unless the requirements say otherwise
- Choose the block size from the workload. Too small bloats metadata, and too large hurts load balancing and parallelism
- Use rack-aware replication for hot data and erasure coding for cold data
- Keep the file count down by packing small files
- Monitor under-replicated blocks, storage node health, metadata server heap, and failover health
- Keep the metadata path and the bulk data path separate in the architecture discussion

## Interview talking points

- Draw the control plane (metadata server) and the data plane (storage nodes) explicitly, and say that data never flows through the metadata server.
- Explain chunking, the replication factor, and re-replication after a node is lost.
- Walk the write path: a lease picks the primary, data flows down a pipeline, and the primary orders the commit.
- Mention rack-aware placement and erasure coding when durability or storage cost comes up.
- Explain why append-only, large-file workloads fit and small random writes do not, and name the small-files problem.
- When the interviewer asks "why not S3?", compare against object storage on namespace, mutation, data locality, and operations.

## Reference materials

- [The Google File System (GFS Paper, 2003)](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)
- [Apache Hadoop HDFS Architecture Guide](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [MapReduce Paper (data locality context)](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)
