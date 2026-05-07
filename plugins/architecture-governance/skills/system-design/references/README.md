---
title: System Design Wiki
source: https://www.hellointerview.com/learn/system-design/
purpose: Wiki-style reference for designing distributed systems and discussing them in interviews and design reviews
audience: Engineers preparing for system design interviews; engineers writing or reviewing design docs
status: Distilled from HelloInterview's "System Design in a Hurry" curriculum
last_updated: 2026-05-06
---

# System Design Wiki

A wiki distilled from [HelloInterview's "System Design in a Hurry"](https://www.hellointerview.com/learn/system-design/), reorganized as a cross-linked knowledge base.

> **How to read this:** start at [the Delivery Framework](framework/README.md) for *how* to approach a problem, then dip into [Core Concepts](concepts/README.md), [Patterns](patterns/README.md), and [Technologies](technologies/README.md) as the design demands. Use [Worked Examples](examples/README.md) when you want a precedent. The unifying rule: **start simple, justify each escalation from a quantified requirement, finish a working design before optimizing it.**

## Hubs

- [🧭 The Delivery Framework](framework/README.md) — the 4-stage process for any system design discussion
- [🧠 Core Concepts](concepts/README.md) — networking, data modeling, caching, sharding, CAP, indexing, consistent hashing
- [🧩 Patterns](patterns/README.md) — real-time updates, contention, workflows, scaling reads/writes, blobs, long-running tasks
- [🛠️ Technologies](technologies/README.md) — Redis, Kafka, Elasticsearch, Cassandra, DynamoDB, API gateways, TSDBs, Postgres
- [📐 Worked Examples](examples/README.md) — Bitly, Ticketmaster, News Feed, Uber, Web Crawler, Ad Click Aggregator
- [📋 Quick Reference](reference/README.md) — numbers to know, anti-pattern checklist, decision flow
- [🪡 Cross-cutting Lessons](cross-cutting-lessons.md) — patterns that recur across every problem

## What this wiki is and isn't

- **Is:** a synthesis. Decision rules, escalation ladders, anti-patterns, transferable lessons, cross-references.
- **Isn't:** a copy of HelloInterview's content. Many original pages — Numbers to Know, DB Indexing, all 7 Design Patterns, Postgres/Flink/ZooKeeper deep-dives, Vector DBs, premium problem breakdowns — are gated. Where this wiki used preview-only material, the page flags it.

## Conventions

- Every page has a **TL;DR**, **When to use / not use**, **Trade-offs / pitfalls**, and a **See also** section.
- Relative Markdown links connect related concepts and work in GitHub, Obsidian, and agent-rendered Markdown.
- Numbers come from HelloInterview unless flagged otherwise.

## Source attribution

All material is distilled from the publicly accessible portions of HelloInterview's "System Design in a Hurry" curriculum (https://www.hellointerview.com/learn/system-design/). This wiki is a derivative reference for personal study; the source pages remain the canonical, copyrighted text.
