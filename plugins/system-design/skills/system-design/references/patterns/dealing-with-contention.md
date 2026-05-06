---
title: Dealing With Contention
parent: "[Patterns](README.md)"
status: preview-summary
---

# Dealing With Contention

## TL;DR

Multiple users mutate the same resource at once. Default to **single-node primitives** (atomic updates, OCC, isolation levels). Escalate to **distributed locks** or **sagas** only when the contended state can't live in one DB.

## The canonical failure

Alice and Bob both read "1 seat available." Both succeed. Inventory goes to −1.

## Escalation ladder

### Single-node primitives (try first)

- **Atomicity** — single-row UPDATE that decrements on its own (`UPDATE seats SET status='sold' WHERE id=? AND status='available'`).
- **Pessimistic locking** — `SELECT … FOR UPDATE`. Use sparingly; never hold across user-think-time.
- **Isolation levels** — `SERIALIZABLE` on the contended path, lower elsewhere.
- **Optimistic Concurrency Control (OCC)** — version column + `WHERE version = ?`; retry on conflict.

### Multi-node (when state is split)

- **Two-phase commit (2PC)** — heavy, fragile, blocks under partition. Avoid.
- **Distributed locks** — Redis `SET key value NX EX <seconds>`; **Redlock** for stronger guarantees; **fencing tokens** when the protected operation is non-idempotent.
- **Saga pattern** — long-running multi-service flow with compensating actions. See [multi-step-processes](multi-step-processes.md).

## Reservation-with-TTL (the workhorse)

When contention is human-time bounded (booking, acceptance window):

```
SET seat:123 user:alice NX EX 600       # 10-min reservation
# user pays → flip status in DB → DEL seat:123 (or let it expire)
```

States: `available → reserved (with expiry) → booked`.

Implicit availability check beats cron-based release:

```sql
status = 'available'
OR (status = 'reserved' AND expires_at < NOW())
```

## Use when

- True simultaneous access on a shared resource.
- Contention windows shorter than minutes (not days — that's a [workflow](multi-step-processes.md)).

## Don't use when

- Single-writer flows (no contention, no need).
- You're contending across **shards** of your own DB — re-evaluate the [shard key](../concepts/sharding.md) first.

## Critical caveat

> "Databases are built around problems of contention. When you separate your data into multiple databases, you're taking on all of the challenges that the database systems were originally designed to solve."

Don't shard your way *into* a contention problem.

## Lock hygiene

- **Always set expiry.** A crashed process must not hold a lock forever.
- **Use fencing tokens** for non-idempotent operations.
- **Keep granularity tight** — coarse locks invite deadlocks across far-flung infrastructure.
- **Extend the lock during long operations** (e.g. payment); don't let it lapse mid-flow.

## Pitfalls

- Holding DB row locks across human-time UI flows.
- In-process locks for cross-instance concurrency.
- Cron-only reservation expiry — there's always lag.
- Trusting `acquireLock; doStuff; releaseLock` without thinking about crashes between steps.

## See also

- [cap-theorem](../concepts/cap-theorem.md) — CP for contended state
- [Worked example: Ticketmaster](../examples/ticket-booking.md)
- [Worked example: Uber](../examples/ride-matching-uber.md) (acceptance window)
- [multi-step-processes](multi-step-processes.md) — when contention spans services
- [redis](../technologies/redis.md) — `NX EX` is the workhorse
