---
title: proxy
summary: A reverse proxy handler forwarding requests to several upstream servers, passing over the ones that fail, with optional health checks.
weight: 9
---

A `ReverseProxy` is a handler forwarding each request to one of several upstream HTTP servers and
answering with what the upstream answers, its body passed on as it arrives. The upstreams take turns;
one that cannot be reached is passed over for a while, and health checks, where asked for, pass over
one failing its check until it passes again.

```hocon
dependencies {
  proxy { git = "github.com/turbineserver/proxy", version = "0.0.2" }
}
```

Source: [github.com/turbineserver/proxy](https://github.com/turbineserver/proxy). This add-on makes a
turbine server the proxy; for a turbine server running behind one, see
[behind a reverse proxy](/guide/proxy/).

## Using it

A `ReverseProxy` is made with the upstreams' URLs. Its `routes` is a router forwarding every path
under where it is mounted, for `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE` and `OPTIONS`, and
`stripPrefix` takes the mount's prefix off the path the upstream sees:

```avin
import avin.net.http.Response
import avin.time.seconds
import dev.turbineserver.proxy.{HealthCheck, ReverseProxy}
import dev.turbineserver.turbine.{get, lifecycle, mount, router}

val api = ReverseProxy(
  ["http://10.0.0.5:8080", "http://10.0.0.6:8080"],
  stripPrefix = "/api",
  healthCheck = Some(HealthCheck("/health", seconds(5)))
)

val app = router
  get("/status", _ -> Response.text(200, "ok"))
  mount("/api", api.routes)

main()
  val table = app.compile().ok.get
  lifecycle([api]).serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

Here `/api/users/7?full=1` reaches an upstream as `/users/7?full=1`, the two upstreams taking turns,
and `/api` itself as `/`. An upstream URL may carry a path of its own, `http://10.0.0.5:8080/app`,
which goes before the request's. For a single route, `api.handler` is the handler alone.

## What is forwarded

The method, the path, the query as it was written, the headers and the body. The hop-by-hop headers,
`Connection` and the headers it names, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`,
`Proxy-Connection`, `TE`, `Trailer`, `Transfer-Encoding` and `Upgrade`, describe one connection and
are not forwarded, in either direction. The `Host` sent is the upstream's own unless
`preserveHost = true` asks for the client's.

The upstream is told who asked with `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` and
`Forwarded`. Any of these a client sends are replaced, so a client cannot claim another address,
unless turbine's [`trustedProxies`](/guide/proxy/) runs first and finds the request came through a
trusted proxy: then the chains that proxy sent are kept and the peer added to them, and the protocol
and host it reported are passed on. The protocol is otherwise `scheme`, `http` unless given.

The response's status, headers and body are passed on as the upstream sent them, the body as it
arrives, so a stream of server-sent events flows through. Redirects are passed on, not followed.

The request's body is passed on as it arrives too, a few pieces of 64 KiB held at most, with its
`Content-Length` where the client gave one and chunked otherwise. `routes` takes every body unread; a
route of your own does where it is [streaming](/guide/streaming/), and otherwise the server reads the
body whole first. An upstream may answer before the body has ended, and its answer is passed on at
once.

A body over `maxBodyBytes` (100 MiB unless given) is answered `413`: one whose `Content-Length` says
so without an upstream being asked, and a chunked one when it passes the limit, where no response has
begun.

## When a body breaks off

A part is never passed on as the whole, in either direction:

- A request's body that breaks off, its client gone or its limit passed, breaks off the upstream's
  request. The upstream is not passed over for it.
- A response's body that breaks off, chunked or of a given length, ends the client's response as
  broken. The server counts that request as failed and tells its failure observers why.

## When an upstream fails

| What happens | Answer | The upstream |
|---|---|---|
| it refuses the connection | the next upstream is tried; `502` once none is left | passed over for `cooldown` |
| it does not answer within `timeout` (`connectTimeout` to connect) | `504` | passed over for `cooldown` |
| any other failure before it answers | `502` | passed over for `cooldown` |
| every upstream is being passed over | `502` | |

Only a refused connection sends a request to another upstream, since none of its body has gone then.

Each answer is a turbine `StatusError`, rendered by the `errorFormat` in scope as every error of the
application is. The defaults are a `timeout` of 30 seconds, a `connectTimeout` of 5 and a `cooldown`
of 10. `available` lists the upstreams not being passed over now.

## Health checks

With `healthCheck = Some(HealthCheck(path, interval))`, each upstream is asked `GET path` every
`interval`, answered within the check's `timeout` (2 seconds unless given): `2xx` or `3xx` is healthy,
and anything else, or no answer, passes the upstream over until a later check finds it healthy, which
also ends any cooldown. A `ReverseProxy` is a turbine `Service`: given to the
[lifecycle](/guide/lifecycle/), as above, it checks every upstream once before the server listens,
then every interval until the lifecycle stops it. Without a health check its start does nothing and
its stop closes the connections it keeps.

## What it does not do

- A request to upgrade to a WebSocket is answered `501`: WebSocket connections are not forwarded.
