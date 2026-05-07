---
title: Networking Essentials
parent: "[Core Concepts](README.md)"
---

# Networking Essentials

## TL;DR

Pick the lowest-overhead protocol that still meets your guarantees. **TCP** is the workhorse and the safe default. **UDP** is the "machinegun of protocols" — fast, connectionless, no delivery or ordering guarantees. On top: **REST** for client-server, **gRPC** for internal service-to-service, **WebSockets** for persistent bidirectional, **SSE** for cheap one-way push.

## When you need it

- TCP — anything where loss/reordering would corrupt the result.
- UDP — real-time gaming, voice/video, high-volume telemetry.
- WebSockets — true bidirectional low-latency interaction (collaborative editing, multiplayer, chat). See [realtime-updates](../patterns/realtime-updates.md).
- SSE — many server pushes per connection, no client push back (notifications, live feeds, log tailing).
- gRPC — internal service mesh, polyglot environments, performance-critical paths. Protobuf gives ~10x throughput vs JSON over HTTP.
- L4 LB — raw speed and persistent connections (required for WebSockets).
- L7 LB — routing on request content (path, header, cookie).

## When you don't

- WebSockets for request/response — operational tax (sticky sessions, scaling, infra throughout the stack) is real.
- WebRTC unless truly peer-to-peer. "More candidates go wildly off trail trying to design peer-to-peer systems using WebRTC than successfully implement them."
- gRPC on a public, browser-facing edge — REST is more interoperable.
- UDP when you care about correctness without an application-level retry/ordering layer.

## Trade-offs / pitfalls

- Premature protocol optimization. Justify from requirements before reaching for binary protocols, custom transports, or P2P.
- Forgetting connection setup cost. Without HTTP keep-alive or HTTP/2 multiplexing, you repeat the connection setup process for every request.
- Retries without idempotency. The fix interviewers want: **"retry with exponential backoff and jitter,"** plus idempotency keys on writes.
- No circuit breakers — slow downstreams cascade.
- Trusting the request body — clients can and do tamper.
- L7 inspection cost: more CPU than L4 because it parses each request.

## Numbers worth remembering

- NYC ↔ London ≈ 5,600 km, so ~56 ms round-trip floor from physics alone.
- gRPC + Protobuf ≈ 10x throughput vs JSON over HTTP.
- Same-AZ round-trip <1 ms; cross-AZ 1–2 ms; cross-region 50–150 ms.
- See [numbers-to-know](../reference/numbers-to-know.md).

## See also

- [API design](api-design.md)
- [Real-time updates](../patterns/realtime-updates.md)
- [API gateway](../technologies/api-gateway.md)
