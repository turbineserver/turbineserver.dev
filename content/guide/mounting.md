---
title: Mounting and scopes
summary: Composing routers under prefixes, to any depth, and reusing one router in several places.
weight: 3
---

## Mounting

`mount(prefix, router)` reaches every route of `router` under `prefix`. A router knows nothing of
where it is mounted: its patterns are relative, so the same router can be mounted in several places,
and routers nest to any depth.

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{get, mount, router, scope}

comments(r: ServerRequest) -> Response = Response.text(200, s"comments on post ${r.param("post")}")

val posts = router
  get("/", _ -> Response.text(200, "every post"))
  get("/:post/comments", comments)

val blog = router
  mount("/posts", posts)
  mount("/drafts", posts)
  scope("/authors/:author")
    get("/", r -> Response.text(200, s"author ${r.param("author")}"))
    mount("/posts", posts)
```

A route whose pattern is `/` is reached at the prefix itself, so `/posts` answers `every post`. The
compiled table lists every route with its full pattern, in the order the tree declares them, a
router's own routes before those mounted under it:

```text
GET /posts
GET /posts/:post/comments
GET /drafts
GET /drafts/:post/comments
GET /authors/:author
GET /authors/:author/posts
GET /authors/:author/posts/:post/comments
```

A prefix may bind parameters with `:name` segments, and a raw handler under it reads them as it
reads its own: `/authors/ada` answers `author ada`, and `/authors/ada/posts/3/comments` answers
`comments on post 3`, its handler able to read `author` too.

A prefix is `/`, mounting the router at its parent's own root, or begins with `/` and does not end
with one. It holds no `*name` segment, and a name may be bound only once along a route's full
pattern, its prefixes counted:

```avin
val twice = router
  scope("/users/:id")
    get("/friends/:id", r -> Response.text(200, "a friend"))
```

```text
the route GET `/users/:id/friends/:id` is malformed: it binds `id` twice
```

## Scopes

`scope(prefix)` followed by a block declares a router in place and mounts it at `prefix`. It is the
same as declaring the router separately and mounting it, and is the natural way to give part of an
application a [middleware](/guide/middleware/) of its own:

```avin
val shop = router
  get("/", _ -> Response.text(200, "the shop"))
  scope("/cart")
    get("/", _ -> Response.text(200, "your cart"))
    get("/items", _ -> Response.text(200, "the items in your cart"))
```

`/cart` answers `your cart` and `/cart/items` `the items in your cart`. A scope can hold scopes of
its own, to any depth.

## What a mount does not change

- **Specificity** is decided over the full patterns, so a route mounted deep in the tree competes
  with every other route on equal terms, whichever router declared it.
- **Typed handlers** count path positions only in the pattern their own router declared, so a
  router means the same wherever it is mounted. A parameter bound by a prefix is read by name; see
  [route data](/guide/route-data/#mount-prefixes).
- **Middleware** added to a router covers that router's subtree, wherever it is mounted, and
  nothing outside it.
