---
title: Patterns and specificity
summary: What a pattern matches, and which route answers when several match.
weight: 2
---

## Patterns

A pattern is a path of segments after `/`, each one of three kinds:

| Segment | Matches | Binds |
|---|---|---|
| `users` | A segment of exactly that text. | Nothing. |
| `:name` | Any one segment that is not empty. | That segment, as `name`. |
| `*name`, last only | The rest of the path: none of it, one segment or several. | The segments, joined by `/`, as `name`. |

A request's segments are compared with their escapes decoded, so `/caf%C3%A9` reaches the pattern
`/café`, and `/a%2Fb` is the one segment `a/b`. A trailing `/` is a segment of its own, the empty
one: `/users/` is not `/users`, and `:name` never matches it.

## Specificity, not declaration order

A request is answered by the route of its method whose pattern matches its path **most
specifically**, wherever in the tree each route was declared and in whatever order. Reading two
patterns from the left, the first position where their segments differ in kind decides:

- a literal beats a `:name`,
- a `:name` beats a `*name`,
- and a pattern that has ended beats a `*name` that would match nothing.

```avin
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.turbine.{get, router}

anyFile(r: ServerRequest) -> Response = Response.text(200, s"file ${r.param("path")}")

val files = router
  get("/files/*path", anyFile)
  get("/files/:name/raw", r -> Response.text(200, s"raw ${r.param("name")}"))
  get("/files/readme", _ -> Response.text(200, "the readme"))
  get("/files/:name", r -> Response.text(200, s"name ${r.param("name")}"))
```

| Request | Answer | Why |
|---|---|---|
| `/files/readme` | `the readme` | A literal beats `:name` and `*path`. |
| `/files/notes` | `name notes` | `:name` beats `*path`. |
| `/files/notes/raw` | `raw notes` | At the third segment, the literal `raw` beats `*path`. |
| `/files/notes/raw/1` | `file notes/raw/1` | Only `*path` matches four segments. |
| `/files` | `file ` | `*path` matches nothing. |

The routes were declared wildcard first; they would answer the same in any order. Because the
order of declaration never matters, routers declared in different places can be mounted together
without either one shadowing the other.

### Conflicts are compile errors

Two routes of one method that are alike in kind at every position would match exactly the same
paths, and no rule could choose between them. `compile` refuses them:

```avin
val clashing = router
  get("/users/:id", r -> Response.text(200, "by id"))
  get("/users/:name", r -> Response.text(200, "by name"))
```

```text
the routes GET `/users/:id` and GET `/users/:name` match the same paths
```

So among the routes that can compete for a request the order is total, and every request has
exactly one answer, known when the table is compiled. A route declared twice is refused the same
way.

## Methods, `HEAD`, `405` and `404`

A route answers only its own method. Where routes match the path but none of them is for the
request's method, the table answers `405 Method Not Allowed` itself, with an `Allow` header naming
the methods that would have been answered; where no route matches the path at all, `404 Not Found`.
A `HEAD` request with no `HEAD` route is answered by the matching `GET` route.

```avin
import dev.turbineserver.turbine.post

val items = router
  get("/items", _ -> Response.text(200, "the items"))
  post("/items", _ -> Response.text(201, "added"))
```

| Request | Answer |
|---|---|
| `GET /items` | `200 the items` |
| `HEAD /items` | `200`, by the `GET` route |
| `DELETE /items` | `405` with `Allow: GET, HEAD, POST` |
| `GET /item` | `404` |

The `404` and `405` pass through middleware like any answer: which middleware covers them is set out
under [middleware](/guide/middleware/#unmatched-requests). Their bodies come from the table's
error page, which [compiling and serving](/guide/serving/#error-pages) shows how to replace.
