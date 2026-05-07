# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-003
- Title: Introduce per-client rate limiting at the edge gateway and a tamper-evident audit log for all partner-reachable operations
- Status: proposed
- Date: 2026-05-06
- Author(s): SRE, SecOps, Admin API tech lead

## Context

Two pre-existing gaps become unacceptable the moment the API is reachable from the internet by a non-employee principal:

1. **No rate limiting.** The admin API today has no per-caller throttling. A misbehaving or compromised partner client can saturate the API thread pool and database connections, denying service to internal callers (T-9). Slow-loris and oversized-body abuse on the new public ingress can starve the gateway itself (T-10).
2. **No audit trail.** Today's "logging" is application-level: human-readable, mutable, and lacks principal/request-id/decision in a structured form. We cannot prove who did what (T-6), and an insider or compromised account could erase or rewrite log lines (T-5). For an external partner with privileged access this is non-negotiable.

These are operationally the same artefact — both are emitted from the gateway and the API, both are consumed by SRE/SecOps, both define what "go-live ready" means — and so are recorded in a single S-ADR.

## Decision

We will:

1. **Rate limiting and quota enforcement.**
   - Edge gateway enforces a **per-client token-bucket** (steady rate + burst) keyed on the OAuth2 client id, with **per-route quotas** for the most expensive operations.
   - The admin API re-applies a coarser quota as defense in depth (so a gateway misconfiguration cannot uncap the API).
   - Gateway enforces request-size, header-size, body-depth, and idle-connection limits (T-10).
   - Circuit breaker at the gateway: when admin API saturation is detected, partner traffic is shed before internal traffic.
   - Limits are **configuration**, not code; reviewed quarterly and on partner traffic-profile changes.

2. **Tamper-evident audit log.**
   - **Append-only sink** with object-lock / WORM semantics or a hash-chained log; integrity verified daily by an out-of-band verifier; alerts on chain breaks.
   - **Logger has write-only credentials**; nobody — including the admin API — can update or delete entries.
   - **Schema** is structured (JSON), server-set: timestamp, request-id, client-id, key-id, route, scope, authorisation decision, outcome, parameters that are safe to record (no secrets, no full PII bodies). Response carries the request-id back to the partner.
   - **Coverage:** every partner-reachable request gets one ingress event (gateway) and one decision event (API). Authentication failures are logged. Rate-limit decisions are logged. Configuration/admin changes inside the audit pipeline are themselves logged to a separate path.
   - Retention meets the longer of the partner contract's audit requirement and the project's compliance baseline.

## Security and Architecture Implications

- **Trust boundaries:** The audit log itself becomes a trust boundary (TB-4); writes are authenticated, reads are restricted to SecOps, deletes/updates are forbidden by storage policy.
- **Defense in depth:** Rate limiting at gateway and at API; integrity protection via append-only storage *and* hash-chain verification; alerting independent of the producer.
- **Least privilege:** Logger principals can write only. SecOps reader principals cannot write. Admin API service account cannot mutate audit history.
- **Fail-safe defaults:** Rate-limit decision in absence of a limit definition for a route is the conservative default (low limit), not "unlimited". Audit-log write failure must not silently drop the event — the gateway/API surfaces the failure (alert + degrade), not the partner.
- **Attack surface reduction:** Bound rate-limit kills volumetric abuse cheaply at the edge. WORM storage shrinks the value of compromising the logging path.
- **Separation of concerns:** Rate limiting is a gateway concern; audit logging is a cross-cutting infrastructure concern, not application logic. Code emitting events does not own the storage policy.
- **Secure configuration / secret handling:** Logger credentials in platform secret store, scoped to write-append. Rate-limit configuration in version control; secrets-in-config audited.
- **Supply-chain implications:** Audit-log sink (managed object store with object-lock, or hash-chained log service) added to SBOM; gateway rate-limit module already counted in S-ADR-001 SBOM line.

## Alternatives Considered

1. **Application-level rate limiting inside the admin API only.**
   - *Security trade-offs:* Cheaper to implement; uses existing process. But the API is then the thing absorbing the abuse traffic — by the time the limiter says "no" the resources are already consumed; cannot protect the gateway itself; cannot shed partner traffic preferentially.
   - *Reason for rejection:* Wrong layer; T-9 and T-10 partially uncovered.

