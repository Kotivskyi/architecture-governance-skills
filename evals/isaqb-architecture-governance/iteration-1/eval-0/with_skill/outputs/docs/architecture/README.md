# Architecture Documentation — Order Service Split

This directory captures the first architecture artefacts for the Order
Service split. The change replaces the existing Order Service monolith
with two collaborating services — **Orders** (write side, accepts new
orders) and **Fulfillment** (reads orders, integrates with the
warehouse) — communicating via async events on a Kafka topic.

There was no prior architecture documentation. These artefacts are
deliberately scoped to the architectural surface this change actually
touches; they are not a full retroactive arc42 document for the legacy
system.

## What is here, and why

| Artefact | Why it is here |
|----------|----------------|
| `architecture-vision.md` | Goals, constraints, and quality-attribute priorities for the split. First-time architecture artefact, so the vision frames everything else. |
| `context-view.md` | The split changes external interfaces: a new internal Kafka boundary between Orders and Fulfillment, and the warehouse integration moves from the monolith to Fulfillment. |
| `building-block-view.md` | Two services exist where there was one. The Level 1 / Level 2 decomposition documents responsibilities and the contract between them. |
| `runtime-view.md` | The team's primary concern is consistency between order placement and inventory reservation. Runtime view documents the happy path and the failure / recovery paths that the consistency model relies on. |
| `deployment-view.md` | New deployment topology (two services + Kafka) introduces operational concerns (topic configuration, scaling, lag monitoring) that did not exist before. |
| `quality-scenarios.md` | The team's worry ("consistency") is not a requirement until it is a scenario with a measure. This file makes the non-functionals concrete and gives every other artefact stable IDs to link to. |
| `adr/0001-split-order-service-into-orders-and-fulfillment.md` | The split itself is the architecturally significant decision; alternatives (keep monolith, modular monolith) must be on record. |
| `adr/0002-async-kafka-events-between-orders-and-fulfillment.md` | The choice of async events over sync REST calls drives availability, coupling, and the consistency model. Alternatives must be on record. |
| `adr/0003-eventual-consistency-with-outbox-pattern.md` | Directly addresses the team's stated concern. The outbox pattern is non-obvious and easy to get wrong later if the rationale is not written down. |
| `architecture-risks.md` | Eventual-consistency window, dual-write hazards, Kafka as a new operational dependency, and accepted trade-offs all need owners and review triggers. |

## What is intentionally **not** here

- A full arc42 chapter set for the legacy monolith. The legacy
  system has no documentation today; reverse-engineering it
  retroactively is out of scope for this change. We document the
  delta.
- A separate **secure-architecture** evidence pack. The split does
  not change trust boundaries with external customers, does not
  introduce new authentication flows, and Kafka is on the internal
  network. Noted as N/A in the vision with rationale. If a future
  change exposes Fulfillment externally or moves Kafka outside the
  trust zone, that triggers the dedicated security skill.
- Detailed message schemas / OpenAPI specs. Those belong with the
  service code, not in architecture evidence. The contracts are
  named here; the schemas live in the service repos.

## How to read it

1. Start with `architecture-vision.md` — goals and priorities.
2. Then `context-view.md` and `building-block-view.md` for the
   shape of the system.
3. Then `runtime-view.md` plus the three ADRs (in order) for the
   *why* behind the consistency model.
4. `quality-scenarios.md` and `architecture-risks.md` are the
   reference layer — link back to them from PRs and incident
   reviews.

## Cross-link map (so future readers can navigate quickly)

- ADR-0001 ↔ building-block-view (L1 split)
- ADR-0002 ↔ context-view (Kafka interface), QS-002, QS-004, QS-005
- ADR-0003 ↔ runtime-view (happy path + failure paths), QS-001, QS-003, AR-001
- AR-001 (eventual-consistency window) ↔ QS-001, ADR-0003
- AR-002 (Kafka operational dependency) ↔ deployment-view, QS-005
- AR-003 (no consumer schema registry yet) ↔ context-view, TD-001
