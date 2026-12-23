---
title: Testing
summary: TestClient asks a compiled table for responses in one call, in-process or over a connection, with cookies kept between calls.
weight: 14
---

`TestClient`, in `dev.turbineserver.turbine.testing`, asks a compiled table for responses in one
call, with no `ServerRequest` built by hand. A server never imports it.

## Two clients

`TestClient(table)` answers in-process, through the table's `handle`. `TestClient.served(table)`
serves the table on an ephemeral port of `127.0.0.1` and sends each request over a connection;
its `close` stops the server.

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{ErrorFormat, errorFormat, get, post, router, StatusError}
import dev.turbineserver.turbine.testing.TestClient

// Errors as one line, `error 404: no note 2`.
val oneLine: ErrorFormat = (e, _) -> Response.text(e.status, s"error ${e.status}: ${e.detail}")

// A handler with a bug.
crash() -> string = fail("the cache is gone")

val notes = router
  errorFormat(oneLine)
  get(
    "/notes/:id",
    (id: long) -> if id == 1 then Ok("milk") else Err[string, StatusError](
      StatusError(404, s"no note $id")
    ),
  )
  post("/notes", (r: ServerRequest) -> Response.json(201, r.text))
  get("/crash", () -> crash())

@test("notes answer, refuse and trap in the format they set")
notesAnswer()
  val client = TestClient(notes.compile().ok.get)
  assertEq(client.get("/notes/1").text, "milk")
  assertEq(client.get("/notes/2").text, "error 404: no note 2")
  assertEq(client.request("POST", "/notes").json("{\"text\":\"eggs\"}").send().status, 201)
  assertEq(
    client.request("GET", "/notes/1").header("Accept", "text/plain").query("v", "2").send().status,
    200,
  )
  val served = TestClient.served(notes.compile().ok.get)
  defer served.close()
  assertEq(served.get("/crash").text, "error 500: ")
```

The in-process client is the one to reach for: it needs no port and is as fast as a call. It
answers a request from `127.0.0.1`, or the address `remote` names, with a `Host` and a
`Content-Length` where the request gives none, as a served one does, and a `HEAD` is answered
without its body.

What only a server can do, the in-process client refuses, trapping with a message naming
`TestClient.served`:

- a route [streaming its request body](/guide/streaming/);
- a streamed response;
- the `500` a trapping handler is answered with. Only a server renders that page, so
  in-process the handler's trap traps the test, and `served` answers it exactly as a
  deployed server does, in the format the router sets.

The served client answers as a deployed server does in everything else too, the answers the server
makes itself (`413` past `maxBodyBytes`, which `served` takes) included. Its requests all come from
`127.0.0.1`.

## Asking

Each verb has its call: `get`, `head`, `delete`, `options`, and `post`, `put` and `patch` with a
body and its type. Every call answers the engine's `Response`.

`request(method, target)` builds any request, and the builder adds:

| Call | Adds |
|---|---|
| `header(name, value)` | A header. |
| `query(name, value)` | A query parameter, encoded. |
| `remote(address)` | The client's address, for a route that reads it, or a [trusted proxy](/guide/proxy/). |
| `body(content, type)` | A text or bytes body, with its type. |
| `json(text)` | A body of the type `application/json`. |
| `form(fields)` | A form body of `(name, value)` pairs, encoded. |

`send()` sends the request.

## Cookies

Neither client follows a redirect or decompresses a body. Both keep the cookies responses set and
send them with the requests after, as a browser would, unless made with `cookies = false`:
`TestClient(table, cookies = false)`.

```avin
import dev.turbineserver.turbine.Router

// Logging in sets a cookie, and `/me` echoes the cookies it was sent.
val sessions: Router = router()
  .post("/login", _ -> Response.text(200, "in").withHeader("Set-Cookie", "sid=abc; Path=/"))
  .get(
    "/me",
    r -> Response.text(
      200,
      r.headers.filter(h -> h.0.equalsIgnoreCase("Cookie")).map(h -> h.1).mkString(" | "),
    ),
  )

@test("a cookie a response sets is sent with the requests after")
sessionCookie()
  val client = TestClient(sessions.compile().ok.get)
  assertEq(client.get("/me").text, "")
  client.request("POST", "/login").send()
  assertEq(client.get("/me").text, "sid=abc")
```

## Typed JSON

Decoding a response into a type is the [json-body](/addons/json-body/#testing) add-on's:
`withJson` sends a value and `jsonOf[T]` reads a response as a `T`.
