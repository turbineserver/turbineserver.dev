---
title: metrics
summary: Requests counted and timed by the route that answered them, exposed to Prometheus.
weight: 5
---

A middleware that counts and times the requests of a router's subtree, labelled by the route that
answered them, and a handler that exposes them to Prometheus. The metrics are kept in an
`avin.metrics` registry from Avin's standard library, which may hold the program's own counters,
gauges and histograms beside them.

```hocon
dependencies {
  metrics { git = "github.com/turbineserver/metrics", version = "0.0.2" }
}
```

Source: [github.com/turbineserver/metrics](https://github.com/turbineserver/metrics).

## Using it

A `Metrics` holds the request families. Its `middleware` is a `Middleware`, attached with `use`,
and its `handler` answers the exposition, given to a route:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.metrics.Metrics
import dev.turbineserver.turbine.{get, put, router, scope, use}

user(r: ServerRequest) -> Response = Response.text(200, s"user ${r.param("id")}")

saveUser(r: ServerRequest) -> Response = Response.text(200, s"saved ${r.param("id")}")

val requests = Metrics()

val app = router
  get("/metrics", requests.handler)
  scope("/api")
    use(requests.middleware)
    get("/users/:id", user)
    put("/users/:id", saveUser)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

After `GET /api/users/7`, `GET /api/users/8` and `GET /api/nothing`, `GET /metrics` answers, among
its lines:

```text
http_requests_total{method="GET",route="/api/users/:id",status="2xx"} 2
http_requests_total{method="GET",route="unmatched",status="4xx"} 1
```

## What is counted

| Family | Kind | Labels | Meaning |
|---|---|---|---|
| `http_requests_total` | counter | `method`, `route`, `status` | Requests answered. |
| `http_request_duration_seconds` | histogram | `method`, `route` | Time from the request reaching the middleware to its response. |
| `http_requests_in_flight` | gauge | | Requests being answered now. |

`route` is the full pattern of the route that matched, mount prefixes included, so `/api/users/7`
and `/api/users/8` are both `/api/users/:id`, and the series stay as few as the routes however many
paths clients ask for. A request the table answers `404` or `405` itself is counted under
`unmatched`. `method` is the request's method where HTTP defines it and `_other` otherwise, and
`status` is the status class, `2xx`.

| Option | Default | Meaning |
|---|---|---|
| `buckets` | `defaultBuckets`, 5 ms to 10 s | The histogram's upper bounds, in increasing order, each above zero. |
| `clock` | `monotonic` | The clock read before and after the handler. |
| `registry` | a new `Registry()` | Where the families are kept. |
| `maxSeries` | `defaultMaxSeries` of `avin.metrics` | The most series a family holds. |
| `unmatched` | `"unmatched"` | The route label of a request no route matched. |

Buckets out of order, or one not above zero, trap where the `Metrics` is made, and so does a second
`Metrics` in one registry. `observe(method, route, status, took)` counts a request answered some
other way, and `metricsHandler(registry)` exposes any registry without a `Metrics`.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included. Used in the root router it counts every request the server answers.
Attach it with `use` rather than wrapping the table's `handle` in it: outside the table it runs
before any route is matched, and would count every request as `unmatched`.

A handler that traps is answered `500` by the server, outside the middleware, which never returns.
The middleware registers a failure observer on each request, which the server tells: the request is
counted as `5xx` under the route it matched, and leaves `http_requests_in_flight`, as any other. With
nested routers each using the middleware, each counts the trapped request it covers.
