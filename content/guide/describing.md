---
title: Describing routes
summary: The text an author attaches to a route, the parameters, body and answers its handler's types tell of, and body types that describe themselves.
weight: 15
---

A router can say what its routes are, for a program that writes their documentation, makes a client
of them or lists them. Some of that the author writes; the rest comes from the types the handlers are
declared with.

## A text for a route

Every verb takes a text for its route as `about`: a summary alone, or an `About` with a longer
`description`, `tags` and a `name` as well.

```avin
import dev.turbineserver.turbine.{About, Describe, get, Query, router}

data Paging(@Describe("The page to show") page: int = 1, size: int = 20, sort: string) derives Query

val people = router
  get("/people", (p: Paging) -> s"page ${p.page}", about = "Everyone, a page at a time")
  get(
    "/people/:id",
    (id: long) -> s"person $id",
    about = About(
      "One person",
      tags = ["people"],
      name = "findPerson",
      parameters = {"id": "Their number"},
    ),
  )
```

As a builder, a route is given its text the same way: `router().get("/health", check, about = "Is it up?")`.
Turbine gives the text back as written and checks none of it, so two routes may have one `name`.

## A text for a parameter

Each parameter can be described as well, in one of two ways. A field of a `Query`, `Headers` or `RouteData` type
says what its parameter is with `@Describe`, for every route that reads the type. A route's `About`
describes any of its parameters by name in `parameters`, which is the way for a handler that reads plain
values such as `id: long`.

A parameter described more than once takes one text. The route's `About.parameters` text of its name
wins where there is one, since it is written for that route alone. Otherwise it is the first
`@Describe` text among the fields that read the parameter, in the order the handler reads them.

A name in `parameters` that is no parameter of the route is an error that `compile` reports,
`UnknownDescribedParameter`, before the server listens:

```text
the route GET `/users/:id` describes the parameter `ident`, which it does not have
```

## Reading the descriptions

`endpoints()` on a router, or `endpoints` on its compiled table, lists every route. Each `Endpoint`
has its `method`, its full `pattern`, its `about` and its `parameters`:

```avin
import dev.turbineserver.turbine.{Endpoint, Parameter}

described(p: Parameter) -> string
  val optional = if p.required then "" else ", optional"
  val text = if p.description.isEmpty then "" else " - " + p.description
  s"${p.name}: ${p.types.map(t -> t.text()).mkString(" & ")}$optional$text"

line(e: Endpoint) -> string
  val summary = e.about.map(a -> a.summary).getOrElse("")
  s"${e.method} ${e.pattern} (${e.parameters.map(described).mkString("; ")}) $summary"

val listing = people.endpoints().map(line).mkString("\n")
```

```text
GET /people (page: int, optional - The page to show; size: int, optional; sort: string) Everyone, a page at a time
GET /people/:id (id: long - Their number) One person
```

`parameters` lists each parameter once: those the full pattern binds, mount prefixes included, then
those the handler reads from the query and the headers, in the order it first reads them.

