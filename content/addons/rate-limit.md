---
title: rate-limit
summary: A token bucket for each client, 429 Too Many Requests with Retry-After when it runs dry.
weight: 2
---

A middleware giving each client a token bucket. A request takes a token, and one arriving at an
empty bucket is answered `429 Too Many Requests` with a `Retry-After` saying, in whole seconds, when
the next token comes; it never reaches the handler. Clients are told apart by their address unless
the limiter is given a key of its own, such as an API key header.

```hocon
dependencies {
  rate-limit { git = "github.com/turbineserver/rate-limit", version = "0.0.7" }
}
```

Source: [github.com/turbineserver/rate-limit](https://github.com/turbineserver/rate-limit).

## Using it

`rateLimit(rate, per)` makes a `Middleware`, attached with `use` like any other:

```avin
import avin.net.http.{Response, ServerRequest}
import avin.time.{minutes, seconds}
import dev.turbineserver.rate_limit.rateLimit
import dev.turbineserver.turbine.{get, post, router, scope, use}

items(r: ServerRequest) -> Response = Response.text(200, "the items")

login(r: ServerRequest) -> Response = Response.text(200, "welcome")

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  scope("/api")
    use(rateLimit(10, seconds(1), burst = 20))
    get("/items", items)
  scope("/login")
    use(rateLimit(5, minutes(1)))
    post("/", login)

main()
  val table = app.compile().ok.get
  val server = table.serve("127.0.0.1", 8080).ok.get
  server.join()
```

A client may send 20 requests under `/api` at once and 10 a second after that, and 5 logins a
minute. `/health` is not limited.

## The limiter

`rateLimit(rate, per, burst, key, maxKeys)` is `RateLimiter(rate, per, burst, key, maxKeys).middleware`.
Each `rateLimit` call makes buckets of its own; make a `RateLimiter` once and attach its
`middleware` in several routers for one bucket per client across all of them, or to read its state.

| Option | Default | Meaning |
|---|---|---|
| `rate` | required | Tokens put back in a bucket every `per`. |
| `per` | required | The time over which `rate` tokens come. |
| `burst` | `rate` | Tokens a bucket starts with and holds at most: the requests a client may send at once. |
| `key` | `clientAddress` | What a request's bucket is kept by: the client's address, or `""` for a request with none. |
| `maxKeys` | `10000` | Buckets held at most. Making one more first forgets every bucket full again, and where none is, the one nearest to full. |
| `clock` | `monotonic` | Where the time is read (`RateLimiter` only), so a test can move it itself. |

A `rate`, `burst` or `maxKeys` below one traps where the limiter is made, and so does a `per` too
short to give each token a whole microsecond. `limiter.admit(key)` takes a token from `key`'s bucket
by hand, answering `Ok(())` or `Err` of how long until the next, and `limiter.size` says how many
buckets are held.

## Behind a proxy

The client's address is the request's `remote`. Behind a reverse proxy that is the proxy's address,
so every client would share the proxy's one bucket. turbine's
[`trustedProxies`](/guide/proxy/), attached in the root router before `rateLimit`, puts the client's
own address in `remote` first, and then each client has a bucket of its own:

```avin
import dev.turbineserver.turbine.trustedProxies

val proxied = router
  use(trustedProxies(["10.0.0.0/8"]))
  use(rateLimit(10, seconds(1)))
  get("/items", items)
```

A request from a peer outside the trusted blocks keeps its own address, whatever it forwards, so a
client cannot dodge its bucket by sending `X-Forwarded-For` itself.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included: a request for a path or a method with no route takes a token like any
other, so probing for paths is limited too. To limit the whole server, `use(rateLimit(…))` in the
root router.

## Error format

The `429` is a turbine `StatusError` rendered through `errorResponse`, so it takes the `errorFormat` of
the router whose subtree the request falls in, the same as every other error of the application, and
`plainErrors` (the body `Too Many Requests`) where none is set. `Retry-After` is the error's own
header, so it is sent whatever the format answers.

```avin
import dev.turbineserver.turbine.errorFormat

val limited = router
  errorFormat((e, _) -> Response.text(e.status, s"error ${e.status}"))
  use(rateLimit(10, seconds(1)))
  get("/items", items)
```
