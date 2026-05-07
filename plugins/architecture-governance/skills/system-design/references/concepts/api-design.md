---
title: "API Design (concept)"
parent: "[Core Concepts](README.md)"
---

# API Design

## TL;DR

REST is the default. GraphQL when clients have heterogeneous data shapes; gRPC for internal latency-sensitive paths. Don't spend more than ~5 minutes on API design in an interview; see [Stage 3: API](../framework/03-api-design.md) for the framework view.

## When you need it

- REST — public APIs, mobile + web clients, standard CRUD.
- GraphQL — many clients each wanting different slices of the same graph; explicit signal about "flexible data fetching."
- gRPC / RPC — internal microservices, polyglot, latency-sensitive.

## When you don't

- GraphQL for simple CRUD with one well-known client (you pay schema and N+1 complexity for nothing).
- RPC for public APIs.
- Custom verbs glued onto REST URLs (`/getEvents`) — REST resources are *things*, not actions.

## Idempotency, pagination, errors, versioning

- Idempotent: GET, PUT, DELETE. Non-idempotent: POST, PATCH (require an idempotency key).
- Offset pagination breaks under inserts. Cursor pagination uses a stable pointer.
- Status codes: 200/201/400/401/404/500.
- URL versioning (`/v1`, `/v2`) — explicit and obvious.

## Auth

- API keys for server-to-server / 3rd-party developers: `Authorization: Bearer sk_live_...`.
- JWTs for end-user sessions; payload carries `user_id`, `email`, `role`, `exp`. Stateless — no DB lookup to validate.
- **Never** take user identity from the request body.

## Trade-offs / pitfalls

- The biggest interview mistake: spending too much time on the API.
- GraphQL's N+1 — mention DataLoader/batching if you choose it.
- Mixing path and query parameter responsibilities (identity vs filtering).

## See also

- [Framework Stage 3](../framework/03-api-design.md)
- [Networking essentials](networking.md)
- [Long-running tasks](../patterns/long-running-tasks.md) — async API patterns
- [API gateway](../technologies/api-gateway.md)
