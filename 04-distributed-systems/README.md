# Distributed Systems

Spreading data and decisions across machines: where data lives and how it is copied, what readers can observe, how time and identity work without a shared clock, and how nodes agree.

## Contents

### Placing and copying data

| Topic                                                        | Key Concepts                                                                                          |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| [Hashing](./01-hashing.md)                                   | Cryptographic vs non-cryptographic hashing, consistent hashing, virtual nodes, rendezvous hashing     |
| [Database Replication](./02-database-replication.md)         | Sync vs async replication, single leader, multi-leader, leaderless quorums, failover, replica lag     |
| [Database Partitioning](./03-database-partitioning.md)       | Partition-key design, hash, range, and directory partitioning, routing, secondary indexes, resharding |
| [Multi-Region Replication](./04-multi-region-replication.md) | Active-passive vs active-active, RPO and RTO, home regions, conflict resolution, split-brain          |

### Consistency, time, and identity

| Topic                                                | Key Concepts                                                                                          |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [Consistency Models](./05-consistency-models.md)     | Linearizability, sequential, causal, and eventual consistency, session guarantees, read-your-writes   |
| [CAP and PACELC](./06-cap-and-pacelc.md)             | The choice during a partition, CP vs AP, latency vs consistency when there is no partition            |
| [Clocks and Ordering](./07-clocks-and-ordering.md)   | Clock skew, last-writer-wins pitfalls, Lamport clocks, vector clocks, hybrid logical clocks, TrueTime |
| [Unique ID Generation](./08-unique-id-generation.md) | Auto-increment, ticket servers, ID ranges, UUIDv4 vs UUIDv7, Snowflake IDs, short IDs                 |

### Coordination

| Topic                                              | Key Concepts                                                                                    |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Concurrency Control](./09-concurrency-control.md) | Locks, semaphores, CAS, deadlock, isolation levels, MVCC, write skew, optimistic vs pessimistic |
| [Leader Election](./10-leader-election.md)         | Leader-follower, majority-vote vs lease-based election, split-brain, fencing tokens             |
| [Consensus](./11-consensus.md)                     | Majority quorums, Paxos and Raft, log replication, state-machine replication                    |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
