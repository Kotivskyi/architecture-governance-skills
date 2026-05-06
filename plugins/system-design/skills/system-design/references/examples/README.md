---
title: Worked Examples
parent: "[System Design Wiki](../README.md)"
---

# 📐 Worked Examples

Six problems spanning the categories you keep meeting in interviews and in production. **Pattern templates, not solutions to memorize.** When you face a new problem, ask "which of these *patterns* applies to the bottleneck I just identified?" — not "which of these is closest?"

## Pages

- [URL Shortener (Bitly)](url-shortener-bitly.md) — extreme read:write skew, ID generation, edge caching
- [Ticket Booking (Ticketmaster)](ticket-booking.md) — strong consistency on contended inventory, reservation TTL, virtual queue
- [Social Feed (Facebook News Feed)](social-feed.md) — celebrity fan-out, hybrid push/pull, replicated cache
- [Real-time Matching (Uber)](ride-matching-uber.md) — geohashing, in-memory location, durable matching
- [Distributed Web Crawler](web-crawler.md) — frontier queue, dedup, politeness, pipelined stages
- [Real-time Aggregation (Ad Click Aggregator)](ad-click-aggregator.md) — streaming + lambda reconciliation, salted partitions

## See also

- [Patterns that recur across all six](../cross-cutting-lessons.md)
- [Patterns](../patterns/README.md) (the building blocks)
- [Technologies](../technologies/README.md) (what implements them)
