---
title: Add-ons
summary: Separate packages for what a production API needs beside routing, each taken as a dependency.
weight: 3
---

turbine's core is routing, middleware and typed handlers, and it depends only on Avin's standard
library. Every policy choice, such as which origins a browser may call from, how fast a client may
send, or what an access log line looks like, is an **add-on**: a package of its own in the
[turbineserver](https://github.com/turbineserver) organisation, taken as a dependency when it is
needed and versioned on its own.

An add-on is a `Middleware` attached with `use`, a `Handler` given to a route, a `Router` to mount, or
an `ErrorFormat` set with `errorFormat`, so it is placed with the same tools as anything else, and covers exactly the subtree it is
placed in.

| Add-on | What it is | Placed with |
|---|---|---|
| [cors](/addons/cors/) | Cross-origin resource sharing, preflights answered for you. | `use(cors(policy))` |
| [rate-limit](/addons/rate-limit/) | A token bucket per client, `429` with `Retry-After`. | `use(rateLimit(rate, per))` |
| [access-log](/addons/access-log/) | A line per request, and a request id. | `use(accessLog())` |
| [compress](/addons/compress/) | `gzip` and `deflate` responses, compressed request bodies decoded. | `use(compress())` |
| [metrics](/addons/metrics/) | Request counts and durations by route, for Prometheus. | `use(requests.middleware)` |
| [health](/addons/health/) | Liveness and readiness routes that follow the lifecycle. | `mount("/", ops.routes())` |
| [static](/addons/static/) | Files from a directory, with caching and ranges. | `get("/assets/*file", files(root))` |
| [proxy](/addons/proxy/) | A reverse proxy to several upstreams, with health checks. | `mount("/api", api.routes)` |
| [acme](/addons/acme/) | Certificates from Let's Encrypt, obtained and renewed by the server. | `lifecycle([certificates.redirects(), certificates])` |
| [json-body](/addons/json-body/) | JSON request and response bodies for typed handlers. | `(u: Json[NewUser]) -> …` |
| [problem-json](/addons/problem-json/) | Errors as `application/problem+json`, with types and invalid fields. | `errorFormat(problemErrors)` |
| [openapi](/addons/openapi/) | The OpenAPI 3.1 document of a router's routes, and a route serving it. | `openapi.served(api, info)` |

Each add-on's dependency line goes in the project's `avin.hocon` beside turbine's:

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.25" }
  cors { git = "github.com/turbineserver/cors", version = "0.0.5" }
}
```

Where several add-ons cover the same subtree, their order is the order they are written in, the
first outermost, as with any [middleware](/guide/middleware/#order). A useful order at the root is
the [trusted-proxy](/guide/proxy/) middleware first, so the rest see the real client, then the
access log and metrics, so they see every request, then rate limiting and the rest.
