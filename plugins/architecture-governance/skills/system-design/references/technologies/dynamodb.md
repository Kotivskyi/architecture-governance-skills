---
title: DynamoDB
parent: "[Technologies](README.md)"
---

# DynamoDB

## What it is

AWS's managed serverless key-value/document store. **Tables** hold **items** (rows) made of **attributes**. Each item has a **partition key** (hashed for placement) and optionally a **sort key** (range queries inside a partition). Schema is per-item except for the keys. Under the hood: hash partitioning + B-trees inside each partition.

## Secondary indexes

- **GSI (Global Secondary Index)** — different partition key, separate storage, **eventually consistent only**.
- **LSI (Local Secondary Index)** — same partition key, alternative sort key, must be defined at table creation, supports strong consistency.

## Use it for

- **High-volume, low-latency key-value or item-pattern access.**
- **Serverless apps** that want auto-sharding without operating a cluster.
- **Multi-region active-active** via Global Tables.
- **Change data capture** through DynamoDB Streams to Lambda, OpenSearch, or analytics.

## Don't use it for

- **Complex queries, joins, or ad-hoc aggregations.**
- **Workloads where you'd need many GSIs to cover access patterns** — that's a relational fit.
- **Vendor-neutral systems** — DynamoDB is AWS-only.
- **Massive sustained writes where cost matters.** Per-partition: ~3,000 RCUs and ~1,000 WCUs.

## Operational gotchas

- **Hot partitions** — same problem as [Cassandra](cassandra.md); hash partitioning doesn't fix skew. See [sharding](../concepts/sharding.md#hot-keys-hotspots).
- **400 KB item size cap.**
- **GSIs are eventually consistent.** Plan for it in read paths.
- **Provisioned vs on-demand.** Provisioned (with auto scaling) is cheaper for predictable load; on-demand absorbs spikes at higher unit cost.
- **Strong reads cost 2x.** 1 RCU per 4 KB instead of 0.5.
- **Projections don't reduce read cost.** The full item is still read from storage.
- **Single-table design** is the canonical pattern: pack multiple entity types into one table with carefully composed keys. Powerful, but hard to evolve.
- **DAX** is the in-memory cache for DynamoDB (microsecond latency) but doesn't cache strongly consistent reads.

## CAP position

AP by default (multi-AZ eventually consistent). CP available via strongly-consistent reads or transactions.

## Alternatives

- **[cassandra](cassandra.md) / ScyllaDB** — similar semantics self-hosted or off AWS.
- **MongoDB** — richer document queries and secondary indexes.
- **[PostgreSQL](postgresql.md)** — joins, transactions, constraints.
- **Spanner / CockroachDB** — horizontal scale + strong consistency + SQL.

## See also

- [sharding](../concepts/sharding.md) · [consistent-hashing](../concepts/consistent-hashing.md) · [cap-theorem](../concepts/cap-theorem.md)
- [News Feed](../examples/social-feed.md) (precomputed feed table on DynamoDB)
