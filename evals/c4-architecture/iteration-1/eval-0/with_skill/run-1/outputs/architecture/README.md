# Architecture Documentation

C4 architecture documentation for the e-commerce platform.

## Audience

Technical leads and new engineers being onboarded to the platform.

## Document Set

| Level | Document | Purpose |
| :--- | :--- | :--- |
| C4 Level 1 — System Context | [context.md](context.md) | How the platform sits among customers, Stripe, and Auth0. Read this first. |
| C4 Level 2 — Containers | [containers.md](containers.md) | The SPA, API gateway, three services, their data stores, and the Kafka topics that connect them. |
| C4 Dynamic — Place Order flow | [flows/place-order.md](flows/place-order.md) | The end-to-end async flow when a customer submits an order. This is the most load-bearing flow on the platform; new engineers should understand it before touching any service. |

## Levels Intentionally Omitted

This documentation set deliberately stops at Level 2 + a single Dynamic flow. The skill emphasizes producing only the levels that earn their keep. The omitted levels and the reasoning:

- **Level 3 — Component diagrams (per service)**: Skipped. The brief describes each service only at the "what tech, what store" level. Producing component diagrams would require inventing internal package layouts (e.g., "OrderController -> OrderService -> OrderRepository"), which is speculative and gives onboarding readers a false sense of authority. When a service grows complex enough that new engineers struggle to find their way around it, that service's owning team should add a `components/cxx-{service}-components.md` document grounded in the real code.
- **Level 4 — Deployment diagram**: Skipped. The brief specifies no deployment substrate (cloud provider, orchestrator, regions, networking). A deployment diagram drawn without those facts would be fiction. Add this once production infrastructure is decided and stable, under `deployment/{environment}.md`.
- **Additional Dynamic flows**: Only "place order" is documented because it is the flow that exercises every service and the async event spine. Other flows (refunds, inventory replenishment, login) can be added as separate `flows/{slug}.md` files when they become onboarding pain points.

## Conventions

- All diagrams use Mermaid C4 syntax.
- Each diagram has a single abstraction level and a single title.
- Kafka is modeled as individual topics (`order.created`, `payment.completed`, etc.), not a single broker box, per the skill's event-driven guidance.
- Auth0 and Stripe are modeled as external systems (`System_Ext`) — they are SaaS, not containers we operate.
