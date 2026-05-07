# E-Commerce Platform — Architecture Documentation

Audience: technical leads and engineers being onboarded.

## How to read this

We follow the [C4 model](https://c4model.com/). We deliberately stop at Level 2 (Containers) because the system's interesting design lives at the service-and-event boundary, not inside any one service. Level 3 (Components) and Level 4 (Code) are not produced — they would either restate the obvious or go stale within a sprint. If a specific service grows to the point where its internal structure isn't obvious, add an L3 diagram for that service only.

| Doc | What it answers | When to read |
|---|---|---|
| [`01-context.md`](./01-context.md) | Who uses the system, what does it talk to? | First. 5 minutes. |
| [`02-containers.md`](./02-containers.md) | What are the moving parts and how do they communicate? | Always. This is the map. |
| [`03-dynamic-place-order.md`](./03-dynamic-place-order.md) | What actually happens when a customer clicks "Buy"? | When the async flow confuses you (it will). |
| [`04-decisions.md`](./04-decisions.md) | Why is it built this way? | When you're about to argue with a design choice. |

Diagrams are written in Mermaid. They render on GitHub, in most IDEs, and in MkDocs. Edit the markdown directly — there is no separate diagram tool to learn.

## Stack at a glance

- **SPA** — customer-facing web app, talks to the API gateway only.
- **API Gateway** — single ingress; auth, rate limiting, routing.
- **Orders** — Java / Spring Boot, Postgres. System of record for orders.
- **Payments** — Node.js, integrates with Stripe. No internal datastore of its own beyond Stripe + Kafka.
- **Inventory** — Go, MongoDB. Stock levels and reservations.
- **Kafka** — async backbone. Topics: `orders`, `payments`, `inventory`.
- **Auth0** — identity provider for customers and (where relevant) staff.

## What this doc is not

- Not a runbook. Operational details (alerts, dashboards, on-call) live in the SRE wiki.
- Not an API reference. OpenAPI specs live with each service.
- Not a roadmap. See product PRDs.
