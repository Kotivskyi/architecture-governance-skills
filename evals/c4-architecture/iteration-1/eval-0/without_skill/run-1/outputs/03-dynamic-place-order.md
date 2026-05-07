# Dynamic View — Place an Order

## Why this exists

The async dance between Orders, Payments, and Inventory is the single most confusing thing about this system on day one. A sequence diagram earns its keep here; nothing else in the platform does.

This complements the L2 container diagram — it does not replace it.

## The happy path

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer (SPA)
    participant GW as API Gateway
    participant O as Orders<br/>(Spring Boot)
    participant K as Kafka
    participant P as Payments<br/>(Node.js)
    participant I as Inventory<br/>(Go)
    participant S as Stripe

    C->>GW: POST /orders (cart, JWT)
    GW->>GW: verify JWT (Auth0 JWKS)
    GW->>O: POST /orders
    O->>O: persist order (state = PENDING)
    O-->>GW: 202 Accepted, orderId
    GW-->>C: 202 Accepted, orderId
    O->>K: publish order.created

    par Inventory reserves stock
        K-->>I: order.created
        I->>I: reserve SKUs
        I->>K: publish inventory.reserved
    and Payments charges card
        K-->>P: order.created
        P->>S: create charge
        S-->>P: charge succeeded
        P->>K: publish payment.authorized
    end

    K-->>O: inventory.reserved
    K-->>O: payment.authorized
    O->>O: state = CONFIRMED
    O->>K: publish order.confirmed

    Note over C,O: SPA polls GET /orders/{id}<br/>or subscribes via WebSocket /<br/>SSE for state transitions.
```

## The sad paths (sketched, not drawn)

The point of an event-driven saga is that failure modes are explicit. Two to internalise:

### Payment fails, stock was reserved
1. `payment.failed` arrives at Orders.
2. Orders transitions to `FAILED` and publishes `order.cancelled`.
3. Inventory consumes `order.cancelled` and releases the reservation (publishes `inventory.released`).
4. Customer sees the order as failed; no charge, no stuck stock.

### Stock unavailable, payment already authorized
1. `inventory.rejected` arrives at Orders.
2. Orders publishes `order.cancelled`.
3. Payments consumes `order.cancelled` → issues a refund/void via Stripe → publishes `payment.refunded`.
4. Customer sees the order as failed; refund visible on their statement within Stripe's normal window.

Both paths rely on:
- Idempotent consumers (Kafka can redeliver).
- A bounded saga timeout in Orders — if neither inventory nor payment events arrive within N minutes, the order auto-cancels.

## Why this isn't 2-phase commit

Because we don't need atomicity across services, we need **eventual consistency with compensating actions**. The customer's perception of "did my order go through?" is driven by the Orders state, which converges within seconds in the happy path and within the saga timeout in the sad path.
