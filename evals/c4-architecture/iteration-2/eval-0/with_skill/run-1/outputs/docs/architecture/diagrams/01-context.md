# 01 — System Context

**Level:** C4 Level 1 (System Context)
**Audience:** everyone — execs, product, tech leads, new engineers on day 1.
**Goal:** show *what the platform is*, *who uses it*, and *what it depends
on* — without revealing any internal structure.

## Diagram

```mermaid
C4Context
  title System Context — E-commerce Platform

  Person(customer, "Customer", "Browses the catalogue and places orders")

  System(ecom, "E-commerce Platform", "Web storefront with order, payment, and inventory capabilities")

  System_Ext(auth0, "Auth0", "Identity provider — authenticates customers and issues JWTs")
  System_Ext(stripe, "Stripe", "Payment processor — charges cards and reports payment status")

  Rel(customer, ecom, "Browses catalogue and places orders", "HTTPS")
  Rel(customer, auth0, "Signs in", "OIDC / HTTPS")
  Rel(ecom, auth0, "Validates customer JWTs", "JWKS / HTTPS")
  Rel(ecom, stripe, "Charges payment methods", "REST / HTTPS")
```

## Narrative

The **E-commerce Platform** is an online storefront. Its users are
**Customers**, who sign in via **Auth0** and place orders through a web
interface. Behind the scenes the platform settles payments through
**Stripe**.

Two external systems matter at this level:

- **Auth0** — the customer-facing identity provider. The platform never
  stores passwords; it trusts JWTs that Auth0 has signed.
- **Stripe** — the payment processor. The platform never stores card
  details; PCI scope is delegated.

Everything else (the SPA, the services, the gateway, Kafka, the databases)
lives *inside* the "E-commerce Platform" box and is shown in
[02-container.md](02-container.md).
