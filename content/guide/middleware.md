---
title: Middleware
summary: Functions from handler to handler, scoped to a router's subtree, the 404 and 405 included.
weight: 4
---

## A middleware is a function

A `Middleware` is a `Handler -> Handler`: it is given the handler it covers and answers the handler
that runs in its place. That handler may call the one it was given, change the request on the way
in or the response on the way out, or answer without calling it at all. There is no `next()` and no
shared context object; what runs is plain function composition.

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{get, Middleware, router, scope, use}

val traced: Middleware = h -> r -> h(r).withHeader("X-Traced", "yes")

forbidden() -> Response = Response.text(403, "admins only")

isAdmin(r: ServerRequest) -> bool = r.header("X-Admin") == Some("yes")

val requireAdmin: Middleware = h -> r -> if isAdmin(r) then h(r) else forbidden()

stats(r: ServerRequest) -> Response = Response.text(200, "stats")

home(r: ServerRequest) -> Response = Response.text(200, "home")

val app = router
  use(traced)
  scope("/admin")
    use(requireAdmin)
    get("/stats", stats)
  get("/", home)
```

`traced` calls its handler and marks the response. `requireAdmin` calls its handler only for a
request carrying `X-Admin: yes`, and answers `403` itself otherwise.

As a builder, the same router is
`router().use(traced).mount("/admin", router().use(requireAdmin).get("/stats", stats)).get("/", home)`.

## Scope

`use` covers every route in its router's subtree: the router's own routes and those of every router
mounted under it, whether they are declared before or after the `use`, and nothing outside it. In a
block, that is the block's subtree, so a `use` inside a `scope` covers only that scope.

Here `/admin/stats` runs `traced`, then `requireAdmin`, then `stats`; `/` runs `traced` and `home`,
and never `requireAdmin`.

## Order

Middleware run in the order written, the first outermost, and a parent's outside its child's.
`use` takes several at once:

```avin
wrap(label: string) -> Middleware = h -> r -> relabel(label, h(r))

relabel(label: string, inner: Response) -> Response
  Response.text(inner.status, s"$label(${inner.text})")

val layered = router
  use(wrap("outer"), wrap("inner"))
  scope("/deep")
    use(wrap("scoped"))
    get("/", _ -> Response.text(200, "handler"))
```

`/deep` answers `outer(inner(scoped(handler)))`.

## Unmatched requests

Middleware covers every request under its router's prefix, not only those a route answers. The
table's own `404` and `405` run through the same chain, standing where a handler would, so the
root's middleware sees every request the server answers:

- a `405` runs the middleware shared by every route that matches the path;
- a `404` runs that of the router mounted at the most specific prefix the path reaches, and where
  several routers are mounted there, only what they share.

In the example above, `/nothing` answers `404` carrying `X-Traced`. `/admin/nothing` reaches the
`/admin` scope, so it runs `requireAdmin` too: it answers `403` without `X-Admin`, and `404` with it.
A `POST /` answers `405`, marked by `traced`.

This is what lets an access log record a mistyped path, a CORS middleware give a browser the
headers it needs to read an error, and an authentication middleware refuse to say which paths exist.

A router mounted at `/` shares its parent's prefix, so a `404` there runs only the middleware the
two share. To cover the whole server, `use` the middleware in the root router.

## Middleware that takes options

A middleware with options is a function answering a `Middleware`, as `wrap` above is. The
[add-ons](/addons/) are written this way: `cors(policy)`, `rateLimit(10, seconds(1))`,
`accessLog()`, each attached with `use` like any other.
