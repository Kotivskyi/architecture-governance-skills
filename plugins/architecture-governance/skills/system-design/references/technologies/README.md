---
title: Technologies
parent: "[System Design Wiki](../README.md)"
---

# 🛠️ Technologies

A "when to use what" reference. Each tech earns its keep by being **narrow** — pick the right narrowness, and have a primary store from which the specialists project.

## Decision cheatsheet

| Technology | Best for | Avoid when | Key trade-off |
|---|---|---|---|
| [Redis](redis.md) | Caching, leaderboards, rate limiting, distributed locks, ephemeral pub/sub, geo lookups | Durability, larger-than-RAM, cross-key transactions | μs latency vs in-memory cost / weak durability |
| [Elasticsearch](elasticsearch.md) | Full-text search, log analytics, faceted filtering, geospatial | Primary store, write-heavy OLTP, strong consistency, <100k docs | Search power vs reindex pain / eventual consistency |
| [Kafka](kafka.md) | Durable event log, stream processing, fan-out, replay | Exactly-once without idempotent consumers, payloads >1 MB | Throughput + replay vs partition-design effort |
| [API gateway](api-gateway.md) | Single ingress: routing, auth, rate limiting, TLS termination | Monoliths, "do everything" gateways, single-client apps | Cross-cutting concerns vs extra hop / config sprawl |
| [Cassandra](cassandra.md) | High-write availability-first wide-column with known queries | JOINs, ACID, ad-hoc analytics | Linear write scale vs query-first modeling |
| [DynamoDB](dynamodb.md) | Managed serverless KV/document, predictable access | Complex queries / joins / many GSIs needed | Operational simplicity vs AWS lock-in |
| [Time-series DB](time-series-databases.md) | Metrics, IoT, observability, financial ticks | High-cardinality dimensions, complex cross-series aggregations | Compression + windowed queries vs cardinality limits |
| [PostgreSQL](postgresql.md) | Default OLTP — ACID, joins, mixed workloads | Extreme write throughput beyond a single primary | Universal fit vs scale ceiling |

## Picking flow

- **"Fast reads in front of a slow store."** [redis](redis.md). Memcached if pure caching is enough.
- **"Full-text search or faceted filtering."** [elasticsearch](elasticsearch.md) projected from a primary store. Postgres full-text if small or rarely-changing.
- **"Durable async between services with replay."** [kafka](kafka.md). SQS for managed queue + DLQ. RabbitMQ for richer routing at smaller scale.
- **"Single ingress for many microservices."** [api-gateway](api-gateway.md). Add a service mesh for east-west; consider a BFF per client surface.
- **"Huge write throughput, availability over consistency, known queries."** [cassandra](cassandra.md). [dynamodb](dynamodb.md) if you want managed/serverless on AWS.
- **"Metrics or IoT at firehose rates."** [time-series-databases](time-series-databases.md). Prometheus for in-cluster, InfluxDB for general TSDB, TimescaleDB for SQL+joins.
- **"Joins, transactions, or ad-hoc queries."** [postgresql](postgresql.md) and project hot paths into specialty stores.

## See also

- [Patterns](../patterns/README.md) — what each tech implements
- [Worked examples](../examples/README.md) — these techs in combination
- [CAP positions](../concepts/cap-theorem.md) — every choice is a CAP statement
