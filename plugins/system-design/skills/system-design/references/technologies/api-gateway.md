---
title: API Gateway
parent: "[Technologies](README.md)"
---

# API Gateway

## What it is

A **single entry point** in front of a fleet of services. "Front desk at a hotel": routing first, plus the cross-cutting concerns nobody wants in every service — authentication, rate limiting, SSL/TLS termination, logging, CORS, IP filtering, request validation, response transformation (e.g. HTTP↔gRPC), and optional response caching for non-personalized content.

## Use it for

- **Microservices entry control** — one URL instead of N services.
- **Cross-cutting policy enforcement** — auth, quotas, rate limits in one place.
- **Protocol and shape adaptation** — exposing internal gRPC/Thrift as public REST.
- **Centralized observability** — one place to log, trace, and meter all ingress.

## Don't use it for

- **Business logic.** Keep it thin. Routing and middleware, then move on.
- **Monoliths or single-client apps** — the indirection only adds latency and config sprawl.
- **The "everything bus."** Don't let the gateway grow into an ESB.

## Operational gotchas

- **Latency tax** — every request adds a hop; keep the data plane fast and hot-path policies cheap.
- **Single point of failure** — must be horizontally scaled and stateless; pair with a load balancer in front.
- **Config sprawl** — route tables, auth policies, and rate-limit rules grow with every service. Treat them as code.
- **Common interview mistake**: gushing about middleware and forgetting to say the gateway exists primarily to route.

## Alternatives

- **Service mesh (Istio, Linkerd)** — east-west traffic between services; mTLS, retries, traffic shaping at the pod level. Often pairs with rather than replaces a gateway.
- **Backend-for-Frontend (BFF)** — per-client aggregator (mobile, web) when responses need shaping per surface.
- **Plain L7 load balancer (NGINX, ALB, Envoy)** — when all you need is routing, TLS, and a bit of header rewriting.
- **Managed:** AWS API Gateway, Azure API Management, Google Cloud Endpoints.
- **Open source:** Kong, Tyk, Express Gateway.

## See also

- [networking](../concepts/networking.md) (L4 vs L7)
- [api-design](../concepts/api-design.md)
- [realtime-updates](../patterns/realtime-updates.md) (WebSocket termination)
