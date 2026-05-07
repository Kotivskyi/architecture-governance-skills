# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-004
- Title: Multi-tier rate limiting and tamper-evident audit logging for the partner exposure path
- Status: proposed
- Date: 2026-05-06
- Author(s): SRE Lead, SOC Lead, Platform Security Architecture

## Context

The Admin API today has no rate limiting and no audit trail beyond application-level logs. Both gaps are unacceptable once partners reach the API over the public internet:

- Without rate limiting, any partner (or attacker with partner credentials, or anonymous internet noise targeting the gateway) can degrade availability for **internal operators** sharing the same backend (T-12, T-13, T-14).
- Without an audit trail, repudiation becomes possible (T-7, T-8): we cannot prove which partner made which call, when, from where, with what outcome — and therefore cannot satisfy contractual SLAs, customer disputes, or regulatory audits.

## Decision

We will implement two coupled controls:

### Rate limiting (multi-tier)

1. **WAF** — coarse per-source-IP volumetric protection, bot detection, anomaly rules.
2. **API Gateway — per-`client_id` token-bucket** with rate limits negotiated per partner (steady-state RPS and burst), enforced with explicit `429 Too Many Requests` and `Retry-After` headers.
3. **API Gateway — per-route limits** for known-expensive endpoints; pagination caps and request-size caps applied here.
4. **Backend isolation** — circuit breaker between the gateway and the Admin API, plus a separate worker pool for partner traffic so that partner-induced load cannot starve internal operators (resource isolation by caller class).
5. **Autoscaling caps** — upper limits on horizontal scaling so a runaway partner cannot drive infrastructure cost past a contractual budget without an SRE override.

Limits are configurable via the same versioned policy mechanism as authorisation (S-ADR-003) so every change is reviewed.

### Tamper-evident audit logging

1. Every partner-facing call emits a structured audit event at the gateway with: timestamp, request ID (returned to the partner in the response), `client_id`, source IP, HTTP method + route, scope claims, tenant claim, decision (allow/deny + reason), response status, latency.
2. The Admin API emits a complementary audit event with the same request ID covering the authorisation decision and any business outcome (created/updated/deleted resource IDs, no payload contents containing confidential data).
3. Audit events are written to a **WORM-class** sink (object lock / immutable bucket / append-only log service). Operator credentials cannot delete or rewrite events.
4. Each event includes an HMAC chained with the previous event's hash (hash-chained log). The SOC SIEM monitors for chain breaks, gaps in event sequence, and unexpected silence from any audit producer.
5. Retention: minimum **12 months** for partner traffic events; longer if contractually required.
6. Audit pipeline credentials live in the secrets store (S-ADR-005); the audit sink does not accept writes from operator IAM identities.

## Security and Architecture Implications

- Trust boundaries: TB-4 (audit pipeline) is now an explicit boundary with integrity controls; TB-1 enforcement layer is hardened against availability threats.
- Defense in depth: WAF + per-IP + per-`client_id` + per-route + circuit breaker. Audit integrity has signing + chaining + WORM sink + SIEM detection.
- Least privilege: audit pipeline credentials only allow `append`, not `delete`/`overwrite`; no operator role can mutate audit data.
- Fail-safe defaults: rate-limit policy-load failure → fail closed for partner traffic (last-known-good policy retained); audit-sink unavailability → buffered locally with bounded queue and alert; if the buffer overflows, **reject** new partner requests rather than continue silently — auditable behaviour is a non-negotiable invariant.
- Attack surface reduction: rate limiting eliminates a large class of cheap availability attacks and abuse-by-volume.
- Separation of concerns: rate limiting and audit emission live in the gateway middleware, not duplicated per controller; backend audit augments rather than replaces.
- Secure configuration / secret handling: rate-limit policy in versioned config; audit signing keys in KMS-backed vault with rotation.
- Supply-chain implications: depends on the WAF, gateway middleware, and log pipeline components — SBOM-tracked; CVE response is on the security on-call rota.

## Alternatives Considered

- **Best-effort application-level logging continued, no audit pipeline.** Trade-off: zero new infrastructure. Rejected: leaves T-6, T-7, T-8 unmitigated; non-repudiation is a stated requirement for partner traffic and a likely future audit finding.
- **Single-tier rate limiting at the gateway only (no WAF, no per-partner limits).** Trade-off: simpler. Rejected: doesn't protect against IP-level floods that exhaust the gateway itself, and doesn't isolate one partner's burst from another's. Defense in depth.
- **Database/append-only logging without hash chaining.** Trade-off: simpler operationally. Rejected: doesn't detect targeted insider tampering. Hash chaining + WORM together close the realistic threat model.
- **External SaaS audit log service.** Trade-off: low operational burden, often hardened by default. Considered acceptable as an *implementation* of the WORM sink, subject to data-residency and confidentiality review; deferred decision on specific provider.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.7, RV.1, RV.2, RV.3 | `docs/security/arc42-section-8.md` §8.7 |
| `CWE Top 25` | Y | CWE-770 (resource exhaustion), CWE-117 (log injection), CWE-778 (insufficient logging) | `docs/security/threat-model.md` (T-6, T-7, T-12, T-13) |
| `OWASP ASVS` (Level 1/2/3) | Y — Level 2 | V7 (Error handling and logging), V11.1 (Business logic — anti-automation), V13.1 (generic web service), V13.4 (REST) | `docs/security/arc42-section-8.md` §8.6, §8.7 |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM for gateway, log shipper, sink | Artefact registry |
| `OWASP SAMM` | Y | Operations → Operational Management; Verification → Security Testing (load/abuse tests) | `docs/security/samm-assessment.md` |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 5, 7 (posture monitoring, telemetry collection) | `docs/security/zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1(g) (logging), §2 (vulnerability handling — relies on detection) | This S-ADR |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.8.15 (logging), A.8.16 (monitoring), A.5.25 (assessment of events), A.5.28 (collection of evidence) | This S-ADR |
| Other (name) — OWASP API Security Top 10 (2023) API4: Unrestricted Resource Consumption; API9: Improper Inventory Management; API10: Unsafe Consumption of APIs | Y | API4, API9 | `docs/security/threat-model.md` |

## Consequences

- Positive: predictable availability for internal operators independent of partner load; per-call accountability and dispute resolution; SOC has the telemetry needed to detect partner-credential abuse.
- Negative / accepted trade-offs: storage cost of hot+cold audit retention; gateway memory/cpu for the replay/HMAC chain; one extra header in responses (request ID); explicit `429`s during burst — partners must implement client-side back-off.
- Required follow-up work: pick the WORM sink technology; implement HMAC-chained event format; load-test rate limits; build SIEM detections for chain breaks and audit silence; document partner-facing rate limits and `429` semantics.
- Re-evaluation trigger (date, scope change, incident): (a) any availability incident attributable to partner traffic; (b) any audit-integrity incident; (c) regulatory change requiring longer retention; (d) annual review.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003, S-ADR-005.
- Threat model entries: T-6, T-7, T-8, T-12, T-13, T-14.
- arc42 Section 8 sections affected: 8.6, 8.7, 8.10.
