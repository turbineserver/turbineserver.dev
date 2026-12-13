---
title: Compiling and serving
summary: The route table, the problems compile reports, error pages, and handing the table to the server.
weight: 11
---

## Compiling

`compile()` walks the router's tree once into a `RouteTable`, a segment trie that answers each
request without scanning the routes. It answers `Err` with **every** problem found rather than the
first, each a `RouteError` naming the full patterns of the routes it concerns:

| Problem | Example |
|---|---|
| `SamePaths` | Two routes of one method matching exactly the same paths: `/users/:id` and `/users/:name`. |
| `DuplicateRoute` | A route declared twice. |
| `MalformedPattern` | An empty parameter name, a `*name` before the last segment, a name bound twice along the full pattern, or a pattern not beginning with `/`. |
| `BadPrefix` | A mount prefix ending with `/` or holding a `*name`; the routes under it are left out. |
| `BadMethod` | A method that is not an HTTP token. |
| `HandlerMismatch` | A typed handler that does not fit its route; see [replies and errors](/guide/replies/#handlers-that-do-not-fit), and [streamed bodies](/guide/streaming/#checked-before-serving) for a body read both whole and as it arrives. |

A program reports them and stops, rather than serving a tree with a hole in it:

```avin
import avin.process
import dev.turbineserver.turbine.{get, router}

val app = router
  get("/", () -> "hello")
  get("/users/:id", (id: long) -> s"user $id")

main()
  val table = app.compile() match
    Ok(t) -> t
    Err(problems) ->
      for p in problems
        eprintln(p.message)
      process.exit(1)
  val server = table.serve("127.0.0.1", 8080).ok.get
  server.join()
```

## Serving

`table.serve(host, port)` listens and answers every request through the table; `table.serveUnix(path)`
does the same on a Unix socket. Both serve the table with the engine's `serve`, each setting as `serve`
takes it, and hand it the table's `handle`, its `streamsBody` (which requests [stream their
body](/guide/streaming/)) and its error page. Every connection and every request runs on a
lightweight thread, so a handler may block on a database or another service without holding up the
rest. A table is immutable and shared freely between those threads.

The table's `handle` is the `Handler` the engine's `serve` takes, so `http.serve(host, port,
table.handle)` serves it too, but reads every request body whole unless it is given `streamsBody =
table.streamsBody` as well.

Port `0` asks for any free port, and `server.port()` says which was given, which is how a test
serves a table without choosing a port.

For production, a server is served through a [`Lifecycle`](/guide/lifecycle/) instead: it starts the
services the application needs before the server listens, stops the server in the order a load
balancer needs on `SIGTERM` or `SIGINT`, and stops the services after the last request.

## Error pages

The bodies of the table's own `404` and `405`, and of every other error, are rendered by the
router's error format, which the [errors](/guide/errors/) page describes. The table's `errorPage`
renders the answers the server makes before a route has the request (`408`, `413`) in the root's
format; `table.serve` hands it to the engine, and a program serving `table.handle` with the engine's
`serve` directly passes it as `errors = table.errorPage`.

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.errorFormat

val api = router
  errorFormat((e, _) -> Response.json(e.status, s"{\"status\": ${e.status}}"))
  get("/", () -> "hello")
```

A `GET /nowhere` of `api`'s table answers `404` with `{"status": 404}`. The status is always the
error's, whatever the format answers, and a `405` keeps its `Allow` header.

## Asking the table

Beside answering requests, a table says how it would answer one, and what it holds:

- `table.handle(request)` answers a request directly, without a network: the way to test an
  application.
- `table.dispatch(request)` says how the table would answer without running anything: `Matched`
  with the route's full pattern and the parameters it binds, `MethodNotAllowed` with the methods
  that would be allowed, or `NotFound`.
- `table.endpoints` lists every route with its method, full pattern, handler, the middleware
  covering it and whether it `streams` its body, in the order the tree declares them.

```avin
import avin.net.http.ServerRequest
import dev.turbineserver.turbine.{Matched, MethodNotAllowed, NotFound, RouteTable}

shown(param: (string, string)) -> string = s"${param.0}=${param.1}"

describe(table: RouteTable, method: string, target: string) -> string =
  table.dispatch(ServerRequest(method, target)) match
    Matched(pattern, _, params) -> s"$pattern ${params.map(shown).mkString(" ")}"
    MethodNotAllowed(allow) -> s"405, allow ${allow.mkString(", ")}"
    NotFound -> "404"
```

Of `app`'s table, `describe(table, "GET", "/users/7")` is `/users/:id id=7`,
`describe(table, "POST", "/")` is `405, allow GET, HEAD`, and `describe(table, "GET", "/x")` is
`404`. `table.endpoints.map(e -> s"${e.method} ${e.pattern}")` is `["GET /", "GET /users/:id"]`,
which makes a startup log of the routes, or a test that none went missing, one line.
