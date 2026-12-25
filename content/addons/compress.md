---
title: compress
summary: gzip and deflate responses for the clients that accept them, and compressed request bodies decoded.
weight: 4
---

A middleware that compresses the responses of a router's subtree in `gzip` or `deflate` for the
clients that accept it, and decompresses the request bodies clients send compressed. The coding is
chosen from the request's `Accept-Encoding`, q-values and all, and only responses worth compressing
are touched: not small ones, not images, archives and other formats compressed already, not
responses that carry a coding of their own.

```hocon
dependencies {
  compress { git = "github.com/turbineserver/compress", version = "0.0.6" }
}
```

Source: [github.com/turbineserver/compress](https://github.com/turbineserver/compress).

## Using it

`compress(policy)` makes a `Middleware` from a `Compression` policy; `compress()` applies the
default one:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.compress.{compress, Compression}
import dev.turbineserver.turbine.{get, post, router, scope, use}

report(r: ServerRequest) -> Response = Response.json(200, "[" + "1, ".repeat(400) + "1]")

upload(r: ServerRequest) -> Response
  Response.text(200, s"received ${r.body.length} bytes")

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  scope("/api")
    use(compress(Compression(minBytes = 512)))
    get("/report", report)
    post("/upload", upload)

main()
  val table = app.compile().ok.get
  val server = table.serve("127.0.0.1", 8080).ok.get
  server.join()
```

A client sending `Accept-Encoding: gzip, deflate` is answered `/api/report` in `gzip`, with
`Content-Encoding: gzip` and `Vary: Accept-Encoding`; one sending none is answered it plain, still
with `Vary`. A `POST /api/upload` whose body is sent with `Content-Encoding: gzip` reaches `upload`
decompressed. `/health` is outside the scope and is never compressed.

## The policy

| Option | Default | Meaning |
|---|---|---|
| `level` | `6` | The compression level, 0 (stored, never smaller) to 9 (smallest). |
| `minBytes` | `1024` | The smallest body compressed; a smaller one is sent as it is. |
| `maxDecodedBytes` | `1048576` | The most a buffered request body may decompress to; past it the request is answered `413`. |
| `decodesRequests` | `true` | Whether request bodies sent in `gzip`, `x-gzip` or `deflate` are decompressed for the handler. |
| `compressible` | `compressibleType` | Whether a response of a media type (lower case, without its parameters) is worth compressing. |

A level outside 0 to 9, or a negative `minBytes` or `maxDecodedBytes`, traps where the policy is
made. `compressibleType` says no to images other than SVG, BMP and icons, to video, audio, fonts
other than TrueType and OpenType, archives and other compressed formats, PDF and
`application/octet-stream`, and yes to every other type.

**Choosing the coding.** `gzip` and `deflate` are read from `Accept-Encoding` with their q-values,
`gzip` chosen where the two are preferred alike; codings the middleware does not have, such as
`br`, are passed over. A request that refuses identity and accepts neither coding is answered `406`
before the handler is called.

**What is left alone.** A response to a `HEAD`, a `204`, `206` or `304`, one carrying a
`Content-Range`, a `Content-Encoding` of its own or `Cache-Control: no-transform`, one of a type not
worth compressing, or one under `minBytes`, is sent as the handler answered it.

**A compressed response** has its `Content-Length` dropped for the server to write the new one, and
a strong `ETag` made weak. A streamed response stays streamed, each write compressed and sent at
once, so server-sent events still arrive one by one.

**Request bodies.** A buffered body in `gzip`, `x-gzip` or `deflate` is decompressed whole within
`maxDecodedBytes`; a corrupt or truncated one is answered `400`, one past the limit `413`, and any
other coding, or more than one, `415` with `Accept-Encoding: gzip, deflate`, the handler not called.

**Refusals.** Every refusal is rendered by the router's [error format](/guide/errors/), its reason the
error's detail, so under `plainErrors` the body says why:

| Status | Body under `plainErrors` |
|---|---|
| `400` | `the body does not decompress` |
| `406` | `the request accepts neither gzip nor deflate, and refuses an uncompressed response` |
| `413` | `the decompressed body is over the limit of 1048576 bytes` |
| `415` | ``the content coding `br` is not supported`` |
| `415` | ``more than one content coding, `gzip, gzip`, is not supported`` |

A `415` quotes what the client sent, so an error format that writes HTML or JSON escapes the detail.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included. To cover the whole server, `use(compress(…))` in the root router.
Covered twice, a response is compressed once.
