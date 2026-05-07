# ADR-004: Audit log goes to a separate, append-only store

## Status

Accepted.

## Context

The current API logs at the application level only — no structured audit trail. Once partner traffic exists, we need to be able to answer, after the fact and unambiguously: which partner client called which endpoint, with what scope, from where, with what result, with what request body (by hash, not contents).

Application logs are unsuitable for this for three reasons:

1. They live in the same trust domain as the application; an attacker who compromises the app can rewrite or delete them.
2. Their retention and field set are not designed for compliance-grade evidence.
3. SREs can typically read and modify them, which makes separation of duties (CTL-OPS-06) impossible.

## Decision

A **structured, append-only audit log** for every partner-originated request, written to a sink with the following properties:

- **Append-only / WORM** (e.g. S3 with Object Lock in Compliance mode, or equivalent in our cloud). Once written, an event cannot be modified or deleted within the retention window — not even by the IAM identity that wrote it.
- **Separate IAM domain** from production-write. The audit-admin and prod-admin IAM groups are disjoint (CTL-AUD-06, CTL-OPS-06).
- **Retention** of at least 1 year, enforced at the storage layer (CTL-AUD-03).
- **Schema** with the field set described in CTL-AUD-01 (request_id, client_id, scopes, endpoint, method, source IP, status, latency, bytes, body SHA-256, auth_result enum).
- **Two emit points** — gateway and internal API — correlated by `request_id`, so a discrepancy between the two surfaces immediately (CTL-AUD-05).
- **Fail-closed** for partner traffic if the sink is unavailable or the gateway-side queue exceeds a bounded threshold (CTL-AUD-04).

## Rationale

- Append-only storage makes audit-blinding (TM-AUD-01/02) materially harder, including against an insider who has compromised production write paths.
- Separating IAM domains means no single role can both make destructive API calls and erase the evidence of those calls.
- Two correlated emit points catch the case where a sophisticated attacker compromises just one of them — the audit row from the other side will show the discrepancy.
- Fail-closed on audit pipeline degradation is non-negotiable for partner traffic. We would rather lose availability than lose accountability for a single partner request. Internal traffic is unaffected.

## Consequences

Positive:

- We can answer "what did the partner do" with an evidence-quality answer.
- We can support investigations into suspected credential compromise (TM-IDP-01) using the audit trail directly.
- Structured fields make detection (anomalous source-IP, scope-mix) automatable.

Negative:

- Storage cost for retention. Mitigated: audit events are small, and the cost of getting this wrong is catastrophic by comparison.
- One more failure mode — the audit pipeline itself. Mitigated by the runbook (§6.3) and the fail-closed behavior.
- We must not log raw request bodies (they may contain sensitive data). The body **hash** is stored; the body itself is not. This is a deliberate constraint and is documented in CTL-AUD-01.

Rejected alternatives:

- **Reuse application logs.** Rejected — same trust domain, no append-only guarantee, no separation of duties, can't be evidence.
- **Best-effort audit (drop on sink failure).** Rejected — turns audit into a hint rather than a record. Defeats CTL-AUD-04.
- **Audit only on write/admin actions, not reads.** Rejected — read patterns are exactly how we detect credential compromise (the signal in TM-IDP-01). Auditing only writes is auditing too late.
