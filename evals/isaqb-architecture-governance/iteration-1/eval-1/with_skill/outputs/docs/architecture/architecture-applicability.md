# Architecture Applicability — `formatOrderDate(date, locale)`

**Change under review:** Add a small utility function
`formatOrderDate(date: Date, locale: string): string` to the company `utils`
package. Implementation delegates to `Intl.DateTimeFormat`. No other change.

**Conclusion:** **N/A — no architecture documentation required.**

This is a pure-implementation tweak with no architectural surface. Per the
iSAQB/arc42 governance skill ("Skip for tiny scripts, throwaway prototypes, or
pure-implementation tweaks with no architecture surface"), no ADR, view, or
quality-scenario evidence is produced for this change. This note records that
conclusion explicitly, because silent omission is not allowed.

## Triage against the applicability checklist

| Surface | Affected? | Rationale |
|---|---|---|
| System context / external actors | No | Pure in-process function. No new external system, actor, or boundary. |
| Interfaces / public API contracts | No | A single new exported helper in an existing utility package. The package's role and shape do not change; consumers opt in by importing. No protocol, schema, or wire-format change. |
| Building blocks / modules / package boundaries | No | No new module or package. No re-homing of responsibility. The `utils` package already exists for exactly this kind of small helper. |
| Runtime behavior (concurrency, sequencing, failure paths, throughput, latency) | No | Synchronous, pure, no I/O, no shared state, no retries. Failure semantics are inherited from the platform `Intl.DateTimeFormat` (e.g. `RangeError` for unsupported locales) and are not architecturally novel. |
| Deployment (nodes, environments, runtime dependencies) | No | `Intl.DateTimeFormat` is part of the standard JavaScript runtime in every supported target (browser + Node). No new dependency, no bundle-size implication worth a deployment view, no ICU/locale-data assumption beyond what the runtime already provides. |
| Quality attributes materially affected | No | Performance, reliability, scalability, security, and maintainability profiles of the system are unchanged. There is no concrete stimulus/response/measure scenario that this helper drives. |
| Architecturally significant decision needing an ADR | No | Using the standard-library `Intl.DateTimeFormat` for date formatting in a JS/TS codebase is the boring default. There is no rejected alternative at architectural level (date-fns, Moment, Luxon would be a library-selection decision, but that decision was already settled by the existing utils package's "use the platform" stance, and is not being revisited here). |
| Security-relevant architecture (trust boundaries, secrets, input validation, threat model) | No | Function is deterministic over its arguments, no secrets, no I/O, no privilege boundary crossed. `locale` is a format-tag string consumed by the platform formatter; no untrusted-input attack surface introduced. |
| Technical debt created or paid down | No | Neither incurred nor repaid. The function is the kind of small, well-scoped helper the utils package is for. |

All rows are `N/A` with rationale. Per Step 1 of the skill workflow, that is a
valid recorded outcome and the workflow stops here.

## What would change this conclusion

If any of the following becomes true in a follow-up, re-triage:

- The helper grows beyond a thin wrapper (e.g. custom parsing, timezone
  resolution, business-specific calendar rules, fallback chains across
  locales).
- A second formatter is added and the codebase begins to need a
  formatting strategy / abstraction (then: ADR for the abstraction; not
  for any single helper).
- A decision is made to replace `Intl.DateTimeFormat` with a third-party
  library across the codebase (then: ADR with at least two alternatives
  and consequences).
- A measurable quality attribute attaches to date formatting
  (e.g. p99 render budget, ICU data size on a constrained client) — then
  capture as a quality scenario.

## Provenance

Triage performed against
`references/architecture-applicability.md` of the
`isaqb-architecture-governance` skill. No templates from `templates/` were
instantiated, because no surface required them.
