---
title: URL Shortener (Bitly)
parent: "[Worked Examples](README.md)"
---

# URL Shortener (Bitly)

## Core challenge

Generate globally unique short codes at low cost while serving an extreme read-skewed workload — roughly **1,000 reads per write**, peak ~600k redirects/sec against ~1 row/sec of writes (100M DAU × 5 redirects/day, spike-adjusted). Storage stays small (~500 GB for 1B mappings at 500 B/row).

## Patterns used

- Read/write service split — see [scaling-reads](../patterns/scaling-reads.md).
- Centralized monotonic counter ([Redis](../technologies/redis.md) `INCR`) → base62 → 6–8 char codes. 62⁷ ≈ 3.5T headroom.
- **Counter batching** — each write instance reserves 1,000 IDs at a time from Redis; eliminates per-write round-trips.
- Edge cache (Cloudflare Workers / Lambda@Edge) for hot codes; Redis at origin. Memory ~1,000× faster than SSD (~100 ns vs ~0.1 ms). See [caching](../concepts/caching.md).

## Key decisions

- **Counter-based over hash-based.** Hashing (SHA-256 truncated) gives "free dedup" but forces collision retries and a UNIQUE-constraint round-trip. Counters are simply unique.
- **Don't dedup short URLs across users** even though the same long URL may exist — different users want their own expirations, analytics, custom aliases.
- **HTTP 302, not 301.** A 301 lets browsers cache the redirect and bypass the server, killing analytics, expiration, and target changes.
- DB choice is "any of them" — Postgres, MySQL, or DynamoDB all work.
- Redis loss is tolerable — you lose a counter range, not correctness, because the DB UNIQUE constraint is the safety net.

## Wrong turns to avoid

- URL-prefix as the code (collisions for any URLs sharing a prefix).
- Sequential, predictable codes enabling enumeration attacks. Use base62 of a counter; salt or hash if enumeration is a stated concern.
- Treating the counter as transaction-grade. It only needs uniqueness, not continuity.

## Transferable lesson

When read:write asymmetry is extreme (≥100:1), **split the services and lean on caches sized for the read path**, not the data path. For ID generation, **batched counters beat hashes** whenever you don't *need* deterministic dedup.

## See also

- [scaling-reads](../patterns/scaling-reads.md) · [caching](../concepts/caching.md)
- [redis](../technologies/redis.md)
- [cross-cutting-lessons](../cross-cutting-lessons.md)
