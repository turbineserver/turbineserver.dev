---
title: Routers
summary: Declaring routes, in the block form and the builder form.
weight: 1
---

A `Router` is an immutable value holding routes, the middleware that covers them, and other routers
mounted under it. It can be written in two forms that make the same value: a **block**, which reads
like a table of routes, and a **builder**, a chain of method calls.

## The block form

`router` followed by an indented block declares a router, one declaration on each line:

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{delete, get, post, route, router}

listBooks(r: ServerRequest) -> Response = Response.text(200, "every book")

showBook(r: ServerRequest) -> Response = Response.text(200, s"book ${r.param("id")}")

addBook(r: ServerRequest) -> Response = Response.text(201, "added")

removeBook(r: ServerRequest) -> Response = Response.text(200, "removed")

val books = router
  get("/books", listBooks)
  get("/books/:id", showBook)
  post("/books", addBook)
  delete("/books/:id", removeBook)
  route("PURGE", "/books/:id", removeBook)
```

The declarations are:

| Declaration | Declares |
|---|---|
| `get`, `post`, `put`, `patch`, `delete`, `head`, `options` | A route of that method: a pattern and a handler. |
| `route(method, pattern, handler)` | A route of any method that is an HTTP token. |
| `use(middleware, …)` | [Middleware](/guide/middleware/) covering the router's whole subtree. |
| `mount(prefix, router)` | Another router, reached under `prefix`. See [mounting](/guide/mounting/). |
| `scope(prefix)` and a block | A router declared in place and mounted at `prefix`. |

The handlers here are **raw**: each is a `Handler`, a function from the engine's `ServerRequest` to
its `Response`, reading what it needs from the request, as `r.param("id")` reads the parameter the
pattern bound. Each verb also takes a **typed** handler, whose parameter types say what it reads;
those have [a page of their own](/guide/typed-handlers/).

The verbs exist only inside a block, so a `get` written anywhere else does not compile. A block of
no declarations is `router(())`.

### A block is ordinary code

A block runs once, when `router` is called, and answers the router it declared. Since it is
ordinary code, routes may come from a loop or a condition, and `return` leaves the block keeping
what it declared so far:

```avin
import dev.turbineserver.turbine.Router

statusRoutes(versions: Vector[string], debug: bool) -> Router
  router
    for v in versions
      get(s"/$v/status", () -> s"$v ok")
    if debug
      get("/debug", () -> "debugging")
```

`statusRoutes(["v1", "v2"], false)` declares `/v1/status` and `/v2/status`, and no `/debug`.

## The builder form

`router()` makes an empty router, and each of the same declarations, as a method, answers a new
router with it added:

```avin
val builtBooks = router()
  .get("/books", listBooks)
  .get("/books/:id", showBook)
  .post("/books", addBook)
  .delete("/books/:id", removeBook)
  .route("PURGE", "/books/:id", removeBook)
```

`builtBooks` holds exactly the routes `books` does. A router is never changed: each method leaves
the router it was called on as it was, so a router can be the common start of several others.

```avin
val base = router().get("/ping", () -> "pong")

val extended = base.get("/version", () -> "1.0")
```

`base` still has its one route; `extended` has two.

## Mixing the forms

Both forms make the same `Router`, so they mix freely: a router declared by a block can be mounted
in a builder chain, a built one mounted in a block, and the builder's methods derive new routers
from a block's.

```avin
import dev.turbineserver.turbine.mount

val library = router
  mount("/shelf", builtBooks)
  get("/hours", () -> "9 to 5")

val site = router().mount("/library", library)
```

`/library/shelf/books/3` answers `book 3`, and `/library/hours` answers `9 to 5`.

Which form to write is a matter of taste. The block reads as a table and nests with indentation,
which suits a whole application; the builder suits a router made in an expression, or one derived
from another.
