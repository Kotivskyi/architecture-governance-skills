---
title: Ticket Booking (Ticketmaster)
parent: "[Worked Examples](README.md)"
---

# Ticket Booking (Ticketmaster)

## Core challenge

Strong consistency on a tiny set of contended rows (one seat per row) under bursty load — up to **10 million users on one event**, ~100:1 read:write, search latency budget <500 ms, and a **10-minute reservation window** that must not double-book.

## Patterns used

- **Reservation with TTL** (the central pattern). Three states — `available`, `reserved`, `booked` — and a Redis lock with `SET key value NX EX <seconds>` plus a status update in Postgres at booking confirmation. See [dealing-with-contention](../patterns/dealing-with-contention.md).
- **Virtual waiting room** (Redis sorted set keyed by arrival timestamp) gates entry to the booking UI for hyped events. Position pushed via SSE/WebSocket.
- **CDC → [Elasticsearch](../technologies/elasticsearch.md)** for search; [Postgres](../technologies/postgresql.md) remains source of truth for inventory.
- Idempotent webhook handlers for Stripe (re-check booking status before mutating). See [multi-step-processes](../patterns/multi-step-processes.md).

## Key decisions

- **Don't hold a DB row lock for 5+ minutes.** `SELECT … FOR UPDATE` for the duration of a checkout strains the pool and risks deadlocks. Use a short transaction that flips status + sets an expiration timestamp.
- **Implicit availability check** avoids relying on a cron job to "release" expired reservations:

  ```sql
  status = 'available'
  OR (status = 'reserved' AND expires_at < NOW())
  ```

  There's always a lag, and during a hot event that lag means visibly broken inventory.
- Use [Redis](../technologies/redis.md) distributed locks **with generous TTLs** and extend the lock when payment starts; otherwise a slow Stripe call can let the TTL lapse mid-checkout.
- Cache event metadata (rarely changes) in Redis with long TTLs; do **not** cache personalized search results in CDN.
- **Reject the "database per service" dogma.** Event/Search/Booking share Postgres because ACID across them is required.

## Wrong turns to avoid

- Long interactive transactions holding DB locks.
- Wildcard `LIKE '%term%'` queries on the events table — full scan; use Elasticsearch.
- Cron-only expiration of reservations.
- No reservation at all (user discovers the seat is gone *after* entering payment info).

## Transferable lesson

Whenever the resource is scarce and contended, **make the lock short-lived, time-bounded, and outside the hot DB path** — Redis NX with TTL is the canonical primitive. Combine with a virtual queue when arrival rate dwarfs throughput.

## See also

- [dealing-with-contention](../patterns/dealing-with-contention.md) · [cap-theorem](../concepts/cap-theorem.md)
- [redis](../technologies/redis.md) · [postgresql](../technologies/postgresql.md) · [elasticsearch](../technologies/elasticsearch.md)
