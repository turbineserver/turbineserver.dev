---
title: Replies and errors
summary: What a typed handler may answer, errors that carry their own status, and the problems compile reports.
weight: 7
---

## Replies

A typed handler answers any type that implements `Reply`, and the response is what its `toReply`
makes. turbine gives these:

| Answer | Response |
|---|---|
| `Response` | Itself. |
| `string` | `200`, with the text as a plain-text body. |
| `unit` | `204`, with no body. |
| `StatusError` | That error, rendered by the router's error format; see [errors](/guide/errors/). |
| `Option[T]` | `T`'s reply, or `404` where it is `None`. |
| `Result[T, E]`, both replies | Whichever side it holds, answered as that side's reply. |

So an error type with its own `Reply` carries its own status, and a handler answers its failures as
values, never by trapping:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{delete, get, Reply, router, StatusError}

data BookError
  NoSuchBook(id: long)
  Withdrawn(title: string)

impl Reply for BookError
  toReply() -> Result[Response, StatusError] = self match
    NoSuchBook(id) -> Ok(Response.text(404, s"no book $id\n"))
    Withdrawn(title) -> Ok(Response.text(410, s"$title was withdrawn\n"))

findBook(id: long) -> Result[string, BookError] =
  if id == 1 then Ok("Dune")
  else if id == 2 then Err(Withdrawn("Ubik"))
  else Err(NoSuchBook(id))

findTitle(id: long) -> Option[string] = if id == 1 then Some("Dune") else None

val shelf = router
  get("/books/:id", (id: long) -> findBook(id))
  get("/titles/:id", (id: long) -> findTitle(id))
  delete("/books/:id", (id: long) -> ())
```

| Request | Answer |
|---|---|
| `GET /books/1` | `200 Dune` |
| `GET /books/2` | `410 Ubik was withdrawn` |
| `GET /books/9` | `404 no book 9` |
| `GET /titles/9` | `404` |
| `DELETE /books/1` | `204` |

## Values that do not read

A value that does not read as its input's type is answered `400` at request time, naming it, and
the handler is not called; it is never a trap. A route parameter that is not a `long`:

```text
the route parameter `id` is `abc`, which is not a long
```

These `400`s are `StatusError`s, rendered by the router's [error format](/guide/errors/). Query fields are answered the same way, naming the query parameter, and a body input answers what
its own `read` decides, such as a `415` for a content type it does not take.

## Handlers that do not fit

A typed handler that cannot fit its route is found by `compile`, before the router serves, as a
`HandlerMismatch` naming the route's full pattern. `compile` reports every problem in the tree,
not only the first:

```avin
val misfits = router
  get("/users/:id/posts/:post", (id: long, post: int, page: int) -> s"$id $post $page")
  get("/users/:id", () -> "who?")
```

```text
the route GET `/users/:id/posts/:post` does not fit its handler: its full pattern binds 2 parameters and its handler takes 3 from the path
the route GET `/users/:id` does not fit its handler: its handler does not read the parameter `id`
```

The problems a handler can have:

| Problem | Meaning |
|---|---|
| `TooManyPathInputs` | The handler takes more inputs from the path than the route's full pattern binds, its mount prefixes included. |
| `UnreadParameter` | No input reads one of the parameters of the route's own pattern. |
| `SegmentForRest` | A single-segment input stands at a `*name` parameter, which only `PathRest` reads. |
| `RestForSegment` | A `PathRest` input stands at a `:name` parameter. |
| `UnknownParameter` | A route data field names a parameter the route's full pattern does not bind. |
| `UnmarkedPathField` | A route data field is read from the path without `@Bound`. |
| `BoundNotFromPath` | A route data field is marked `@Bound` but is not read from the path. |
| `NotAHeaderName` | A [headers](/guide/typed-handlers/#headers) field reads a name that is not a header name. |
| `HeaderOfTheServer` | A headers field reads a header that frames the message or manages the connection, which is the server's. |

[Compiling and serving](/guide/serving/) lists the problems of the tree itself, such as conflicts
and malformed patterns.
