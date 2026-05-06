---
title: Anti-pattern Checklist
parent: "[Quick Reference](README.md)"
---

# Anti-pattern Checklist

When reviewing a design (your own or someone else's), scan for these. Each item links to the wiki page that explains the right approach.

## Requirements / framing

- [ ] Functional requirements are unprioritized or > 3 — see [01-requirements](../framework/01-requirements.md)
- [ ] Non-functional requirements have no numbers — see [01-requirements](../framework/01-requirements.md)
- [ ] Capacity math was done but never used — see [pitfalls](../framework/pitfalls.md)

## API / security

- [ ] User identity is taken from a request body — see [03-api-design](../framework/03-api-design.md)
- [ ] Custom verbs glued onto REST URLs (`/getEvents`) — see [api-design](../concepts/api-design.md)
- [ ] Retries on non-idempotent endpoints without an idempotency key — see [api-design](../concepts/api-design.md)

## Architecture

- [ ] Caches/queues/shards added without a measured bottleneck — see [05-high-level-design](../framework/05-high-level-design.md)
- [ ] Same DB picked because "I need scale" or "I need relationships" — see [data-modeling](../concepts/data-modeling.md)
- [ ] Cache strategy named without key, structure, eviction, or invalidation — see [caching](../concepts/caching.md)
- [ ] Queue used to hide a permanent capacity shortfall — see [scaling-writes](../patterns/scaling-writes.md)
- [ ] Load balancers drawn in front of every internal service — see [05-high-level-design](../framework/05-high-level-design.md)

## Real-time / contention

- [ ] WebSockets chosen before HTTP polling/SSE was ruled out — see [realtime-updates](../patterns/realtime-updates.md)
- [ ] WebRTC for a non-peer-to-peer system — see [networking](../concepts/networking.md)
- [ ] Long-held interactive DB row locks (>1 s) — see [dealing-with-contention](../patterns/dealing-with-contention.md)
- [ ] Cron-only expiration for time-bounded reservations — see [ticket-booking](../examples/ticket-booking.md)
- [ ] In-process locks for cross-instance concurrency — see [dealing-with-contention](../patterns/dealing-with-contention.md)

## Sharding / scale

- [ ] Distributed transaction (2PC) instead of saga — see [multi-step-processes](../patterns/multi-step-processes.md)
- [ ] Sharding on a low-cardinality or skewed key — see [sharding](../concepts/sharding.md)
- [ ] Time-range sharding for write-heavy data — see [data-modeling](../concepts/data-modeling.md)
- [ ] Hot-key cache sharded by the hot key — see [social-feed](../examples/social-feed.md)
- [ ] Synchronous fan-out for "celebrity" entities — see [social-feed](../examples/social-feed.md)

## Storage / data

- [ ] HTML / large blobs in queue messages — see [web-crawler](../examples/web-crawler.md)
- [ ] Elasticsearch as primary store of record — see [elasticsearch](../technologies/elasticsearch.md)
- [ ] DynamoDB with many GSIs — see [dynamodb](../technologies/dynamodb.md)
- [ ] Cassandra for ad-hoc analytics — see [cassandra](../technologies/cassandra.md)
- [ ] Time-series tag with high-cardinality dimension (user ID, session ID) — see [time-series-databases](../technologies/time-series-databases.md)

## Streaming / state

- [ ] Streaming pipeline without idempotent sinks — see [ad-click-aggregator](../examples/ad-click-aggregator.md)
- [ ] Streaming pipeline without batch reconciliation — see [ad-click-aggregator](../examples/ad-click-aggregator.md)
- [ ] Retry timers / locks held in process memory across restarts — see [web-crawler](../examples/web-crawler.md)

## See also

- [strong-vs-weak-signals](../framework/strong-vs-weak-signals.md)
- [pitfalls](../framework/pitfalls.md)
- [cross-cutting-lessons](../cross-cutting-lessons.md)
