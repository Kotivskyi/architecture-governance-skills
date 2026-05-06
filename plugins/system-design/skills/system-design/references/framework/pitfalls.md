---
title: Framework Pitfalls
parent: "[The Delivery Framework](README.md)"
---

# Pitfalls When Applying the Framework

A scan list. If any of these describe your design, fix the underlying issue before moving on.

- **Diving into [HLD](05-high-level-design.md) without an [API](03-api-design.md)** — the API is what the design has to satisfy.
- **No quantified NFRs** — "low latency" with no number is not a requirement.
- **Wrong prioritization** — trying to satisfy every functional requirement instead of the top three.
- **Premature optimization** — caches, queues, shards, or denormalization before the simple version works.
- **Capacity-math theater** — long upfront estimates that never feed a decision.
- **Trusting the client for identity** — taking `userId` from a request body instead of the auth token.
- **Tech-choice clichés** — "I need NoSQL because I need scale" or "SQL for relationships" — yellow flags that reveal inexperience.
- **Vague caching** — "I'll cache the events" with no key, structure, eviction, or invalidation story.
- **Hiding capacity problems behind queues** instead of applying backpressure.
- **Drawing a load balancer in front of every service** — redundant; one at the edge plus a note that internal services are horizontally scaled is enough.
- **Talking over the interviewer** — leave room; treat their probes as inputs.
- **Memorized answers** — interviewers explicitly test for this by probing reasoning and doubting your answers.
- **Failing to finish** — a simple, complete, end-to-end design beats a clever, half-built one every time.

## See also

- [strong-vs-weak-signals](strong-vs-weak-signals.md)
- [Comprehensive anti-pattern checklist](../reference/anti-pattern-checklist.md)
