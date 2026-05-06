---
title: Redis
parent: "[Technologies](README.md)"
---

# Redis

## What it is

An in-memory key-value store with a single-threaded event loop and a rich library of data structures: strings, hashes, lists, sets, sorted sets, streams, bloom filters, geospatial indexes, HyperLogLog. Mental model: **a remote programmable data structure server**. Cluster shards by hash slot; clients cache the slot-to-node mapping.

> "The way you organize the keys will be the way you organize your data and scale your Redis cluster."

## Use it for

- **[Caching](../concepts/caching.md)** with TTL-based eviction.
- **Leaderboards / "top N"** via sorted sets (log-time inserts, range reads).
- **Rate limiting** — fixed-window with `INCR`/`EXPIRE`, sliding-window with sorted sets + Lua.
- **Distributed locks** — `SET key value NX EX <seconds>`; **Redlock** with **fencing tokens** for stronger guarantees. See [dealing-with-contention](../patterns/dealing-with-contention.md).
- **Proximity / geospatial search** — `GEOADD` / `GEOSEARCH` (geohash internally).
- **Event sourcing and consumer groups** — Redis Streams (`XADD`, `XREADGROUP`, `XCLAIM`).
- **Ephemeral pub/sub** — `SPUBLISH` / `SSUBSCRIBE` for chat, presence, live UI updates.

## Don't use it for

- **Source-of-truth durability.** AOF helps but doesn't match a relational DB. Use **AWS MemoryDB** if you need Redis APIs with disk durability.
- **Reliable message delivery.** Pub/Sub is at-most-once — offline subscribers miss messages. Use [kafka](kafka.md) for durable fan-out.
- **Cross-key transactions across nodes.**
- **Datasets larger than RAM.**

## Operational gotchas

- **Hot keys** — uneven traffic concentrates on one node. Mitigate with client-side caching, key-splitting/randomization, or read replicas.
- **Single-threaded core** — fast until one node saturates. Scale via sharding by careful key design.
- **Cluster is "surprisingly basic."** Misrouted commands trigger `MOVED` redirects.
- **Persistence options trade durability for throughput** (RDB snapshots vs AOF append-only file vs a mix).

## CAP position

AP by default; CP-leaning with carefully tuned `WAIT` / `min-replicas-to-write`.

## Alternatives

- **Memcached** — pure caching, simpler ops.
- **AWS MemoryDB** — Redis API with disk-backed durability.
- **DynamoDB** — serverless KV.
- **Kafka / RabbitMQ** — durable, replayable messaging.
- **Relational DB** — when you actually need ACID and joins.

## See also

- [caching](../concepts/caching.md) · [dealing-with-contention](../patterns/dealing-with-contention.md) · [realtime-updates](../patterns/realtime-updates.md)
- [Bitly](../examples/url-shortener-bitly.md) — counter `INCR` for ID generation
- [Ticketmaster](../examples/ticket-booking.md) — `SET … NX EX` reservations
- [Uber](../examples/ride-matching-uber.md) — `GEOADD` / `GEOSEARCH` for location
