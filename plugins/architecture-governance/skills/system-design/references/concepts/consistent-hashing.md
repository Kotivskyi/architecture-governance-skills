---
title: Consistent Hashing
parent: "[Core Concepts](README.md)"
---

# Consistent Hashing

## TL;DR

Solves the "naive `% N` reshuffles everything" problem from [sharding](sharding.md). Place keys and nodes on a **hash ring** (typically 0 to 2³² − 1); a key belongs to the next node clockwise. Adding or removing a node only moves the slice between that node and its neighbor. **Virtual nodes** spread each physical node across many ring positions for even partitioning and graceful failure handling.

## When you need it

- Designing a distributed cache, distributed database, or distributed message broker from scratch.
- Adding/removing nodes online without remapping nearly the entire keyspace.

## When you don't

- Using DynamoDB / Cassandra / Redis Cluster — they handle this internally. "When designing a system using DynamoDB, Cassandra, etc you typically just need to mention that these systems use consistent hashing (or a form of it) under the hood."
- A fixed-slot scheme (Redis Cluster's hash slots) is simpler and the operational team prefers explicit slot ownership.

## How it fails

- **Hot keys still hot.** The ring evens out *key distribution*, not *traffic distribution*. A Taylor Swift event still gets 100x reads on the same node.
- **Imbalance without virtual nodes.** Ranges between nodes vary widely; one node ends up with much more load.
- **Failure inheritance.** Without virtual nodes, the clockwise neighbor of a failed node absorbs *all* its load.
- **Replication is separate.** "Consistent hashing tells you where data should live, but it doesn't magically teleport terabytes of data when a node goes down."

## Mitigation playbook for hot spots

- Read replicas for popular keys.
- **Key-space salting** (append a random suffix so a hot key splits across nodes).
- Adaptive rebalancing (operationally heavy).

## Key distinction

> "Virtual nodes prevent structural imbalance (uneven key distribution), while replication and key salting prevent workload imbalance (uneven traffic)."

## Trade-offs / pitfalls

- Conflating "we use consistent hashing" with "we have no hot spots" — different problems.
- Calling fixed-slot schemes "consistent hashing." The term gets used loosely.
- Forgetting that planned membership changes are the only thing that triggers data movement; failure handling is replication's job.

## Numbers worth remembering

- Removing one node out of four ≈ ~15% of keys remap (just that node's arc), versus ~all of them under naive `% N`.
- Real systems use 100–256 virtual nodes per physical node — quote the principle, not a magic number.

## See also

- [sharding](sharding.md) (this is the partitioning math behind it)
- [cassandra](../technologies/cassandra.md) — virtual nodes + consistent hashing in production
- [dynamodb](../technologies/dynamodb.md) — hash partitioning with automatic splits
- [caching](caching.md) — Redis cluster slot model
