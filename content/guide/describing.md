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

Each parameter can be described as well, in one of two ways. A field of a `Query` or `RouteData` type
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
those the handler reads from the query.

| Member | Meaning |
|---|---|
| `name` | The parameter's name, in the pattern or the query. |
| `place` | `InPath`, `InRest` for a `*name` parameter, or `InQuery`. |
| `types` | The types it is read as: one as a rule, several where a handler reads it as different types, none where nothing reads it. |
| `required` | Whether a request must give it. Only a query parameter with a default or of an `Option` type need not be given. |
| `description` | The text that describes it, empty where nothing does. |

An endpoint's `signature` says what a typed handler reads and answers besides. Its `body` is the body
the handler reads, if it reads one, with whether it is `streamed`. Its `answers` are those the
result's type tells of: the `200` of a `string`, the `204` of a `unit`, the `404` of an `Option`. A raw
`Handler` has no types to ask, and its `signature` is `None`.

The errors turbine answers itself, such as the `400` for a parameter that does not read as its type,
are not among the answers.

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

An input read from the path says the type its text is read as with `valueType`, and one that reads
parameters by name lists them with `parameters`. All of these members have defaults: a type that gives
none is served all the same and says nothing of itself. They are asked only when a description is
read, never while a request is served.
