---
title: Typed handlers
summary: Handlers whose parameter types say what they read, checked against their routes.
weight: 5
---

Beside a raw `Handler`, every verb takes a function of up to three parameters whose **types say
what each is read from**. turbine reads each one before the handler runs, answers a value that does
not read for you, and checks when the router is compiled that the handler fits its pattern.

## Path parameters, by position

A parameter of type `long`, `int`, `string`, `bool`, `real` or `Uuid`, or of a type of your own that
[`derives PathParam`](#parameter-types-of-your-own), reads the next parameter of the route's pattern,
**by position**. The handler's result is answered as its type's
[`Reply`](/guide/replies/) says; a `string` is a `200` with it as plain text.

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{get, post, router}

val notes = router
  get("/health", () -> "ok")
  get("/users/:id", (id: long) -> s"user $id")
  get("/users/:id/posts/:post", (id: long, post: int) -> s"post $post of user $id")
  post("/raw", r -> Response.text(201, r.text))
```

`/users/7/posts/2` answers `post 2 of user 7`. A value that does not read as its type is answered
`400` naming it, and the handler is not called:

```text
the route parameter `id` is `abc`, which is not a long
```

The parameter types are always written. A lambda whose types are written chooses the typed form; a
lambda without them, like the `/raw` route's, or a `Handler` value, chooses the raw one. So both
sit side by side on one router, and the builder form takes the same handlers:
`router().get("/users/:id", (id: long) -> s"user $id")`.

Positions are counted in the full pattern a route is reached through, its mount prefixes included.
A handler taking no more path inputs than its own pattern binds reads its own parameters, wherever
its router is mounted; one taking more reads the rest from its prefixes. See
[route data](/guide/route-data/#mount-prefixes).

## Inputs that take no position

Only path parameters count positions. The other inputs may stand anywhere among a handler's
parameters:

| Type | Reads |
|---|---|
| `ServerRequest` | The whole request, as a raw handler has it. |
| `PathRest` | The route's last `*name` parameter: the rest of the path. |
| A type that `derives Query` | Its fields from the query string, by name. |
| A type that `derives Headers` | Its fields from the request's headers, by name. |
| A type that `derives RouteData` | Route parameters by name, and any other input. See [route data](/guide/route-data/). |
| A body input | The request's body, decoded by the type's own `Input`. |

### The request

A typed handler can take the request beside what it reads, for anything it needs that has no type
of its own:

```avin
import avin.net.http.ServerRequest

greeting(name: string, r: ServerRequest) -> string
  s"hello, $name, from ${r.header("User-Agent").getOrElse("someone")}"

val greetings = router
  get("/greet/:name", (name: string, r: ServerRequest) -> greeting(name, r))
```

A lambda taking the request alone answers a `Response` as a raw handler, or any other reply through
the typed form, once its parameter is typed:

```avin
val raw = router
  get("/raw", r -> Response.text(200, "hi"))
  get("/typed", (r: ServerRequest) -> "hi")
```

### The rest of the path

`PathRest` reads a last `*name` parameter: its `text` is the segments joined by `/`, and its
`segments` the segments themselves, none where it matched nothing.

```avin
import dev.turbineserver.turbine.PathRest

val downloads = router
  get("/files/*rest", (p: PathRest) -> s"${p.segments.length} segments: ${p.text}")
```

`/files/docs/guide.pdf` answers `2 segments: docs/guide.pdf`.

### The query

A data type that `derives Query` reads each field from the query parameter of its name, as its type
reads. A field the query does not give takes its default. Without one, an `Option` field is `None`, and
any other is a `400`.

```avin
import dev.turbineserver.turbine.Query

data Page(page: int = 1, size: int = 20) derives Query

data Search(term: string, limit: int = 10, author: Option[string]) derives Query

val catalogue = router
  get("/books", (p: Page) -> s"page ${p.page}, ${p.size} a page")
  get("/search", (q: Search) -> s"${q.term} by ${q.author.getOrElse("anyone")}, at most ${q.limit}")
```

`/books?page=3` answers `page 3, 20 a page` and `/books` `page 1, 20 a page`; `/search?term=dune`
answers `dune by anyone, at most 10`, while `/search` alone is a `400`, since `term` has no default,
and so is `/books?page=three`.

Each field's type is a `ParamType`: a type `FromParam` reads that also says what its text may be.
Every type `FromParam` reads in Avin's standard library is one, and so is an `Option` of one; a type
of your own implements both, as [below](#parameter-types-of-your-own).

### Headers

A data type that `derives Headers` reads one request header per field, each read as its type reads
a query parameter. A field reads the header its name spells with a hyphen before each word,
`apiKey` reading `API-Key`, or the one its `@HeaderName` names where its name cannot spell it:

```avin
import dev.turbineserver.turbine.{HeaderName, Headers}

data Caller(
    apiKey: string,
    @HeaderName("X-B3-TraceId") trace: Option[string],
    maxForwards: int = 10,
) derives Headers

val callers = router
  get("/me", (c: Caller) -> s"${c.apiKey} ${c.trace.getOrElse("-")} ${c.maxForwards}")
```

A request with `API-Key: k1` and `x-b3-traceid: t9` answers `k1 t9 10`. Names are compared without
regard to case, as RFC 9110 has them, and are said in lower case. A request without `API-Key`, and
one with `Max-Forwards: many`, are each a `400` naming the header:

```text
the header `api-key` is missing
the header `max-forwards` is `many`, which is not an int
```

A header given more than once is read as its values joined by `, `, in the order they came, as RFC
9110 combines them, so `Max-Forwards` given twice does not read as an int. A `Headers` type nests in
[route data](/guide/route-data/) as a `Query` type does.

The headers that frame the message or manage the connection, `Content-Length`,
`Transfer-Encoding`, `Trailer`, `Connection`, `Keep-Alive`, `Proxy-Connection`, `TE` and `Upgrade`,
are the server's: a field reading one is refused by `compile`. Every other header may be read,
`Host`, `Content-Type`, `Accept` and `Authorization` among them.

### The body

Core has no body codec of its own, so as to depend on nothing beyond Avin's standard library. A body
input is a type that implements `Input` with the source `FromBody`: its `read` decodes the body, or
answers the `StatusError` the client gets where it cannot, rendered by the router's [error format](/guide/errors/).

```avin
import dev.turbineserver.turbine.{FromBody, Input, Source, StatusError}

data Plain(text: string)

isPlain(r: ServerRequest) -> bool
  r.header("Content-Type").exists(t -> t.startsWith("text/plain"))

impl Input for Plain
  static source() -> Source = FromBody
  static read(r: ServerRequest, param: string) -> Result[Plain, StatusError] =
    if isPlain(r) then Ok(Plain(r.text))
    else Err(StatusError(415, "expected text/plain"))

val memos = router
  post("/memos/:id", (id: long, memo: Plain) -> s"memo $id: ${memo.text}")
```

A `POST /memos/4` of `text/plain` answers `memo 4: …`; any other content type is a `415`, and the
handler is not called. The [json-body](/addons/json-body/) add-on supplies JSON bodies this way.

## Parameter types of your own

A type of your own that a query parameter or a header is read as implements `FromParam`, which
reads it, and `ParamType`, which says what it reads. One read from a `:name` parameter of the path
also `derives PathParam`, and is then a path input as a `long` is: its `parse` reads the text, and a
text it does not read is answered `400` naming the parameter and the type's `kind`.

```avin
import avin.net.http.FromParam

import dev.turbineserver.turbine.{
  ChoiceValue, IntegerValue, ParamSchema, ParamType, PathParam
}

// A member's number, from 1.
data MemberId(n: long) derives PathParam

impl FromParam for MemberId
  static parse(text: string) -> Option[MemberId] =
    text.toLongOption().filter(n -> n >= 1).map(n -> MemberId(n))
  static kind() -> string = "a member's number"

impl ParamType for MemberId
  static paramSchema() -> ParamSchema =
    ParamSchema(IntegerValue(minimum = Some(1)), "int64", "A member's number")

// The order to list members in.
data MemberOrder
  Newest
  Oldest

impl FromParam for MemberOrder
  static parse(text: string) -> Option[MemberOrder] = text match
    "newest" -> Some(Newest)
    "oldest" -> Some(Oldest)
    _ -> None
  static kind() -> string = "newest or oldest"

impl ParamType for MemberOrder
  static paramSchema() -> ParamSchema = ParamSchema(ChoiceValue(["newest", "oldest"]))

data MemberPage(order: MemberOrder = Newest, after: Option[MemberId], limit: int = 20) derives Query

data Acting(onBehalfOf: Option[MemberId]) derives Headers

val members = router
  get("/members", (p: MemberPage, a: Acting) -> s"members by ${p.order}")
  get("/members/:id", (id: MemberId) -> s"member ${id.n}")
```

`/members/7` answers `member 7` and `/members?order=oldest` `members by Oldest`, while
`/members?order=random` and a request with `On-Behalf-Of: 0` are each a `400`, as is `/members/0`:

```text
the route parameter `id` is `0`, which is not a member's number
```

`paramSchema` says which texts the type reads, for a program that
[describes the routes](/guide/describing/#what-a-parameter-may-be). A `ParamType` with nothing to
say is the line `impl ParamType for Note` alone, which says it reads any text. Turbine never checks a
schema against what `parse` reads; the two are the type's to keep in step.

## Checked before serving

A typed handler that does not fit its pattern is a `RouteError` from `compile`, before the router
serves: more path inputs than the full pattern binds, a parameter no input reads, a single-segment
type at a `*name` parameter or `PathRest` at a `:name` one, a header field reading a header of the
server's or a name that is no header's. [Replies and errors](/guide/replies/#handlers-that-do-not-fit)
lists them with their messages.
