---
title: "Stage 3: API / System Interface"
parent: "[The Delivery Framework](README.md)"
time_budget: ~5 minutes
---

# API / System Interface (~5 min)

## TL;DR

Define the contract between the system and its clients. This contract drives the [HLD](05-high-level-design.md). Default to REST; reach for GraphQL or gRPC only with a reason. Spend ~5 minutes — interviewers don't need a perfect API.

## What to do

- Default to **REST**. Use **GraphQL** when clients need genuinely heterogeneous data shapes; **gRPC/RPC** for internal service-to-service performance-critical paths.
- Sketch 3–4 endpoints — plural resource names, methods, request bodies, response shapes.
- One line on auth: API key vs JWT.

## Security rule

> Never take the current user's identity from the request body. Derive it from the auth token.

`userId` in the body is a flagged red flag.

## Resource shape (REST)

```
GET    /events                   # list
GET    /events/{id}              # one
POST   /events/{id}/bookings     # nested create
GET    /bookings/{id}            # one
```

- Path params for identity (required).
- Query params for filtering and sorting (optional): `/events?city=NYC&date=2024-01-01`.
- Plural nouns. `/bookings`, not `/booking`.

## Idempotency

- Idempotent methods (safe to retry as-is): GET, PUT, DELETE.
- Non-idempotent: POST, PATCH. For these, require an **idempotency key** so retries don't double-charge.

## Pagination

- **Offset** — intuitive but breaks under inserts (duplicates / missed records).
- **Cursor** — stable pointer; can't jump to arbitrary page. Default to cursor for feeds and live data.

## Versioning

URL-based: `/v1/events` → `/v2/events`. Explicit and obvious.

## Pitfalls

- Spending too long here. "Most interviewers don't care deeply about your API design being perfect."
- Custom verbs on REST URLs (`/getEvents`, `/createBooking`) — REST resources are *things*, not actions.
- GraphQL for simple CRUD with one well-known client.
- Forgetting that retries demand idempotency.

## See also

- [Next (sometimes): Data Flow](04-data-flow.md) · [Next: High-Level Design](05-high-level-design.md)
- [Concept: API design deep-dive](../concepts/api-design.md)
- [Networking essentials](../concepts/networking.md) (HTTP versions, gRPC, WebSockets)
- [Real-time updates pattern](../patterns/realtime-updates.md) (pushes the API beyond simple REST)
