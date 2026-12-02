# Distributed Systems

Spreading data and decisions across machines: placement, replication, consistency, and coordination.

## Contents

| Topic                                                        | Key Concepts                                                                                                             |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| [Hashing](./01-hashing.md)                                   | Cryptographic vs non-cryptographic hashing, consistent hashing, virtual nodes                                            |
| [Database Replication](./02-database-replication.md)         | Sync vs async replication, quorum reads/writes, failover, replica lag, CDC                                               |
| [Database Partitioning](./03-database-partitioning.md)       | Partition-key design, hash/range/directory partitioning, resharding                                                      |
| [Multi-Region Replication](./04-multi-region-replication.md) | Active-active vs active-passive, RPO/RTO, geo-partitioning, split-brain                                                  |
| [CAP and PACELC Theorems](./05-cap-and-pacelc-theorems.md)   | CAP theorem, PACELC, CP vs AP trade-offs, tunable/eventual consistency                                                   |
| [Concurrency Control](./06-concurrency-control.md)           | Threads to transactions: locks, semaphores, CAS, deadlock, isolation levels, MVCC, write skew, optimistic vs pessimistic |
| [Leader Election](./07-leader-election.md)                   | Leader-follower pattern, majority-vote vs lease-based election, split-brain, fencing                                     |
| [Consensus](./08-consensus.md)                               | Quorums, Paxos vs Raft, log replication, state-machine replication                                                       |

---

**Tip**: Each topic includes a reference materials section with curated external resources for deeper exploration.
