---
c4_level: 1
title: System Context — E-commerce Platform
audience: Technical leads, new engineers
---

# System Context — E-commerce Platform

This is the highest-level view: who uses the platform, and which external systems it depends on. Read this before anything else.

## Diagram

```mermaid
C4Context
  title System Context — E-commerce Platform

  Person(customer, "Customer", "Browses catalog and places orders via the web SPA")

  System(ecommerce, "E-commerce Platform", "Online store: ordering, payments, inventory")

  System_Ext(stripe, "Stripe", "Third-party payment processor (cards, wallets)")
  System_Ext(auth0, "Auth0", "Identity provider — authenticates customers and issues JWTs")

  Rel(customer, ecommerce, "Browses products and places orders", "HTTPS")
  Rel(customer, auth0, "Authenticates with", "OAuth 2.0 / OIDC")
  Rel(ecommerce, auth0, "Validates tokens against", "JWKS / OIDC")
  Rel(ecommerce, stripe, "Charges cards via", "HTTPS / Stripe API")
```

## Narrative

The **E-commerce Platform** is a single software system from the customer's perspective, even though internally it is composed of several services (see [containers.md](containers.md)).

### Actors

- **Customer** — an end user with a web browser. They sign in through Auth0 and place orders through the platform's web SPA.

### External systems

- **Auth0** — the identity provider. The customer authenticates directly with Auth0 (OIDC redirect flow); the platform trusts JWTs issued by Auth0 and validates them against Auth0's JWKS endpoint. We do not store passwords.
- **Stripe** — the payment processor. The Payments service holds the Stripe API key and exchanges card tokens / payment intents with Stripe. Card data never touches our servers in raw form.

## Why these are external

Both Auth0 and Stripe are SaaS products operated by third parties. We integrate against their public APIs and do not deploy or operate them. They are drawn as `System_Ext` to make this boundary explicit — anything inside the platform box is something we are on call for.
