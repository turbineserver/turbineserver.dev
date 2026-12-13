---
title: access-log
summary: One line for each request, plain or JSON, and a request id the handler and the client share.
weight: 3
---

A middleware writing one line for each request it covers: its method, path, status, the bytes of
its body, how long it took, its request id, the client's address and the pattern of the route that
answered it. Each request is given an id, which the handler reads and the client gets back.

```hocon
dependencies {
  access-log { git = "github.com/turbineserver/access-log", version = "0.0.2" }
}
```

Source: [github.com/turbineserver/access-log](https://github.com/turbineserver/access-log).

## Using it

`accessLog()` makes a `Middleware`, attached with `use` like any other:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.access_log.accessLog
import dev.turbineserver.turbine.{get, put, router, scope, use}

items(r: ServerRequest) -> Response = Response.text(200, "the items")

saveItem(r: ServerRequest) -> Response = Response.text(200, s"saved ${r.param("id")}")

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  scope("/api")
    use(accessLog())
    get("/items", items)
    put("/items/:id", saveItem)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

`PUT /api/items/7` from `127.0.0.1` writes to standard error

```text
PUT /api/items/7 200 7 0.2ms id=5f0c…e1 remote=127.0.0.1 route=/api/items/:id
```

and a mistyped `GET /api/itemz` writes `GET /api/itemz 404 … route=-`. `/health` is outside the
scope and is not logged.

## The line

A plain line is the method, the decoded path, the status, the body's length in bytes, the time the
handler took, then `id=`, `remote=` and `route=`. What is not known is written `-`, and the path's
and the route's spaces, quotes, backslashes and control characters are written `%XX`, so a line is
always one line of fields.

`route` is the full pattern of the route that answered, as turbine sets it on the request
(`ServerRequest.route`), its mount prefixes included: `/api/items/:id`, not `/api/items/7`. A
request the table answers itself, its `404` or `405`, has no route.

With `format = JsonLines` each line is a JSON object, what is not known being `null`:

```text
{"id":"5f0c…e1","method":"PUT","path":"/api/items/7","status":200,"bytes":7,"micros":212,"remote":"127.0.0.1","route":"/api/items/:id"}
```

## The options

| Option | Default | Meaning |
|---|---|---|
| `sink` | `standardError` | Where a line goes: called once for each line, which has no line end. |
| `format` | `PlainLines` | `PlainLines` or `JsonLines`. |
| `clock` | the monotonic clock | What the time a request took is read by. |
| `ids` | `newRequestId` | What makes a request id where the request brings none: 32 random hexadecimal digits. |

`accessLog(logger)` writes through an `avin.log` `Logger` instead: an `Info` record `request` with
the fields `id`, `method`, `path`, `status`, `bytes`, `micros`, `remote` and `route`, those not
known left out. It takes `clock` and `ids` as above.

## The request id

The id travels in `X-Request-Id`. A request bringing one of 1 to 128 ASCII letters, digits and
`-._:+/=@` keeps it; any other is given a new one from `ids`, replacing whatever it brought. The
handler finds the id in the request's `X-Request-Id`, and the response carries it back unless the
handler set one of its own.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included, so a mistyped path or a wrong method is logged, with no route. A
handler that traps is logged too, once, by the request's failure observer: its line has the status
of the response the server sends, `500` unless an observer inside the middleware decided another,
the route that matched, and the time up to the failure. The failure's text is not in the line; the
server reports it. The observer returns the response it was given, so the access log never changes
what is sent. To log the whole server,
`use(accessLog())` in the root router, after [`trustedProxies`](/guide/proxy/) where there is a
proxy in front, so `remote` is the client.
