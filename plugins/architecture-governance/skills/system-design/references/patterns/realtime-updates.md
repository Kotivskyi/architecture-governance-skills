---
title: Real-time Updates
parent: "[Patterns](README.md)"
status: preview-summary
---

# Real-time Updates

## TL;DR

Push state changes to users as they happen. The pattern always involves two hops: source-to-server propagation, then server-to-client delivery. Walk the escalation ladder; don't jump to WebSockets without justification.

## Escalation ladder

1. **Simple polling** — the client asks every N seconds. Cheap, debuggable, often enough.
2. **Long polling** — server holds the request open until something changes. Easy on existing HTTP infra.
3. **Server-Sent Events (SSE)** — efficient one-way push over HTTP. Right when the server has a lot to say; client doesn't push back over the same channel.
4. **WebSockets** — full-duplex over a persistent TCP connection. True bidirectional, low-latency interaction. Operational tax: sticky sessions, L4 LB ([networking](../concepts/networking.md)), scaling stateful infra.
5. **WebRTC** — peer-to-peer, only when the system genuinely is P2P (video calling, screen share). "More candidates go wildly off trail trying to design peer-to-peer systems using WebRTC than successfully implement them."

## Server-side fanout

- **Pub/sub** — Redis pub/sub or Kafka consumer fan-out.
- **Stateful WS servers in a consistent-hash ring** — clients land on the right node, server-to-server forwarding when sender and receiver are on different nodes.
- See [consistent-hashing](../concepts/consistent-hashing.md) for the ring math.

## Use when

- The user genuinely needs sub-second updates the server originates.
- Polling at the rate that would meet the SLO is impractical (cost, battery, server load).

## Don't use when

- A normal request/response cycle would do.
- "Start with HTTP polling until it no longer serves your needs."
- Jumping straight to WebSockets is a flagged anti-pattern.

## Pitfalls

- WebSockets without sticky sessions or stateful routing → connections silently break across deploys.
- Forgetting to add presence / heartbeat → orphaned connections accumulate.
- Single Redis pub/sub for global fanout → hot-key on the broker.
- Auth at connect time only → no way to revoke a long-lived connection.

## See also

- [networking](../concepts/networking.md)
- [redis](../technologies/redis.md) (pub/sub, streams)
- [kafka](../technologies/kafka.md) (durable fan-out, replay)
- [News Feed](../examples/social-feed.md)
