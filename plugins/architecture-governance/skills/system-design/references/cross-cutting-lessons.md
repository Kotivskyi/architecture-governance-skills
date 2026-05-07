---
title: Cross-cutting Lessons
parent: "[System Design Wiki](README.md)"
---

# 🪡 Cross-cutting Lessons

Patterns and instincts that show up across two or more [worked examples](examples/README.md) and represent the highest-leverage mental moves.

## 1. Use a queue when producer rate is bursty and consumer rate is variable

SQS in the [crawler](examples/web-crawler.md), SQS for [News Feed](examples/social-feed.md) fan-out, [Kafka](technologies/kafka.md) for [Uber](examples/ride-matching-uber.md) ride requests, Kafka/Kinesis for [ad clicks](examples/ad-click-aggregator.md). The queue is also where retry, backoff, and replay live. See [long-running-tasks](patterns/long-running-tasks.md).

## 2. Choose the shard / partition key by access pattern, not by entity identity

[News Feed](examples/social-feed.md) replicates hot post caches instead of sharding by `postId`; [Ad Aggregator](examples/ad-click-aggregator.md) salts `adId` for hot ads; [Uber](examples/ride-matching-uber.md) shards location data geographically. The bad default is "shard by primary key." See [sharding](concepts/sharding.md).

## 3. Reservation-with-TTL is the default contention primitive

[Ticketmaster](examples/ticket-booking.md) (seats), [Uber](examples/ride-matching-uber.md) (driver acceptance window). [Redis](technologies/redis.md) `SET … NX EX` is the workhorse. DB row locks held for human-time durations are an anti-pattern in both. See [dealing-with-contention](patterns/dealing-with-contention.md).

## 4. Split read and write paths when the ratio is asymmetric

[Bitly](examples/url-shortener-bitly.md) (1000:1), [Ticketmaster](examples/ticket-booking.md) (100:1), [News Feed](examples/social-feed.md) (read-heavy). Different services, different scaling profiles, different data stores ([Elasticsearch](technologies/elasticsearch.md) for search, [Redis](technologies/redis.md) for hot reads, OLAP for aggregate reads). See [scaling-reads](patterns/scaling-reads.md).

## 5. Eventual consistency is fine for *signals*; strong consistency only for *decisions*

[Uber](examples/ride-matching-uber.md): location is eventual, matching is strong. [Ad clicks](examples/ad-click-aggregator.md): per-click record is eventual via streaming, but daily totals are reconciled via batch. [News Feed](examples/social-feed.md): 1-minute staleness is explicitly accepted. See [cap-theorem](concepts/cap-theorem.md).

## 6. Cache topology mirrors access distribution

Replicate hot keys ([News Feed](examples/social-feed.md) posts), shard cold ones; use edge caches for globally-popular reads ([Bitly](examples/url-shortener-bitly.md) redirects); cache rarely-changing metadata with long TTLs ([Ticketmaster](examples/ticket-booking.md) events). See [caching](concepts/caching.md).

## 7. Push work to the client when durability is cheap to lose

[Uber](examples/ride-matching-uber.md)'s adaptive update interval; [Bitly](examples/url-shortener-bitly.md)'s browser-cached 302 (and the deliberate avoidance of a cacheable 301). See [realtime-updates](patterns/realtime-updates.md).

## 8. Idempotency at the sink is what makes "exactly once" real

[Ad Aggregator](examples/ad-click-aggregator.md)'s SUM upserts; [Ticketmaster](examples/ticket-booking.md)'s idempotent Stripe webhook handlers; [Bitly](examples/url-shortener-bitly.md)'s UNIQUE constraint backstopping the Redis counter. Treat upstream guarantees as best-effort; make the sink the proof. See [api-design](concepts/api-design.md).

## 9. Reject the "one DB per service" dogma when transactions cross services

[Ticketmaster](examples/ticket-booking.md) shares Postgres across Event/Search/Booking because ACID across them is non-negotiable. Don't apply microservice boilerplate where the data model demands joins.

## 10. Start with concrete throughput math; the architecture falls out of it

Every problem opened with a specific number — 600k redirects/sec, 10M concurrent users, 2M location writes/sec, 10B pages, 10k clicks/sec — and that single number eliminated whole branches of the design tree. **Pin the number first, design second.**

## See also

- [All worked examples](examples/README.md)
- [decision-flow](reference/decision-flow.md) · [anti-pattern-checklist](reference/anti-pattern-checklist.md)
