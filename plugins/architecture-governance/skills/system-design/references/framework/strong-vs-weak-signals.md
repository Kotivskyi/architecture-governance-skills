---
title: Strong vs Weak Signals
parent: "[The Delivery Framework](README.md)"
---

# What Interviewers Actually Grade On

## Strong signals

- Systematic march through all stages without skipping.
- Quantified, context-specific NFRs (`p99 < 500ms`, not "fast").
- An end-to-end design that **works** before any optimization is layered on.
- Inline trade-off reasoning ([CAP](../concepts/cap-theorem.md), sync vs async, normalize vs denormalize).
- Proactive bottleneck identification; for senior+, leading the deep-dive agenda.
- Naming discipline on entities and APIs.
- Calm collaboration — interviewer feedback as input, not threat.

## Weak signals / red flags

- Jumping into [HLD](05-high-level-design.md) without [requirements](01-requirements.md) or [API](03-api-design.md).
- Long, unprioritized requirement lists; vague NFRs.
- **Reciting memorized answers.** Interviewers explicitly test for this "by probing your reasoning, doubting your answers."
- Premature complexity (cache/queue/shard before the simple version works).
- "Spaghetti design" the interviewer can't follow.
- Defensive or argumentative responses to feedback.
- Failing to deliver a complete system — the cardinal sin.
- Security oversights, especially trusting client-supplied user identity.

## See also

- [Common framework pitfalls](pitfalls.md)
- [Anti-pattern checklist](../reference/anti-pattern-checklist.md)
