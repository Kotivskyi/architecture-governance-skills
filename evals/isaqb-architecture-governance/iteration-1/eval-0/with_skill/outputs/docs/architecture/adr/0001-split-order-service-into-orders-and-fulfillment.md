# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Order Service team lead

## Context

- Problem: The current Order Service is a monolith that handles both order intake (web-facing, latency-sensitive, owned by us) and warehouse integration (synchronous calls to a third-party WMS that has its own availability and rate-limit problems). The two halves change for unrelated reasons and on different cadences. WMS unavailability today causes order-intake failures, which is unacceptable to the business. Coupling the deployments also slows both halves down.
- Forces and constraints:
  - Independent deployability and isolation of the WMS dependency are the primary business drivers.
  - Team size is small (5 engineers); operational overhead of splitting must be justifiable.
  - Existing Postgres database is shared by all current code paths; the split must define data ownership.
  - Platform supports Kafka, Kubernetes, Postgres as standards.
- Quality attributes affected: QS-002 (availability of order intake), QS-001 (consistency), QS-003 (no order loss), maintainability (independent deployability).

## Decision

- Chosen option: **Split the Order Service into two independently deployable services — Orders (write side, order intake) and Fulfillment (read side, WMS integration) — each with its own private Postgres database. Inter-service communication is via Kafka (see ADR-0002).**

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Keep the existing monolith | Simplest; no migration. | Does not address the core problem: WMS outages take down order intake. Deploys remain coupled. | Fails QS-002 outright; status quo is the problem we are solving. |
| Modular monolith — one deployable, internal module boundaries, shared DB | Cheap; preserves internal simplicity; easier transactions. | Module boundary is not enforced by the runtime; deploy coupling remains; WMS calls and order-intake threads share the same JVM/process and resource pool, so WMS slowness still degrades intake. | Does not deliver QS-002. Past experience on this team shows internal-module boundaries erode under deadline pressure. |
| Split into two services but share the existing Postgres database | Avoids data-migration work. | Re-introduces the very coupling we are trying to remove (schema changes touch both services, cross-service transactions tempt the developer, ownership is ambiguous). Industry consensus and our own past experience: shared-DB-across-services is an anti-pattern. | Defeats the structural purpose of the split. |
| Split Fulfillment off as a serverless / FaaS function rather than a long-running service | No always-on cost; auto-scales. | Stateful retry / idempotency / DLQ orchestration is awkward in FaaS; team has no operational experience with FaaS at this scale; cold-start latency would breach QS-001 in worst cases. | Fit is poor for an event-driven, stateful consumer with a slow downstream dependency. |
| Split into more than two services (e.g. separate Reservation, Picking, Shipping) | Closer to a true bounded-context decomposition long-term. | Premature: we have no concrete differential-change pressure that justifies the additional operational cost today. | YAGNI for now. The two-service split keeps the option open; if later evidence justifies further splitting, that is a separate ADR. |

## Consequences

- Positive:
  - QS-002 becomes achievable: Orders intake no longer depends on WMS availability at request time.
  - Independent deploys reduce blast radius and speed up releases for both halves.
  - Each service owns its data; schema changes are local.
  - Boundary is enforced by the runtime (separate process, separate DB credentials, separate network policy), not by developer discipline.
- Negative:
  - Operational footprint roughly doubles: two services, two databases, plus a Kafka topic to monitor.
  - Strong consistency between order placement and reservation is lost; we now have bounded eventual consistency (QS-001), which complicates customer-visible status and incident response.
  - First time the team operates Kafka at scale — see AR-002 and the deployment-view risks.
  - Migration of in-flight orders at cutover requires an operational runbook (out of scope here).
- Follow-up work:
  - ADR-0002 chooses the channel (async Kafka events).
  - ADR-0003 chooses the consistency mechanism (outbox pattern).
  - Quality scenarios in `quality-scenarios.md` are the acceptance gate for the split.
  - Cutover plan with traffic-shadow / dual-write phase (operational doc, not architecture).

## Links

- Related specs: `architecture-vision.md`
- Related plans: `building-block-view.md`, `context-view.md`, `deployment-view.md`
- Related risks: AR-001, AR-002, accepted trade-off "loss of read-your-write across order/reservation"