| Member | Meaning |
|---|---|
| `name` | The parameter's name, in the pattern, the query or the headers. |
| `place` | `InPath`, `InRest` for a `*name` parameter, `InQuery` or `InHeader`. |
| `types` | The types it is read as: one as a rule, several where a handler reads it as different types, none where nothing reads it. |
| `required` | Whether a request must give it. Only a query parameter or a header with a default or of an `Option` type need not be given. |
| `description` | The text that describes it, empty where nothing does. |
| `schemas` | What its text may be: the [`ParamSchema`](#what-a-parameter-may-be) of each type it is read as that gives one, each once. |

A header's `name` is in lower case, the form HTTP/2 and HTTP/3 send, whatever case a `@HeaderName`
wrote it in, so one header read by two types is one parameter; `About.parameters` names a header in
any case. Every header a handler reads is listed, `Accept`, `Content-Type` and `Authorization`
too; a writer of OpenAPI leaves those three out of its parameters, since its request body,
responses and security schemes say them.

An endpoint's `signature` says what a typed handler reads and answers besides. Its `body` is the body
the handler reads, if it reads one, with whether it is `streamed`. Its `answers` are those the
result's type tells of: the `200` of a `string`, the `204` of a `unit`, the `404` of an `Option`. A raw
`Handler` has no types to ask, and its `signature` is `None`.

The errors turbine answers itself, such as the `400` for a parameter that does not read as its type,
are not among the answers.

## What a parameter may be

A parameter is text, and each of its `schemas` is a `ParamSchema` saying which texts its type reads:
a `value`, a `format` naming a well-known form of it, and a `description` of what any value of the
type is. The value is one of five kinds:

| Value | Texts it reads |
|---|---|
| `IntegerValue(minimum, maximum)` | A whole number, within the bounds that are given. `int` is `ParamSchema(IntegerValue(), "int32")`, and `long` the same with `"int64"`. |
| `RealValue(minimum, maximum)` | A number, as `real` reads it, with the format `double`. |
| `BoolValue` | `true` or `false`. |
| `ChoiceValue(choices)` | Exactly one of a closed set of texts. |
| `TextValue(pattern, minLength, maxLength)` | Text matching a regular expression, of a length within the bounds that are given. `string` is `ParamSchema(TextValue())`, any text, and `Uuid` the same with the format `uuid`. |

```avin
import dev.turbineserver.turbine.{
  HeaderName, Headers, InHeader, InPath, InQuery, InRest, Place
}

data Listing(limit: int = 20, tag: Option[string]) derives Query

data Tracing(@HeaderName("X-Request-Id") requestId: Option[string]) derives Headers

val shelves = router
  get("/shelves/:id/books", (id: long, l: Listing, t: Tracing) -> s"shelf $id")

where(place: Place) -> string = place match
  InPath -> "path"
  InRest -> "rest of the path"
  InQuery -> "query"
  InHeader -> "header"

val params = shelves.endpoints()(0).parameters
val places = params.map(p -> s"${p.name} in the ${where(p.place)}")
```

`places` is `id in the path`, `limit in the query`, `tag in the query` and `x-request-id in the
header`. The schemas of `id` are `[ParamSchema(IntegerValue(), "int64")]`, those of `limit`
`[ParamSchema(IntegerValue(), "int32")]`, and those of `tag` and `x-request-id`
`[ParamSchema(TextValue())]`: an `Option` reads what the type it holds reads, and that it may be
left out is its `required`. A match on `Place` names all four places, the header's among them.

A type of your own says what it reads by implementing `ParamType`, as
[typed handlers](/guide/typed-handlers/#parameter-types-of-your-own) shows. A schema can start from
another: `long.paramSchema() with {value = IntegerValue(minimum = Some(1))}` is a positive `int64`.
The [openapi](/addons/openapi/#parameter-schemas) add-on renders each schema as a JSON Schema.

## Body types that describe themselves

A type of your own that implements `Input` or `Reply` describes its body by answering a `Content`: the
content type, and any values it has to say of itself. Turbine carries those values without knowing
them, so the body type and the program reading the endpoints need only agree on a type. Here that
type is `Columns`:

```avin
import avin.net.http.{Response, ServerRequest}

import dev.turbineserver.turbine.{
  Answer, Content, FromBody, Input, post, Reply, Source, StatusError
}

data Columns(names: Vector[string])

data Score(player: string, points: int)

val scoreContent = Content("text/csv").withValue(Columns(["player", "points"]))

impl Input for Score
  static source() -> Source = FromBody
  static read(
      r: ServerRequest,
      param: string,
  ) -> Result[Score, StatusError] = r.text.split(",") match
    [player, points] if points.toIntOption().isDefined -> Ok(
      Score(player, points.toIntOption().get)
    )
    _ -> Err(StatusError(400, "expected a player and a whole number of points"))
  static contents() -> Vector[Content] = [scoreContent]

impl Reply for Score
  toReply() -> Result[Response, StatusError] = Ok(
    Response.bytes(200, s"$player,$points".utf8, "text/csv")
  )
  static answers() -> Vector[Answer] = [Answer(Some(200), Some(scoreContent))]

val scores = router
  post("/scores", (s: Score) -> Score(s.player, s.points + 1))

val signature = scores.endpoints()(0).signature.get
val bodyColumns = signature.body.get.contents(0).value[Columns]()
val answerColumns = signature.answers(0).content.get.value[Columns]()
```

Both are `Some(Columns(["player", "points"]))`. `value` finds a value by the exact type it was given
as, and is `None` where the content carries none of that type.

The [json-body](/addons/json-body/#describing-routes) add-on's `Json[T]` is such a type: its bodies and
replies each carry a JSON Schema of `T`. The [openapi](/addons/openapi/) add-on makes an OpenAPI
document of a router from these descriptions.

An input written by hand says the type a path parameter's text is read as with `valueType` and what
that text may be with `valueSchema`, and one that reads parameters by name lists them with
`parameters`; a path input that derives `PathParam` gets the first two from its type. All of these
members have defaults: a type that gives
none is served all the same and says nothing of itself. They are asked only when a description is
read, never while a request is served.
