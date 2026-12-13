---
title: cors
summary: Cross-origin resource sharing, the browser's preflight answered by the middleware.
weight: 1
---

A middleware that lets a browser page from another origin call an API. A request from an origin the
policy allows is answered with `Access-Control-Allow-Origin`, and a preflight, the `OPTIONS` request
a browser sends first to ask whether the real one may be made, is answered `204` by the middleware
itself. A path needs no `OPTIONS` route for its preflight to be answered.

```hocon
dependencies {
  cors { git = "github.com/turbineserver/cors", version = "0.0.2" }
}
```

Source: [github.com/turbineserver/cors](https://github.com/turbineserver/cors).

## Using it

`cors(policy)` makes a `Middleware` from a `Cors` policy, attached with `use` like any other:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import avin.time.seconds
import dev.turbineserver.cors.{cors, Cors}
import dev.turbineserver.turbine.{get, put, router, scope, use}

items(r: ServerRequest) -> Response = Response.text(200, "the items")

saveItem(r: ServerRequest) -> Response = Response.text(200, s"saved ${r.param("id")}")

val allowed = ["https://app.example"]

val policy = Cors(origins = allowed, methods = ["GET", "PUT"], maxAge = Some(seconds(600)))

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  scope("/api")
    use(cors(policy))
    get("/items", items)
    put("/items/:id", saveItem)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

A page on `https://app.example` may read `/api/items` and send `PUT /api/items/7`. The browser's
preflight `OPTIONS /api/items/7` is answered `204` with `Access-Control-Allow-Methods: GET, PUT`
without reaching `saveItem`, and the response to the `PUT` carries
`Access-Control-Allow-Origin: https://app.example`. `/health` is outside the scope and carries no
CORS header.

## The policy

`Cors(...)` takes these options, each with a default:

| Option | Default | Meaning |
|---|---|---|
| `origins` | `["*"]` | The origins allowed, compared exactly as a browser sends them; `"*"` allows any. |
| `allowOrigin` | none allowed | A predicate allowing further origins, beside `origins`. |
| `methods` | `["GET", "HEAD", "POST"]` | The methods a preflight may ask for, compared with regard to case. |
| `headers` | `[]` | The request headers a preflight may ask for, compared without regard to case; empty allows whatever is asked. |
| `exposed` | `[]` | The response headers a page may read, sent as `Access-Control-Expose-Headers`. |
| `credentials` | `false` | Whether a page may send cookies and read the answer, sent as `Access-Control-Allow-Credentials: true`. |
| `maxAge` | `None` | How long a browser may keep a preflight's answer, sent in whole seconds as `Access-Control-Max-Age`. |

Where `origins` holds `"*"` and credentials are not allowed, every allowed response says
`Access-Control-Allow-Origin: *`. Otherwise the request's origin is echoed and the response carries
`Vary: Origin`, merged into any `Vary` the handler set. `"*"` together with `credentials = true`
traps where the policy is made, since a browser refuses that answer; name the origins, or give
`allowOrigin`. A negative `maxAge` traps too. `policy.allows(origin)` says whether an origin is
allowed.

A request with no `Origin` is passed to the handler untouched, and so is one from an origin not
allowed, whose answer carries no CORS header. A preflight from an origin not allowed, or asking for
a method or header the policy does not name, is still answered `204`, but with no
`Access-Control-Allow-*` header, which is how a browser is told to refuse.

## When a handler traps

A handler that traps is answered `500` by the server. The middleware registers a failure observer
(`ServerRequest.onFailed`) on every request it covers, so that `500` carries the same headers a
normal response would have had for that request: `Access-Control-Allow-Origin`,
`Access-Control-Allow-Credentials` and `Access-Control-Expose-Headers` for an allowed origin, only
`Vary` for one not allowed. A browser page then reads the `500` and not a CORS error. The status,
reason and body the server chose are left as they were.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included, so a mistyped path or a wrong method still answers with the CORS
headers a page needs to read the error. To cover the whole server, `use(cors(…))` in the root
router.
