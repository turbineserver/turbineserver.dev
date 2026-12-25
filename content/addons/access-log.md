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
  access-log { git = "github.com/turbineserver/access-log", version = "0.0.8" }
}
```

Source: [github.com/turbineserver/access-log](https://github.com/turbineserver/access-log).

## Using it

`accessLog()` makes a `Middleware`, attached with `use` like any other:

```avin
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
  val server = table.serve("127.0.0.1", 8080).ok.get
  server.join()
```

`PUT /api/items/7` from `127.0.0.1` writes to standard error

```text
PUT /api/items/7 200 7 0.2ms id=5f0c…e1 remote=127.0.0.1 route=/api/items/:id
```

and a mistyped `GET /api/itemz` writes `GET /api/itemz 404 … route=-`. `/health` is outside the
scope and is not logged.

## The line

A plain line is the method, the decoded path (never the query), the status, the body's length in
bytes, the time the handler took, then `id=`, `remote=` and `route=`. What is not known is written
`-`. In the method, the path, the address and the route, the [characters escaped](#what-is-escaped)
are written as the `%XX` of their UTF-8 bytes, so a line is always one line of fields, and
percent-decoding a field once gives back exactly what it was. A path holding a space is logged with
`%20`, and one holding the three characters `%20` (sent as `%2520`) with `%2520`. Other characters
beyond ASCII are written as they are: `/caf%C3%A9` is logged `/café`.

`route` is the full pattern of the route that answered, as turbine sets it on the request
(`ServerRequest.route`), its mount prefixes included: `/api/items/:id`, not `/api/items/7`. A
request the table answers itself, its `404` or `405`, has no route.

With `format = JsonLines` each line is a JSON object, what is not known being `null`:

```text
{"id":"5f0c…e1","method":"PUT","path":"/api/items/7","status":200,"bytes":7,"micros":212,"remote":"127.0.0.1","route":"/api/items/:id"}
```

In a string, a quote, a backslash and the [characters escaped](#what-is-escaped) are written as JSON
escapes: `\"`, `\\`, `\n`, `\r`, `\t`, and `\uXXXX` for the rest.

## What is escaped

These are escaped in the forms marked. "Logger" is `accessLog(logger)`.

| Characters | Code points | Plain and logger | JSON lines |
|---|---|---|---|
| Control characters, DEL included | U+0000 to U+001F, U+007F to U+009F | `%XX` | JSON escape |
| Line and paragraph separators | U+2028, U+2029 | `%XX` | `\uXXXX` |
| Text direction marks | U+061C, U+200E, U+200F | `%XX` | `\uXXXX` |
| Text direction embeddings and overrides | U+202A to U+202E | `%XX` | `\uXXXX` |
| Text direction isolates | U+2066 to U+2069 | `%XX` | `\uXXXX` |
| Quote and backslash | U+0022, U+005C | `%22`, `%5C` | `\"`, `\\` |
| Space | U+0020 | `%20` | as it is |
| Percent sign | U+0025 | `%25` | as it is |

The direction characters are escaped because they can make a line read differently from what it holds.
A right-to-left override (U+202E) in a path is `%E2%80%AE` in a plain line and `\u202E` in a JSON
line. Every other character beyond ASCII, right-to-left letters included, is written as it is.

## The options

| Option | Default | Meaning |
|---|---|---|
| `sink` | `standardError` | Where a line goes: called once for each line, which has no line end. |
| `format` | `PlainLines` | `PlainLines` or `JsonLines`. |
| `clock` | the monotonic clock | What the time a request took is read by. |
| `ids` | `newRequestId` | What makes a request id where the request brings none: 32 random hexadecimal digits. |

`accessLog(logger)` writes through an `avin.log` `Logger` instead: an `Info` record `request` with
the fields `id`, `method`, `path`, `status`, `bytes`, `micros`, `remote` and `route`, those not
known left out, after the logger's own fields and in the logger's format. The values of `method`,
`path`, `remote` and `route` are escaped as in a plain line, whatever the logger's format: a path
holding a space reaches the logger as `%20`, a new line as `%0A` and a percent sign as `%25`. It takes
`clock` and `ids` as above.

An escaped value holds nothing the logger's format escapes in turn, so it is escaped once, in both
formats: a percent sign is written `%25` and a backslash `%5C`, in a JSON line as in a text one. A text
logger puts quotes around a value holding `=`, its characters unchanged: `path="/k=v"`. The logger's
message and its own fields are written as the logger writes them.

In a JSON line no key is written twice. A field of the logger, its own or a child's, named like one
of the record's keeps its name, and the record's is written with `_2` after it, or the next free
number. A logger field named `time`, `level` or `message`, which every line has, is itself written
`time_2`, `level_2` or `message_2`:

```avin
import avin.log.{Json, Logger}

// Every line of the shop's log names the service and the path the shop is mounted at.
val shopLog = Logger(format = Json, fields = [("service", "shop"), ("path", "/shop")])

val shop = router
  scope("/shop")
    use(accessLog(shopLog))
    get("/items", items)
```

`GET /shop/items` writes

```text
{"time":"…","level":"info","message":"request","service":"shop","path":"/shop","id":"5f0c…e1","method":"GET","path_2":"/shop/items","status":200,"bytes":9,"micros":180,"remote":"127.0.0.1","route":"/shop/items"}
```

A text logger writes each key as it is, a repeated one each time. Fields named other than the
record's keep what reads the lines simple.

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
the route that matched, and the time up to the failure. The failure's text is not in the line, so a
missing map key's report, which shows a key a handler may have taken from a header or a token, never
reaches the log through it; the server reports it. The observer returns the response it was given, so the access log never changes
what is sent. To log the whole server,
`use(accessLog())` in the root router, after [`trustedProxies`](/guide/proxy/) where there is a
proxy in front, so `remote` is the client.
