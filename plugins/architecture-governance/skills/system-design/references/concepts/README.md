---
title: Core Concepts
parent: "[System Design Wiki](../README.md)"
---

# 🧠 Core Concepts

The foundational knowledge layer. **Establish the bottleneck or requirement first, then introduce the mechanism** — never the other way around.

## Pages

- [Networking essentials](networking.md) — TCP, UDP, HTTP versions, gRPC, WebSockets, SSE, load-balancer layers
- [API design](api-design.md) — REST vs RPC vs GraphQL, idempotency, pagination, errors, versioning
- [Data modeling](data-modeling.md) — picking the store, normalize-vs-denormalize, schema for read- vs write-heavy
- [Caching](caching.md) — patterns, eviction, TTL, stampede protection, when caching is wrong
- [Sharding](sharding.md) — when, choosing a key, hot keys, rebalancing
- [Consistent hashing](consistent-hashing.md) — what problem it solves, how it fails, virtual nodes
- [CAP theorem](cap-theorem.md) — what it actually means, AP vs CP, common misunderstandings
- [DB indexing](db-indexing.md) — B-tree, LSM, hash, inverted; when to add, when not (preview-only material)

## See also

- [🧭 Delivery Framework](../framework/README.md)
- [🧩 Patterns](../patterns/README.md) — composed from these concepts
- [🛠️ Technologies](../technologies/README.md) — concrete implementations
