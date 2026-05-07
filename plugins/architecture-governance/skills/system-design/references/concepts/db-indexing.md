---
title: Database Indexing
parent: "[Core Concepts](README.md)"
status: preview-only
---

# Database Indexing

> ⚠️ HelloInterview's full DB Indexing page is paywalled. This page distills the public preview only.

## TL;DR

An index trades disk + write cost for read speed. Add it for **frequent read patterns**; avoid on **write-heavy, low-read** tables and tiny tables where a sequential scan is faster anyway.

## Index types

### B-tree (the default)

- Self-balancing tree with multiple children per node.
- Each node sized to fit a single disk page (typically 8 KB).
- Maintains sorted order — efficient for both **equality** and **range** queries.
- Used by PostgreSQL, MongoDB, and most databases as the default.

### LSM tree

- Designed for write-heavy workloads (metric ingestion, time-series).
- Memtable → SSTable → background compaction.
- Used by [Cassandra](../technologies/cassandra.md), [DynamoDB](../technologies/dynamodb.md) (effectively), RocksDB, and most TSDBs.

### Hash

- O(1) lookup for equality.
- No range queries.

### Inverted index

- Maps tokens → documents containing them.
- Foundation of [Elasticsearch](../technologies/elasticsearch.md) / Lucene.

### Geospatial

- Geohash, quadtree, or R-tree.
- Used by Postgres + PostGIS, [Redis GEO](../technologies/redis.md), [Elasticsearch](../technologies/elasticsearch.md) geo queries.

## When to add an index

- Frequent read workload on the indexed column(s).
- Endpoint-implied: `GET /users/{id}/posts` ⇒ index on `posts.user_id`. See [data-modeling](data-modeling.md).
- Composite indexes aligned to the dominant query (e.g. `(user_id, created_at)` for chronological feeds).

## When NOT to add an index

- Tables with frequent writes but rare reads (logs).
- Small tables (few hundred rows) — sequential scan is faster.
- Indexing every column — write amplification with no read payoff.

## Trade-offs

- **Storage cost** — nearly as much disk space as the original data.
- **Write penalty** — each write updates every relevant index.
- **Memory** — modern DBs manage this, but monitoring matters.

## Optimization patterns

- **Composite index** — multiple columns; useful when queries filter on the leading prefix.
- **Covering index** — the index alone has all columns the query needs (an "index-only scan"); avoids touching the heap.

## Pitfalls

- "I'll add an index on every column." This is the textbook write-amplification mistake.
- Indexing columns with very low cardinality (booleans, enum-of-3) — the index isn't selective.
- Forgetting the index for a feature you only added later — slow tail latency.

## See also

- [data-modeling](data-modeling.md) — schema for read- vs write-heavy
- [caching](caching.md) — caching often replaces an even-better index, but doesn't excuse a missing one
- [PostgreSQL](../technologies/postgresql.md) — B-tree by default; partial and expression indexes
- [Elasticsearch](../technologies/elasticsearch.md) — inverted index in production
