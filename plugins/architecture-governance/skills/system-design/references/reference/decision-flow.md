---
title: Decision Flow Cheat-sheet
parent: "[Quick Reference](README.md)"
---

# Decision Flow

The whole framework as one flowchart.

```
1. What are 3 functional requirements?           (prioritize, drop the rest)
   → [01-requirements](../framework/01-requirements.md)
2. What 3–5 NFRs, each with a number?            (latency, scale, durability, consistency, security)
   → [01-requirements](../framework/01-requirements.md) · [numbers-to-know](numbers-to-know.md)
3. What are 2–5 core entities?
   → [02-core-entities](../framework/02-core-entities.md)
4. What's the API surface?                       (REST default; auth via token, never body)
   → [03-api-design](../framework/03-api-design.md)
5. Pipeline-shaped? If yes, name the stages.
   → [04-data-flow](../framework/04-data-flow.md)
6. Draw the simplest end-to-end design.
   → [05-high-level-design](../framework/05-high-level-design.md)
7. Endpoint by endpoint, walk request → response.
8. Now harden:
   - Read-heavy?     → cache → replicas → CDN → (then maybe shard)
                       → [scaling-reads](../patterns/scaling-reads.md)
   - Write-heavy?    → batching → async → shard (with consistent hashing)
                       → [scaling-writes](../patterns/scaling-writes.md)
   - Real-time?      → polling → SSE → WebSockets, only as needed
                       → [realtime-updates](../patterns/realtime-updates.md)
   - Contention?     → DB locks → OCC → Redis NX-EX → queue serialization
                       → [dealing-with-contention](../patterns/dealing-with-contention.md)
   - Long-running?   → enqueue + job ID + status endpoint
                       → [long-running-tasks](../patterns/long-running-tasks.md)
   - Large blobs?    → S3 + presigned URLs + CDN, metadata in DB
                       → [large-blobs](../patterns/large-blobs.md)
   - Multi-step?     → workflow engine for cross-service flows
                       → [multi-step-processes](../patterns/multi-step-processes.md)
   - Search?         → CDC → Elasticsearch projection from primary store
                       → [elasticsearch](../technologies/elasticsearch.md)
   - Geo?            → Redis GEO / PostGIS / Elasticsearch geo (only if dataset is non-trivial)
                       → [redis](../technologies/redis.md)
   - Aggregation?    → stream + windowed processor + idempotent sink + batch reconciliation
                       → [ad-click-aggregator](../examples/ad-click-aggregator.md)
9. State the trade-offs out loud.
   → [cap-theorem](../concepts/cap-theorem.md)
10. Verify each NFR against the final design.
   → [06-deep-dives](../framework/06-deep-dives.md)
```

## Picking infrastructure (one-liners)

- **Fast reads in front of a slow store** → [Redis](../technologies/redis.md)
- **Search / faceted filtering** → [Elasticsearch](../technologies/elasticsearch.md) from a primary store
- **Durable async with replay** → [Kafka](../technologies/kafka.md); SQS for managed queue+DLQ
- **Single ingress** → [API gateway](../technologies/api-gateway.md)
- **High writes, availability-first, known queries** → [Cassandra](../technologies/cassandra.md) or [DynamoDB](../technologies/dynamodb.md)
- **Metrics / IoT** → [TSDB](../technologies/time-series-databases.md)
- **Joins / transactions / ad-hoc** → [Postgres](../technologies/postgresql.md)

## See also

- [🧭 Framework](../framework/README.md)
- [anti-pattern-checklist](anti-pattern-checklist.md)
