---
title: PostgreSQL
parent: "[Technologies](README.md)"
status: preview-summary
---

# PostgreSQL

> ⚠️ HelloInterview's full Postgres deep-dive is paywalled. This page distills the public preview plus general-knowledge guidance.

## What it is

The default OLTP database for almost any system. ACID, joins, MVCC, rich indexing (B-tree, hash, GIN, GiST, BRIN), JSONB for semi-structured data, full-text search via `tsvector`. "The most beloved database" in developer surveys; "complex relationships, mixed consistency needs, and search capabilities" all fit.

## Use it for

- **Multi-step atomic operations** (e.g. DM thread creation, payment + inventory).
- **Referential integrity** requirements.
- **Complex relational data** with clear schemas.
- **Mixed workloads** — transactional + light analytical via materialized views.
- **Light full-text search** — `tsvector` + GIN; cheaper than [elasticsearch](elasticsearch.md) for small/rarely-changing data.
- **Geospatial** — PostGIS extension.

## When to consider alternatives

- **Extreme write throughput beyond a single primary.** Sharding Postgres is doable (Citus, Vitess) but operationally heavy; consider [cassandra](cassandra.md) / [dynamodb](dynamodb.md).
- **Schema-on-read at scale.** Document or wide-column.
- **Multi-petabyte ad-hoc analytics.** Data warehouse, not OLTP.
- **"NoSQL scales better than PostgreSQL" is an oversimplification needing nuance** — qualify by access pattern, not folklore.

## Operational gotchas

- **MVCC bloat** — long-running transactions block vacuum; tune autovacuum.
- **Connection scaling** — use PgBouncer at scale; raw connection pool is expensive.
- **Replication lag** on read replicas — bound your read-after-write expectations.
- **B-tree default**; use partial indexes for filter-heavy queries; expression indexes for computed columns.
- **JSONB**: powerful, but indexes on deeply nested fields can be tricky.
- **Logical replication** for cross-region or CDC; **streaming replication** for HA.

## CAP position

CP. Strong consistency on the primary; replicas eventually consistent.

## Alternatives

- **MySQL / MariaDB** — similar OLTP shape; widely deployed.
- **CockroachDB / Spanner** — horizontal scale + strong consistency.
- **Aurora Postgres** — managed Postgres on AWS with up to 256 TB storage.

## See also

- [data-modeling](../concepts/data-modeling.md) · [db-indexing](../concepts/db-indexing.md) · [cap-theorem](../concepts/cap-theorem.md)
- [Ticketmaster](../examples/ticket-booking.md) (Postgres as source of truth for inventory)