2. **Keep the existing application logger and add a "do not delete" policy.**
   - *Security trade-offs:* Zero implementation cost. But integrity rests on a policy a privileged human can violate; cannot satisfy non-repudiation (T-6) and cannot detect tampering (T-5). Auditors and the partner would be right to reject it.
   - *Reason for rejection:* Defeats the purpose. A policy is not an integrity control.

3. **Stream all events into the SIEM only (no separate append-only sink).**
   - *Security trade-offs:* SIEM is good for analytics, often not WORM by default; retention may be shorter than the audit requirement; access patterns mix audit and operational telemetry.
   - *Reason for rejection:* Use SIEM as a downstream consumer, but keep the canonical audit store WORM. SIEM-only conflates concerns and risks losing the legal-grade record.

4. **Use database-row-versioning in the application database to "audit" admin actions.**
   - *Security trade-offs:* Doesn't capture authentication/authorisation events at all; only post-decision data changes. Cannot prove who attempted what; can be rewritten by anyone with DB write access.
   - *Reason for rejection:* Insufficient scope and integrity.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PO.5, PW.7, RV.1 (vulnerability identification supports re-evaluation) | This S-ADR; arc42 §8.7. |
| `CWE Top 25` | Y | CWE-778 (Insufficient Logging), CWE-117 (Improper Output Neutralization for Logs), CWE-400 (Uncontrolled Resource Consumption), CWE-770 (Allocation of Resources Without Limits or Throttling) | Threat model T-5, T-6, T-9, T-10. |
| `OWASP ASVS` (Level 1/2/3) | Y (Level 2) | V7 (Error/Logging), V11 (Business Logic / Anti-Automation), V13 (API) | Threat model + arc42 §8.6, §8.7. |
| `SBOM` / `VEX` / `SLSA` | Y | Sink and gateway dependencies in SBOM; VEX disposition for any logging-stack CVE | arc42 §8.9; CI artefact store. |
| `OWASP SAMM` | Y | Operations — Operational Management (incident); Verification — Security Testing (volumetric tests); Implementation — Secure Deployment | Captured here; full SAMM update at next quarterly review. |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 5 (asset/security posture monitored), 7 (collect as much info as possible) | `zero-trust-applicability.md`. |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1 (logging security-relevant events); Annex I §2 (vulnerability handling depends on detectability) | This S-ADR. |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.8.15 (logging), A.8.16 (monitoring), A.8.27 (secure architecture) | This S-ADR + arc42 §8.7. |
| Other | N/A | | |

## Consequences

- Positive:
  - Volumetric abuse and noisy-neighbor risk bounded at the edge before it touches the API.
  - Non-repudiation property finally exists for partner-reachable operations.
  - Forcing function for the rest of the platform: once the audit pipeline exists for the partner path, internal callers can be migrated onto it cheaply.
- Negative / accepted trade-offs:
  - Operational cost of running a tamper-evident sink and an integrity verifier.
  - Some operations cost (latency for sync audit writes on critical mutations); accepted.
  - WORM storage means accidentally-PII'd events cannot be redacted by deletion; this constrains the schema design (server-set fields, structured allowlist).
- Required follow-up work:
  - Define event schema and stable codes (S-ADR-003 amendment if schema is later changed).
  - Implement integrity verifier and alerting.
  - Define rate-limit values per partner and per route; load test before go-live.
  - Update incident-response runbook to use audit log as primary source of truth.
- Re-evaluation trigger:
  - Any change to event schema or storage backend.
  - Any failed integrity verification.
  - Any near-saturation incident or DoS observation that limits did not contain.
  - Any new partner with materially different traffic shape.
  - Annual review otherwise.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001 (gateway emits events and enforces limits), S-ADR-002 (defines the principal/scope written into the audit event).
- Threat model entries: T-5, T-6, T-9, T-10; TB-4.
- arc42 Section 8 sections affected: 8.6, 8.7, 8.8, 8.9, 8.10.
