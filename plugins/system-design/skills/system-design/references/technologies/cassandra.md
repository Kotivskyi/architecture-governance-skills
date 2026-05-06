---
title: Cassandra
parent: "[Technologies](README.md)"
---

# Cassandra

## What it is

A distributed **wide-column** store. Data lives in keyspaces and tables; rows can have different columns. **Primary key** = **partition key** (decides which node owns the row, via [consistent hashing](../concepts/consistent-hashing.md) on a token ring with virtual nodes) plus optional **clustering keys** (sort order within a partition). Nodes peer-gossip cluster state; seed nodes anchor the gossip mesh. Writes are LSM-tree-based (memtable → SSTable → background compaction).

## Use it for

- **High write throughput** — append-only LSM writes scale linearly with nodes.
- **Availability-first systems** — tunable consistency (`ONE`, `QUORUM`, `ALL`) and multi-DC replication.
- **Wide / sparse / evolving schemas** — column sets can vary per row.
- **Known query patterns at scale** — Discord messages, Ticketmaster ticket browsing.

## Don't use it for

- **JOINs / referential integrity** — there are none.
- **ACID transactions / strong consistency** — eventual by default; lightweight transactions exist but are expensive.
- **Ad-hoc analytics** — you must design tables per query; aggregations and exploration are painful.

## Operational gotchas

- **Query-first modeling.** You denormalize per access pattern. If patterns change, you re-model and backfill.
- **Hot partitions.** A single noisy partition (a busy Discord channel) destroys tail latency. Add **bucketing** to the partition key (Discord's solution: 10-day buckets).
- **Tombstones.** Deletes are markers; until compaction runs they bloat partitions and slow reads.
- **Repairs and hinted handoffs.** Hints catch short outages; long-offline nodes need anti-entropy repair or rebuild.
- **Consistency tuning.** `QUORUM` reads + `QUORUM` writes give read-your-writes; weaker levels trade safety for latency.

## CAP position

AP by default; tunable toward CP via consistency levels and replica counts.

## Alternatives

- **PostgreSQL/MySQL** — joins, transactions, strong consistency.
- **DynamoDB** — similar shape, no ops, on AWS.
- **Elasticsearch / data warehouse** — when ad-hoc aggregation is the actual need.
- **HBase / ScyllaDB** — same family; ScyllaDB is a C++ rewrite trading ops simplicity for raw performance.

## See also

- [sharding](../concepts/sharding.md) · [consistent-hashing](../concepts/consistent-hashing.md) · [cap-theorem](../concepts/cap-theorem.md)
- [scaling-writes](../patterns/scaling-writes.md)
- [dynamodb](dynamodb.md) (managed sibling)
