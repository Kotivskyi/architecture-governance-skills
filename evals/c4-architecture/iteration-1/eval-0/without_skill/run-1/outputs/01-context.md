# Level 1 — System Context

## What it shows

The e-commerce platform as a single black box, with the people and external systems it interacts with. Use this to orient stakeholders who don't care about internals.

## Diagram

```mermaid
flowchart TB
    customer["<b>Customer</b><br/><i>[Person]</i><br/>Browses products, places orders,<br/>tracks deliveries"]

    subgraph platform["E-Commerce Platform"]
        system["<b>E-Commerce Platform</b><br/><i>[Software System]</i><br/>Catalog, ordering, payment,<br/>and inventory"]
    end

    auth0["<b>Auth0</b><br/><i>[External System]</i><br/>Identity provider —<br/>login, tokens, MFA"]
    stripe["<b>Stripe</b><br/><i>[External System]</i><br/>Payment processing —<br/>card capture, settlement, refunds"]
    email["<b>Email Provider</b><br/><i>[External System]</i><br/>Transactional email —<br/>order confirmations, receipts"]

    customer -->|"Browses, orders<br/>[HTTPS]"| system
    customer -->|"Logs in<br/>[HTTPS / OIDC]"| auth0
    system -->|"Verifies tokens, fetches user info<br/>[HTTPS / JWKS]"| auth0
    system -->|"Charges cards, issues refunds<br/>[HTTPS / Stripe API]"| stripe
    system -->|"Sends order &amp; receipt emails<br/>[HTTPS / SMTP API]"| email

    classDef person fill:#08427B,stroke:#052E56,color:#fff
    classDef internal fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#999,stroke:#666,color:#fff
    class customer person
    class system internal
    class auth0,stripe,email external
```

## Key actors and systems

| Element | Type | Responsibility |
|---|---|---|
| **Customer** | Person | End user. Authenticates via Auth0, interacts only through the SPA. |
| **E-Commerce Platform** | The system in scope | Everything we build and operate. Detailed in L2. |
| **Auth0** | External SaaS | Sole identity provider. Issues OIDC tokens consumed by the platform. We do not store passwords. |
| **Stripe** | External SaaS | Payment processor. The Payments service is the only internal component that talks to Stripe. |
| **Email Provider** | External SaaS | Transactional email. Listed because it's a real dependency for "order placed" UX, even though it's a small surface. |

## Assumptions worth flagging

- A staff/ops user persona almost certainly exists (refunds, manual order edits, inventory adjustments). It's omitted here because it wasn't part of the brief; add a second person box and an admin entry path when that surface is built.
- We assume Auth0 covers both customer and staff identities. If staff use a separate IdP (e.g. Okta, Azure AD), add a second external system box.
