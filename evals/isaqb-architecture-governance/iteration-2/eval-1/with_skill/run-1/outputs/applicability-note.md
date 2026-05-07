# Architecture Applicability Note

**Change under review:** Add utility function `formatOrderDate(date: Date, locale: string): string` to the company utils package. Implementation uses the platform-standard `Intl.DateTimeFormat`. No other change.

**Conclusion:** **N/A — no architecture documentation required.**

## Triage against the applicability checklist

Walked per `references/architecture-applicability.md` of the `isaqb-architecture-governance` skill.

| Surface | Affected? | Rationale |
|---|---|---|
| System context / external interfaces | N/A | No external actor, system, or integration boundary changes. Function is consumed in-process by existing callers of the utils package. |
| Building blocks (modules, packages, boundaries) | N/A | One new exported function inside an existing package; no new module, no boundary shift, no dependency direction change. |
| Runtime behavior (concurrency, sequencing, failure modes) | N/A | Synchronous, pure formatting call. No I/O, no retries, no failure paths beyond what `Intl.DateTimeFormat` already specifies for invalid input. |
| Deployment (nodes, environments, runtime dependencies) | N/A | `Intl.DateTimeFormat` is part of the standard JavaScript runtime in every supported target. No new dependency, no new node, no new env. |
| Quality attributes (performance, reliability, maintainability, …) | N/A | No NFR drives the design. Cost is O(1) per call; no scenario worth recording as `QS-NNN`. |
| Architecturally significant decision (ADR) | N/A | No real alternatives to weigh. Using the platform-standard `Intl` API for locale-aware date formatting is the unremarkable default; there is no trade-off a future reader would need to recover. An ADR here would be ceremonial. |
| Security-relevant architecture | N/A | No trust boundary, no auth/authz change, no secrets, no new PII handling (a `Date` is not sensitive on its own). Secure-architecture skill not triggered. |
| Technical debt (created or paid down) | N/A | Neither incurred nor repaid. |

## Why no artefact is produced

The skill's core mandate (`SKILL.md`, Step 7) is explicit: documentation that adds no decision-support value for a future reader is debt, not value. This change has:

- no decision worth preserving (no alternatives, no trade-off),
- no quality scenario worth measuring,
- no structural, runtime, deployment, or security surface,
- no risk or debt to register.

Generating an ADR, view update, or scenario file for a one-line wrapper around `Intl.DateTimeFormat` would create exactly the kind of ceremonial artefact the skill warns against.

## Re-trigger conditions

Revisit this conclusion if the change grows to any of the following — at that point the applicability answer flips and at least an ADR plus a quality scenario become appropriate:

- Replacing or wrapping `Intl.DateTimeFormat` with a third-party library (e.g. `date-fns`, `luxon`, `moment`) — that is a technology choice with alternatives → ADR.
- Introducing caching of `Intl.DateTimeFormat` instances driven by a measured performance requirement — that is a quality scenario plus an ADR on the caching strategy.
- Centralising order-date formatting as the single source of truth across services with a contract other systems rely on — that is an interface / building-block change.
- Format output crossing a trust boundary or being persisted as a canonical value (e.g. into audit logs used for compliance) — security and data-contract surfaces appear.
- Locale or timezone resolution rules becoming policy (which timezone wins, fallback chain, business-day handling) — that is a domain decision worth an ADR.

Until one of those triggers fires, no `docs/architecture/` evidence is required for this change.
