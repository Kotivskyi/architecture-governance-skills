---
title: Elasticsearch
parent: "[Technologies](README.md)"
---

# Elasticsearch

## What it is

> "A high-level orchestration framework for Apache Lucene."

Core data structure: the **inverted index** (term → documents containing it). Documents live in **indices**, split into **shards** (each a Lucene index) made of **immutable segments**. **Doc values** (columnar) power sorting and aggregations. Replicas add availability and per-shard read throughput.

## Use it for

- **Full-text search** — products, articles, jobs, listings.
- **Log and observability analytics** (the classic ELK / EFK stack).
- **Faceted, multi-field filtering** with aggregations.
- **Geospatial queries** via `geo_point` and `geo_shape`.

## Don't use it for

- **Your primary database.** "It's usually not a good idea to use Elasticsearch as your database." Keep an authoritative store and project into ES.
- **Write-heavy workloads.** Optimized for read-heavy; updates soft-delete and re-add documents.
- **Strong consistency.** Refresh interval gates visibility (default ~1 s).
- **Tiny datasets (<100k docs) or rarely-changing data** — Postgres full-text is cheaper.
- **Highly relational data** — denormalize aggressively or pick another store.

## Operational gotchas

- **Segment merges** — soft-deleted docs only disappear during merges; periodic I/O tax.
- **Mapping rigidity** — every field eats memory; type changes usually mean a full **reindex**, an expensive operation that often needs blue/green index aliases.
- **Refresh interval** — trades search freshness for indexing throughput.
- **Sync burden** — keeping ES aligned with the source of truth via CDC, outbox, or dual-write. The main place teams cut corners and regret it.

## CAP position

AP by default. Replicas are eventually consistent.

## Alternatives

- **PostgreSQL full-text / `pg_trgm`** — under ~100k docs or when you need joins and search in one place.
- **Cassandra / DynamoDB** — when the workload is write-heavy and search is secondary.
- **Specialized TSDBs** — for metrics where ES would be overkill.
- **OpenSearch** — drop-in fork; choose based on licensing.

## See also

- [db-indexing](../concepts/db-indexing.md) — inverted index
- [data-modeling](../concepts/data-modeling.md) — projection from primary store
- [Ticketmaster](../examples/ticket-booking.md) (CDC → ES for search)
