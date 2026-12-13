---
title: Behind a reverse proxy
summary: Reading the client's address, scheme and host from the proxies you trust, and from no one else.
weight: 9
---

A proxy in front of the server reports the client's address, scheme and host in `Forwarded`, or in
`X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host`. But any client can send those
headers too. `trustedProxies` takes the CIDR blocks the proxies' connections come from, and
believes the headers only from a peer in one of them:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{get, router, trustedProxies, use}

whoami(r: ServerRequest) -> Response
  val client = r.remote.getOrElse("-")
  val host = r.host.getOrElse("-")
  Response.text(200, s"$client ${r.scheme.getOrElse("http")} $host")

val app = router
  use(trustedProxies(["10.0.0.0/8", "fd00::/8"]))
  get("/whoami", whoami)
```

As a builder, `router().use(trustedProxies(["10.0.0.0/8", "fd00::/8"])).get("/whoami", whoami)`.

From a trusted proxy, every middleware and handler inside it reads the client from the request's
`remote`, `scheme` and `host`, as it would with no proxy in front, and the proxy itself from
`forwarding`. A request from `10.0.0.2` carrying `X-Forwarded-For: 6.6.6.6, 203.0.113.9`,
`X-Forwarded-Proto: https` and `X-Forwarded-Host: api.example` answers
`203.0.113.9 https api.example`. The same request straight from `198.51.100.7` answers
`198.51.100.7 http` and its own `Host`: from any other peer the forwarding headers are removed, so
nothing downstream can mistake a client's claim for a proxy's.

## How the client is found

- `Forwarded` is read where the request has it, and the `X-Forwarded-` headers where it has not.
  Several header lines of one name count as one list.
- The addresses are walked from the last, the nearest hop, towards the first. Each address that is
  itself trusted is another proxy; the first that is not is the client. So an address a client
  wrote at the front of the list, like `6.6.6.6` above, is never believed.
- An address that is not one (`unknown`, an obfuscated `_hidden`), a malformed list, or more than
  `maxHops` entries (32 unless given) makes the headers worthless: the client is the peer, and no
  scheme or host is given.
- The scheme and host are those the outermost trusted proxy wrote. The scheme is `http` or
  `https`, the host a name or IP literal with an optional port, both given in lower case.

Addresses are given in their shortest form (`::1`, IPv4-mapped addresses as IPv4), so one client is
always one text, which is what a rate limiter keys its buckets by.

## Where to attach it

Attach it **at the root**, so it covers the table's `404` and `405` too, and **before** anything
that reads the client: an access log, a [rate limiter](/addons/rate-limit/), or a middleware
setting how a body is decoded.

## The parts

`trustedProxies(trusted, maxHops = 32)` is `TrustedProxies(trusted, maxHops).middleware`. Make a
`TrustedProxies` to keep it, and ask it directly; a `Cidr` is one block:

```avin
import dev.turbineserver.turbine.{Cidr, TrustedProxies}

val proxies = TrustedProxies(["10.0.0.0/8", "2001:db8::/32"], maxHops = 8)

val internal = Cidr("192.168.0.0/16")
```

`proxies.isTrusted("10.20.30.40")` and `internal.contains("192.168.4.2")` are both `true`. A block
is written `10.0.0.0/8`, `2001:db8::/32`, or a single address; a text that is not a block, or a hop
limit below one, traps where the value is made.
