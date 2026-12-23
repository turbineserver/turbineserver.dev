---
title: Streamed request bodies
summary: Routes that read a request's body a piece at a time instead of whole, the BodyStream input, which requests stream, and what a middleware sees.
weight: 10
---

## Whole by default

A route's request body is read whole before its handler is called, within the server's
`maxBodyBytes` (1 MiB unless given). That suits a JSON document and not a large upload, which would
have to fit in memory and under that limit.

A route declared with `streaming(method, pattern, handler)` streams its body instead. The server
calls the handler as soon as the request's head is read, the body still on the connection, and the
handler reads it through `bodyReader`, a piece at a time, within the limit it gives there:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{BodyStream, get, post, router, streaming}

// An upload of up to 1 GiB, read 64 KiB at a time and never held whole.
received(r: ServerRequest) -> Response
  val body = r.bodyReader(1073741824)
  var total = 0
  loop
    val piece = body.read(65536) match
      Ok(bytes) -> bytes
      Err(e) -> return Response.text(400, s"$e\n")
    if piece.isEmpty then return Response.text(200, s"${r.param("name")}: $total bytes")
    total += piece.length

val uploads = router
  streaming("PUT", "/files/:name", received)
  post("/sizes", (s: BodyStream) -> s"${s.reader().readAll().ok.get.length} bytes")
  get("/files", _ -> Response.text(200, "the files"))
```

`received` reads until a piece comes back empty, which is the end of the body, and answers how much
it saw. A body that does not read, or runs past the limit given to `bodyReader`, is the `Err` it
answers a `400` for. The routes beside it are not affected: `PUT /files/:name` streams and
`GET /files` is read whole, as it always was.

As a builder, the router is `router().streaming("PUT", "/files/:name", received)`.

## The BodyStream input

A typed handler streams its route by taking a `BodyStream`, whose `reader()` is the same reader. The
`POST /sizes` route above declares nothing but the input: it is the type that says the body is read as
it arrives, and `compile` makes the route a streaming one. A `BodyStream` may be a field of a route
data type as well, beside the parameters it binds, as any other input is:

```avin
import dev.turbineserver.turbine.{Bound, put, RouteData}

data Upload(@Bound id: long, body: BodyStream) derives RouteData

val notes = router
  put("/notes/:id", (u: Upload) -> s"${u.id}: ${u.body.reader().readAll().ok.get.length} bytes")
```

## Which requests stream

The compiled table decides which requests stream, and it chooses the route from the request's head
exactly as it dispatches: mounts, prefixes, specificity and the `GET` route a `HEAD` request takes
all decide it. A request the table answers `404` or `405` is read whole. `table.endpoints` says which
routes stream, each `Endpoint` with a `streams` flag:

```avin
val streamed = uploads.compile().ok.get.endpoints.filter(e -> e.streams).map(
  e -> s"${e.method} ${e.pattern}"
)
```

which is `["PUT /files/:name", "POST /sizes"]`.

Serving the table with `table.serve(host, port, …)` gives the engine the table's `streamsBody`, so
these requests stream. Serving `table.handle` with the engine's `serve` directly reads every body
whole unless it is given `streamsBody = table.streamsBody` too; see
[compiling and serving](/guide/serving/#serving).

## Middleware

A streamed route's `body` is empty when its handler is called, so a middleware that reads `r.body`
reads nothing on one. A middleware that must see a body, to check a signature of it say, belongs on
the routes that are read whole; one that only reads the head, as the ones on the
[middleware](/guide/middleware/) page do, covers streamed routes as it covers the rest.

## Checked before serving

A typed handler that reads the body both whole, through an add-on's body input such as `Json`, and as
it arrives, or that reads it as it arrives in two inputs, cannot be given the one body twice. `compile`
reports it as a `HandlerMismatch`, a route data field among the inputs counted:

| Problem | Meaning |
|---|---|
| `BufferedAndStreamed` | The handler reads the body whole in one input and as it arrives in another. |
| `StreamedTwice` | The handler reads the body as it arrives in more than one input. |

```avin
import dev.avinlang.json.JsonDecoder
import dev.turbineserver.json_body.Json

data Note(text: string) derives JsonDecoder

val both = router
  post("/a", (n: Json[Note], s: BodyStream) -> "a")
  post("/b", (s: BodyStream, t: BodyStream) -> "b")
```

```text
the route POST `/a` does not fit its handler: its handler reads the body both whole and as it arrives
the route POST `/b` does not fit its handler: its handler reads the body as it arrives in 2 inputs
```
