# 03 — Component Diagram: Orders Service

**Level:** C4 Level 3 (Components)
**Audience:** engineers working on (or rotating into) the Orders service.
**Goal:** show the major internal components of the Orders service so a
new engineer can locate the code that handles each responsibility.

> Why only Orders gets a Component diagram, and not Payments / Inventory:
> Orders is the orchestrator — it has the richest internal structure
> (REST endpoints, two Kafka consumers, a saga that decides when to
> confirm vs cancel, and a publisher). Payments and Inventory are simple
> enough that their component-level structure mirrors the code layout
> obviously and a diagram would not pay for its maintenance cost. See
> [README.md § Scope decisions](../README.md#scope-decisions-whats-not-here-and-why).

## Diagram

```mermaid
C4Component
  title Component Diagram — Orders Service

  Container_Ext(gateway, "API Gateway", "Edge gateway", "Forwards authenticated REST traffic")
  ContainerQueue_Ext(ordersTopic, "orders.events", "Kafka", "Published by Orders")
  ContainerQueue_Ext(paymentsTopic, "payments.events", "Kafka", "Consumed by Orders")
  ContainerQueue_Ext(inventoryTopic, "inventory.events", "Kafka", "Consumed by Orders")
  ContainerDb_Ext(ordersDb, "Orders DB", "PostgreSQL", "Order state of record")

  Container_Boundary(orders, "Orders Service (Spring Boot)") {
    Component(orderApi, "Order REST Controller", "Spring MVC", "POST /orders, GET /orders/{id}")
    Component(orderService, "Order Application Service", "Spring @Service", "Use-case logic — create, confirm, cancel")
    Component(orderSaga, "Order Saga", "Spring @Service", "Tracks pending orders awaiting payment + stock outcomes")
    Component(orderRepo, "Order Repository", "Spring Data JPA", "Persistence for orders and order lines")
    Component(eventPublisher, "Event Publisher", "Spring Kafka", "Emits order.* events")
    Component(paymentsConsumer, "Payments Event Consumer", "Spring Kafka", "Consumes payment.authorised / payment.failed")
    Component(inventoryConsumer, "Inventory Event Consumer", "Spring Kafka", "Consumes stock.reserved / stock.rejected")
  }

  Rel(gateway, orderApi, "Forwards order requests", "JSON / HTTPS")

  Rel(orderApi, orderService, "Delegates use-cases")
  Rel(orderService, orderRepo, "Reads / writes orders")
  Rel(orderService, eventPublisher, "Emits order.created")
  Rel(orderService, orderSaga, "Registers pending order")

  Rel(paymentsConsumer, orderSaga, "Reports payment outcome")
  Rel(inventoryConsumer, orderSaga, "Reports stock outcome")
  Rel(orderSaga, orderService, "Confirms or cancels when both outcomes are in")

  Rel(orderRepo, ordersDb, "JDBC")
  Rel(eventPublisher, ordersTopic, "Publishes")
  Rel(paymentsConsumer, paymentsTopic, "Subscribes")
  Rel(inventoryConsumer, inventoryTopic, "Subscribes")
```

## Narrative

### Components and their responsibilities

| Component | Responsibility | Where to find it (typical Spring layout) |
|-----------|----------------|------------------------------------------|
| **Order REST Controller** | HTTP entry point — request validation, mapping to commands, mapping responses. No business logic. | `controller/OrderController.java` |
| **Order Application Service** | The use-case layer: `createOrder`, `confirmOrder`, `cancelOrder`. Coordinates repo + publisher + saga. | `service/OrderService.java` |
| **Order Saga** | Holds the state machine for "an order has been created and is waiting for payment + stock". Decides when both inputs are in and what to do (confirm / cancel). | `saga/OrderSaga.java` |
| **Order Repository** | Spring Data JPA repo for the `Order` aggregate. The only component that talks to the DB. | `repository/OrderRepository.java` |
| **Event Publisher** | Wraps `KafkaTemplate`, owns the schema and the topic name. Anything publishing a domain event goes through here. | `messaging/EventPublisher.java` |
| **Payments Event Consumer** | `@KafkaListener` for `payments.events`. Hands off to the saga. | `messaging/PaymentsEventConsumer.java` |
| **Inventory Event Consumer** | `@KafkaListener` for `inventory.events`. Hands off to the saga. | `messaging/InventoryEventConsumer.java` |

### Why a saga, not just request / response

Two things have to happen after an order is created — payment is
authorised, and stock is reserved — and they happen *concurrently and
asynchronously*. The saga keeps the small bit of state needed to know "I'm
still waiting on one of them" so we don't confirm an order that has paid
but has no stock (or vice versa). It's deliberately *not* a separate
service or framework — it's just a `@Service` bean with a small in-DB
state table.

### What's deliberately not a component here

- **DTOs / mappers / config / utility classes** — code-level detail, not
  architectural components.
- **Spring's own infrastructure** (DispatcherServlet, the Kafka client,
  the connection pool) — implied by the technology labels.
- **Cross-cutting concerns** (logging, metrics, tracing) — uniform across
  all services and documented separately in the platform handbook.

The runtime interaction between these components for a real order is in
[04-dynamic-place-order.md](04-dynamic-place-order.md).
