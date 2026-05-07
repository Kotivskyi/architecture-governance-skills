# Key Architecture Decisions

Lightweight ADR-style notes. Each one captures *why*, so a future engineer can decide whether the reasoning still holds. Not exhaustive — just the choices most likely to be questioned in the first month.

---

## ADR-001: Single API Gateway as the only ingress

**Status:** Accepted.

**Context.** The SPA needs to talk to three services owned by three teams in three languages. Without a gateway, each service re-implements JWT verification, CORS, rate limiting, and request logging.

**Decision.** All customer traffic enters through one API gateway. Services have no public ingress.

**Consequences.**
- (+) One place to enforce auth and rate limits. One place to add WAF rules.
- (+) Services can iterate on internal APIs without breaking the SPA contract — gateway absorbs the change.
- (–) The gateway becomes a single point of failure. Mitigate with multi-AZ deployment and a thin, well-understood gateway product (no custom plugins doing business logic).
- (–) One more hop in latency. Acceptable for an e-commerce read/write profile.

---

## ADR-002: Kafka as the async backbone, not direct service-to-service calls

**Status:** Accepted.

**Context.** Orders triggers payments and inventory checks. We could do this with synchronous HTTP fan-out from Orders.

**Decision.** Orders publishes `order.created` and reacts to events from Payments and Inventory. No synchronous fan-out from Orders to Payments/Inventory.

**Consequences.**
- (+) A slow Stripe call or MongoDB hiccup doesn't fail checkout — the order is accepted, work proceeds asynchronously.
- (+) New consumers (analytics, fraud, fulfilment) can subscribe without changing Orders.
- (+) Failure handling becomes explicit (DLQs, compensating events) instead of implicit (HTTP retries).
- (–) Customers see eventual consistency. The SPA must handle "order pending" UX.
- (–) Idempotency and ordering become first-class concerns. Every consumer must dedupe by `eventId`.

---

## ADR-003: Orders is the saga orchestrator

**Status:** Accepted.

**Context.** Something has to know "an order is confirmed only after both payment and stock succeed." Three options: choreography only (each service reacts and Orders observes), orchestrator in Orders, or a dedicated workflow service (Temporal, Camunda).

**Decision.** Orders owns the order state machine and reacts to events from Payments and Inventory to drive transitions. No dedicated orchestrator service yet.

**Consequences.**
- (+) Order state lives next to order data. One source of truth for "what's the status of order X?"
- (+) No new infrastructure.
- (–) Orders has to handle saga timeouts and compensations in app code. Worth revisiting if the state machine grows past ~5 states or sagas span more than 2 other services.
- **Reconsider when:** a third concern (fulfilment, fraud, tax) needs to be part of the order saga. At that point, look at Temporal or Camunda before adding more `if/else` to Orders.

---

## ADR-004: Polyglot stack (Java / Node / Go)

**Status:** Accepted (but with eyes open).

**Context.** Three services, three languages.

**Decision.** Keep the polyglot stack as given. Standardize on cross-cutting concerns rather than language: one logging schema, one tracing standard (OpenTelemetry), one auth model (Auth0 JWT), one event envelope.

**Consequences.**
- (+) Each service uses the language best suited to its workload (Spring's transactional ergonomics for Orders, Node's I/O model for Stripe webhooks, Go's concurrency for inventory).
- (–) Three sets of CI templates, three dependency-update streams, three flavours of "how do we do config".
- **Reconsider when:** team size is small and language sprawl is hurting more than language fit is helping.

---

## ADR-005: No dedicated Components (C4 L3) or Code (C4 L4) diagrams

**Status:** Accepted.

**Context.** C4 lets you go four levels deep. We could.

**Decision.** Stop at L2. Add an L3 diagram for a specific service only when its internals become non-obvious to a new joiner.

**Consequences.**
- (+) Documentation matches what changes slowly. Container topology rarely shifts; service internals shift every sprint.
- (+) New engineers read the diagrams that exist instead of skimming stale ones.
- (–) Some onboarding questions about a single service won't have a diagram to point at. Counter: read the code; if the question recurs, *that's* when an L3 earns its keep.
