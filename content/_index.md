---
title: turbine
heroTitle: API servers in Avin,
heroHighlight: pleasant and powerful
summary: Routers that mount and nest, typed handlers checked against their routes, middleware scoped to a subtree, and dispatch by specificity, all checked before the server takes its first request.
---

turbine is an API server framework for [Avin](https://avinlang.dev/). An application is a tree of
small, immutable routers; turbine compiles the tree once into a table that answers each request by
the most specific route that matches it, and refuses a tree that has a conflict or a handler that
does not fit its route before the server listens. Every connection and every request runs on a
lightweight thread, so one process carries very heavy traffic.

```avin
import avin.net.http
import dev.turbineserver.turbine.{get, Middleware, router, scope, use}

val stamped: Middleware = h -> r -> h(r).withHeader("X-Served-By", "turbine")

val app = router
  use(stamped)
  get("/health", () -> "ok")
  scope("/users")
    get("/:id", (id: long) -> s"user $id")
    get("/:id/posts/:post", (id: long, post: int) -> s"post $post of user $id")

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

`/users/7/posts/2` answers `post 2 of user 7`, `/users/abc` answers `400` saying that `abc` is not
a `long`, and every answer, the `404` of a path no route matches among them, carries
`X-Served-By: turbine`.

## Why turbine

- **Routers mount and nest.** A router is a value that knows nothing of where it is mounted, so one
  router can be mounted in several places and composed from smaller ones to any depth.
  [Routers](/guide/routers/), [mounting and scopes](/guide/mounting/).
- **Dispatch by specificity, checked before serving.** A literal segment beats a parameter, which
  beats a wildcard, wherever and in whatever order the routes were declared. Two routes that would
  match the same paths are an error from `compile`, not a surprise in production.
  [Patterns and specificity](/guide/patterns/).
- **Typed handlers, checked against their patterns.** A handler's parameter types say what it reads:
  route parameters by position, a query, a body, the whole request. A handler that reads a parameter
  its route does not bind is refused at `compile`; a value that does not parse is a `400` naming it.
  [Typed handlers](/guide/typed-handlers/).
- **Middleware scoped to a subtree.** A middleware is a function from handler to handler. It covers
  the router it is added to and everything mounted under it, the `404` and `405` answers included,
  and nothing else. [Middleware](/guide/middleware/).
- **Add-ons, not a monolith.** Core depends only on Avin's standard library. CORS, rate limits,
  access logs, compression, metrics, health checks and static files are separate packages you take
  as you need them. [Add-ons](/addons/).

Start with [getting started](/getting-started/), then read the [guide](/guide/) in order.
