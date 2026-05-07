# Context View

> **Producer:** `isaqb-architecture-governance` skill
> (template: `context-view-template.md`).
> **Diagram:** Mermaid C4 Context, produced by `c4-architecture` skill,
> embedded inline (single source of truth — the pointer file at
> `docs/architecture/diagrams/c4-context.md` references this section).

## System Context

- System / feature: Partner API
- Scope boundary: The Partner API service and the immediate trust
  boundary between it and (a) external partners, (b) the internal
  admin platform.
- External actors:
  - **Partner Application** — software operated by a partner
    organisation, holding OAuth2 client credentials.
- External systems:
  - **Identity Provider (IdP)** — issues and introspects OAuth2
    tokens.
  - **Internal Admin API** — pre-existing internal service exposing
    administrative operations; called over mTLS.
  - **Kafka cluster** — async transport for `partner.actions` and
    `partner.audit` topics.
  - **Audit Store** — long-retention, append-only sink consumed
    from `partner.audit`.

## Diagram — C4 Level 1 (System Context)

```mermaid
C4Context
  title System Context — Partner API

  Person_Ext(partnerApp, "Partner Application", "Partner-operated client; holds OAuth2 client credentials")

  System(partnerApi, "Partner API", "Public-facing curated subset of internal admin operations")

  System_Ext(idp, "Identity Provider", "Issues and introspects OAuth2 tokens (client_credentials flow)")
  System_Ext(internalAdmin, "Internal Admin API", "Pre-existing internal admin platform")
  SystemQueue_Ext(kafka, "Kafka cluster", "partner.actions, partner.audit topics")
  SystemDb_Ext(auditStore, "Audit Store", "Append-only, long-retention partner audit data")

  Rel(partnerApp, partnerApi, "Calls curated admin operations", "HTTPS + Bearer token")
  Rel(partnerApi, idp, "Validates tokens (introspection, cached)", "HTTPS")
  Rel(partnerApi, internalAdmin, "Invokes admin operations", "mTLS / HTTPS")
  Rel(partnerApi, kafka, "Publishes partner.actions", "Kafka protocol")
  Rel(kafka, auditStore, "Drained by audit consumer", "Kafka protocol")
```

## External Interfaces

| Interface | Direction | Data / protocol | Owner | Stability |
|-----------|-----------|-----------------|-------|-----------|
| Partner Application → Partner API | Inbound | HTTPS + OAuth2 Bearer; JSON | Partner API team | Public contract; versioned (`/v1`) |
| Partner API → IdP | Outbound | OAuth2 introspection over HTTPS | IdP team | Stable internal contract |
| Partner API → Internal Admin API | Outbound | mTLS / HTTPS / JSON | Admin platform team | Stable internal contract |
| Partner API → Kafka (`partner.actions`) | Outbound | Kafka producer | Partner API team owns topic | Stable; schema-registered |
| Audit consumer → Audit Store + Kafka (`partner.audit`) | Internal | Kafka consumer + DB writes | Partner API team | Stable |

## Context Decisions

| Decision | Rationale | ADR reference |
|----------|-----------|---------------|
| OAuth2 `client_credentials` for partner authentication | No end-user identity in v1; only machine-to-machine | `S-ADR-001` |
| mTLS on the internal hop | The internal admin API is not designed for public exposure | `S-ADR-002` |
| Audit via Kafka, not synchronous DB write | Hot-path budget and graceful-degradation requirement | `ADR-0003` |
| Short-lived bearer tokens with cached introspection | Latency budget + acceptable revocation lag | `ADR-0001` |

## Open Questions

- Should we introduce a dedicated edge gateway product (Kong/Envoy)
  in front of the Partner API service, or run as an integrated edge
  in v1? Tracked as `AR-003` in the risks register.
- Will any v2 endpoint introduce PII? Trigger for re-running the
  threat model (`AR-002`).
