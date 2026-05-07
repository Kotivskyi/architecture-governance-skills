# Architecture Documentation — E-commerce Platform

This directory holds the C4 architecture documentation for the e-commerce
platform. It is aimed at **technical leads** and **new engineers being
onboarded** — the diagrams are sized to be readable on a laptop screen and
to be useful in a 30-minute walkthrough.

## How to read this set

Read the diagrams in order. Each one is one level more detailed than the
previous, and each one focuses on what changes at that level — not what was
already covered.

| # | File | C4 level | Audience focus | What it answers |
|---|------|----------|----------------|-----------------|
| 1 | [01-context.md](diagrams/01-context.md) | L1 — System Context | Everyone | What is this system, who uses it, what does it depend on? |
| 2 | [02-container.md](diagrams/02-container.md) | L2 — Containers | Tech leads, all engineers | What are the deployable pieces and how do they communicate? |
| 3 | [03-component-orders.md](diagrams/03-component-orders.md) | L3 — Components (Orders only) | Engineers working on Orders | How is the Orders service structured internally? |
| 4 | [04-dynamic-place-order.md](diagrams/04-dynamic-place-order.md) | Dynamic | All engineers | What actually happens when a customer places an order? |

## Scope decisions (what's *not* here, and why)

The C4 model offers four static levels (Context / Container / Component /
Code) and a dynamic flow diagram. We deliberately produced only the levels
that earn their keep for this audience and this system size:

- **No Component diagrams for Payments, Inventory, or the API Gateway.**
  Those services are small (single responsibility, thin integration layer,
  or off-the-shelf gateway). At this stage of the platform's life their
  component-level structure is either obvious from the code or trivially
  shallow — drawing it would add noise without insight. Revisit if any of
  those services grows beyond ~5 internal modules.
- **No Code-level (L4) diagrams.** Modern IDEs render this on demand and
  the diagrams go stale within a sprint. Not worth the maintenance.
- **No Deployment diagram.** No production infrastructure has been agreed
  yet (cloud provider, orchestrator, regions, scaling posture are all open
  decisions). When that lands, add `05-deployment.md` here. Until then a
  speculative diagram would mislead onboarding engineers.
- **Only one Dynamic diagram (place-order).** That flow is the core
  async-event scenario and the one new engineers most often get wrong.
  Other flows (refund, stock adjustment, login) follow obvious request /
  response or single-publisher patterns and don't need their own diagram.

## Conventions used in the diagrams

- **Kafka topics are modelled as individual `ContainerQueue` elements**,
  not as a single "Kafka" box. This keeps publisher / subscriber
  relationships explicit.
- **Auth0 and Stripe are external systems** (`System_Ext`) — we do not own
  them and do not draw their internals.
- **Arrows are unidirectional** and labelled with an action verb plus the
  protocol or technology where it matters.
- **Each diagram has a single abstraction level**; we do not mix
  containers and components in the same diagram.

## When to update these diagrams

Update the relevant file in the same PR that:

- adds, removes, or renames a service / database / topic,
- changes how two services communicate (sync ↔ async, new protocol),
- adds a new external dependency,
- introduces a new high-traffic runtime flow worth a dynamic diagram.

Cosmetic refactors inside a service don't require a diagram update.
