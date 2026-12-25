---
title: openapi
summary: The OpenAPI 3.1 document of a router's routes, made from what they say of themselves, and a route serving it.
weight: 12
---

`document` makes the [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1) document of a router's
routes from what they say of themselves to [`endpoints()`](/guide/describing/), and `served` adds a
route answering it. Nothing is written twice: the paths and parameters come from the routes' patterns
and handlers' types, the texts from each route's `about`, and the schemas of JSON bodies and replies
from [json-body](/addons/json-body/)'s `Json[T]` and its other reply types.

```hocon
dependencies {
  openapi { git = "github.com/turbineserver/openapi", version = "0.0.7" }
  json-body { git = "github.com/turbineserver/json-body", version = "0.0.11" }
  json { git = "github.com/avin-lang/json", version = "0.0.13" }
}
```

The document is a JSON value of the [json](https://github.com/avin-lang/json) package. json-body is
listed for the schemas of the bodies and replies; a router without it has a document all the same,
with no schemas in it.

Source: [github.com/turbineserver/openapi](https://github.com/turbineserver/openapi).

## Using it

```avin
import dev.avinlang.json.{JsonDecoder, JsonEncoder}
import dev.turbineserver.json_body.{Created, Json}
import dev.turbineserver.openapi
import dev.turbineserver.openapi.Info
import dev.turbineserver.turbine.{About, get, post, router}

data NewUser(name: string, email: string) derives JsonDecoder

data User(id: long, name: string) derives JsonEncoder

val api = router
  post("/users", (u: Json[NewUser]) -> Created(User(1, u.value.name)), about = "Sign up")
  get(
    "/users/:id",
    (id: long) -> if id == 1 then Some(Json(User(id, "Ada"))) else None,
    about = About(
      "One user",
      tags = ["users"],
      name = "findUser",
      parameters = {"id": "Their number"},
    ),
  )

val doc = openapi.document(api, Info("Users", "1.0.0"))
```

`document` answers a `Result`: the document, or every [problem](#problems) that keeps the routes from
having one. The document's paths are:

```json
{
  "/users": {
    "post": {
      "summary": "Sign up",
      "requestBody": {
        "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.NewUser"}}},
        "required": true
      },
      "responses": {
        "201": {
          "description": "Created",
          "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.User"}}}
        }
      }
    }
  },
  "/users/{id}": {
    "get": {
      "tags": ["users"],
      "summary": "One user",
      "operationId": "findUser",
      "parameters": [
        {
          "name": "id",
          "in": "path",
          "description": "Their number",
          "required": true,
          "schema": {"type": "integer", "format": "int64"}
        }
      ],
      "responses": {
        "200": {
          "description": "OK",
          "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.User"}}}
        },
        "404": {"description": "Not Found"}
      }
    }
  }
}
```

and `components/schemas` has `app.NewUser` and `app.User`, the JSON Schemas of what the decoder reads
and the encoder writes, for a program whose module is `app`. The document's `openapi` is `3.1.1`.

## Serving it

`served` is the router with a `GET` route answering its document, as compact JSON of the type
`application/json`; the route is not in the document it serves. `at` is `/openapi.json` unless given:

```avin
val app = openapi.served(api, Info("Users", "1.0.0"), at = "/openapi.json")
```

It answers a `Result` as `document` does, the router where there is a document. `handler(doc)` is the
route's handler alone, for a document made once and served where the program chooses:

```avin
import dev.turbineserver.turbine.mount

val docs = router
  get("/api.json", openapi.handler(doc.ok.get))
  mount("/v1", api)
```

The document is rendered once, when the handler is made, and answered with the status `200`.

## Info and servers

`Info(title, version, description)` is the document's `info`, the version being the API's own, not
OpenAPI's. `document` and `served` take `servers`, each a `Server(url, description)`; a document
without them has no `servers`:

```avin
import dev.turbineserver.openapi.Server

val described = openapi.document(
  api,
  Info("Users", "1.0.0", description = "Everyone who signed up"),
  servers = [Server("https://api.example.com", "Production")],
)
```

## What the document says

| A route's | Is |
|---|---|
| pattern | its path, each `:name` and `*name` segment as `{name}`, [mount](/guide/mounting/) prefixes included |
| method | the operation of its path; a method OpenAPI 3.1 has no operation for (any but `GET`, `PUT`, `POST`, `DELETE`, `OPTIONS`, `HEAD`, `PATCH`, `TRACE`) is left out |
| `About` | the operation's `summary`, `description`, `tags` and `operationId` (its `name`), each left out where empty |
| parameters | `path` parameters, always required, then `query` and `header` parameters in the order the handler first reads them, required where the field has no default and is no `Option`, each with its description and [schema](#parameter-schemas) |
| body | the `requestBody`, required, with a media type for each `Content` it reads, or `*/*` where it says none, such as a streamed body |
| answers | the `responses`, by status |

A `*name` parameter's value may hold `/`, which an OpenAPI path parameter does not; the document says
what turbine knows, and a reader takes `{name}` as the rest of the path.

**Responses.** A reply's status is its type's, so the document says it:

| The handler answers | Its response |
|---|---|
| a `string`, a `Json[T]` | `200` |
| a `Created[T]` | `201` |
| an `Accepted[T]` | `202` |
| `unit` | `204` |
| an `Option` of any of these | its `Some`'s, and `404` |
| a `JsonStatus[T]` | `default`, since its value chooses the status |

The numbered responses come in order, then `default`. Each is described by its status's reason
phrase, `default` by "The reply". Answers of one status are one response, and contents of one type in
it one media type, of any of their schemas (`anyOf`) where they carry different ones. A raw `Handler`
says nothing of what it answers, and its operation has no `responses`, which OpenAPI 3.1 allows. A
reply type of a program's own says its status with `answers()`, as json-body's
[`jsonAnswers`](/addons/json-body/#replies) does.

```avin
import dev.turbineserver.json_body.JsonStatus
import dev.turbineserver.turbine.put

val stored = router
  put(
    "/users/:id",
    (id: long, u: Json[NewUser]) -> JsonStatus(
      User(id, u.value.name),
      if id <= 100 then 200 else 201,
    ),
  )
```

The `PUT` of `stored` has one response, `default`, whose content is a `User`.

## Header parameters

A header a handler reads through a type that
[`derives Headers`](/guide/typed-handlers/#headers) is a `header` parameter, named in lower case.
OpenAPI 3.1 ignores a header parameter named `Accept`, `Content-Type` or `Authorization`, in any
case, so the document leaves those three out: the media types of the request body and the responses
say the first two, and the last belongs to a security scheme, which the document does not declare.

```avin
import dev.turbineserver.turbine.{HeaderName, Headers}

data Client(
    @HeaderName("X-Request-ID") requestId: Option[string],
    authorization: string,
) derives Headers

val account = router
  get("/me", (c: Client) -> c.authorization)
```

The handler reads both headers, and the operation's `parameters` are the one:

```json
[{"name": "x-request-id", "in": "header", "required": false, "schema": {"type": "string"}}]
```

## Parameter schemas

A parameter's schema is what the type it is read as says of itself, turbine's
[`ParamSchema`](/guide/describing/#what-a-parameter-may-be), written as a JSON Schema:

| The type's value | The schema |
|---|---|
| `TextValue(pattern, minLength, maxLength)` | `"type": "string"`, with `pattern`, `minLength` and `maxLength` where given |
| `IntegerValue(minimum, maximum)` | `"type": "integer"`, with `minimum` and `maximum` where given |
| `RealValue(minimum, maximum)` | `"type": "number"`, with `minimum` and `maximum` where given; an infinity or a NaN is no bound |
| `BoolValue` | `"type": "boolean"` |
| `ChoiceValue(choices)` | `"type": "string"`, with the choices as its `enum` |

The type's `format` and `description` are the schema's where it gives them; the description an
`About` gives a parameter is the parameter's own. So an `int` is an `integer` of the format `int32`,
a `long` of `int64`, a `real` a `number` (`double`), a `bool` a `boolean`, a `Uuid` a `string`
(`uuid`), and an `Option` has the schema of what it holds. A type of your own says its schema as a
[`ParamType`](/guide/typed-handlers/#parameter-types-of-your-own):

```avin
import avin.net.http.FromParam

import dev.turbineserver.turbine.{
  ChoiceValue, IntegerValue, ParamSchema, ParamType, PathParam, Query, TextValue
}

// A member's number, from 1.
data MemberId(n: long) derives PathParam

impl FromParam for MemberId
  static parse(text: string) -> Option[MemberId] =
    text.toLongOption.filter(n -> n >= 1).map(n -> MemberId(n))
  static kind() -> string = "a member's number"

impl ParamType for MemberId
  static paramSchema() -> ParamSchema =
    ParamSchema(IntegerValue(minimum = Some(1)), "int64", "A member's number")

// The order to list a member's orders in.
data Sort
  Newest
  Oldest

impl FromParam for Sort
  static parse(text: string) -> Option[Sort] = text match
    "newest" -> Some(Newest)
    "oldest" -> Some(Oldest)
    _ -> None
  static kind() -> string = "newest or oldest"

impl ParamType for Sort
  static paramSchema() -> ParamSchema = ParamSchema(ChoiceValue(["newest", "oldest"]))

// A stock-keeping code: three capitals, a hyphen and four digits.
data Sku(code: string)

// Whether `text` is `n` characters, each from `low` to `high`.
spans(text: string, n: int, low: char, high: char) -> bool =
  text.charCount == n and text.forall(c -> low <= c <= high)

// Whether `text` is three capitals, a hyphen and four digits.
isSku(text: string) -> bool = text.split("-") match
  [letters, digits] -> spans(letters, 3, 'A', 'Z') and spans(digits, 4, '0', '9')
  _ -> false

impl FromParam for Sku
  static parse(text: string) -> Option[Sku] = if isSku(text) then Some(Sku(text)) else None
  static kind() -> string = "a stock-keeping code"

impl ParamType for Sku
  static paramSchema() -> ParamSchema =
    ParamSchema(TextValue("^[A-Z]{3}-[0-9]{4}$", minLength = Some(8), maxLength = Some(8)))

// How many to list, from 1 to 100.
data Limit(n: int)

impl FromParam for Limit
  static parse(text: string) -> Option[Limit] =
    text.toIntOption.filter(n -> 1 <= n <= 100).map(n -> Limit(n))
  static kind() -> string = "a number from 1 to 100"

impl ParamType for Limit
  static paramSchema() -> ParamSchema =
    ParamSchema(IntegerValue(minimum = Some(1), maximum = Some(100)), "int32")

data OrderPage(sort: Sort = Newest, sku: Option[Sku], limit: Option[Limit]) derives Query

val orders = router
  get("/members/:id/orders", (id: MemberId, p: OrderPage) -> s"orders of ${id.n}")
```

The operation's `parameters` are:

```json
[
  {
    "name": "id",
    "in": "path",
    "required": true,
    "schema": {"type": "integer", "minimum": 1, "format": "int64", "description": "A member's number"}
  },
  {
    "name": "sort",
    "in": "query",
    "required": false,
    "schema": {"type": "string", "enum": ["newest", "oldest"]}
  },
  {
    "name": "sku",
    "in": "query",
    "required": false,
    "schema": {"type": "string", "pattern": "^[A-Z]{3}-[0-9]{4}$", "minLength": 8, "maxLength": 8}
  },
  {
    "name": "limit",
    "in": "query",
    "required": false,
    "schema": {"type": "integer", "minimum": 1, "maximum": 100, "format": "int32"}
  }
]
```

A parameter nothing says the type of, as a raw handler's, is a `string`, since a parameter is text,
and so is a `ParamType` that gives no `paramSchema`. A parameter read as several types whose schemas
differ is all of them (`allOf`).

## Schemas

A `Content` carrying the json package's `JsonSchema`, as json-body's do, is its media type's schema.
Each definition of a schema becomes a component of `components/schemas`, and every `$ref` to it refers
to the component:

- A definition is a component under its name, `app.User`, with every character a component's name
  may not hold, such as the brackets of `app.Box[int]`, as `_`: `app.Box_int_`.
- One type in several schemas is one component.
- A field's schema is what the json package says of its type: an `int` and a `long` are an `integer`
  with the type's `minimum` and `maximum`, a `BigInt` an `integer` with neither, and a `Date`, an
  `Instant`, a `Uuid` or a `Url` a `string` of the format `date`, `date-time`, `uuid` or `iri`. An
  `Option` is what it holds or `null`, and so is an `Option` of an `Option`, whose field is never
  required. A field of a ranged or predicate type is described as its base type, without its range
  or rule.
- A type a body reads and a reply writes is described twice, since a decoder's objects may hold keys
  no field has and an encoder's may not, so it is two components: `app.Profile-Input` for the one read
  and `app.Profile-Output` for the one written, each referring to its own side's.

```avin
data Profile(name: string, bio: Option[string]) derives JsonDecoder, JsonEncoder

val profiles = router
  put("/profile", (p: Json[Profile]) -> p)
```

The document of `profiles` has the components `app.Profile-Input` and `app.Profile-Output`, its
request body referring to the first and its `200` to the second.

```avin
import avin.time.Date

data Ledger(balance: BigInt, opened: Date, note: Option[Option[string]]) derives JsonDecoder

val ledgers = router
  post("/ledgers", (l: Json[Ledger]) -> l.value.opened.toString)
```

In the component `app.Ledger`, `balance` is `{"type": "integer"}`, `opened` is
`{"type": "string", "format": "date"}`, `note` is a `string` or `null`, and only `balance` and
`opened` are required.

```avin
type Percent = int within 0..100

type Code = string where not self.isEmpty

data Discount(code: Code, percent: Percent) derives JsonDecoder

val discounts = router
  post("/discounts", (d: Json[Discount]) -> s"${d.value.code} takes ${d.value.percent}%")
```

In the component `app.Discount`, `percent` is an `integer` with an `int`'s `minimum` and `maximum`,
not `0` and `100`, and `code` is `{"type": "string"}`. The document says less than the types do, but
the body is still read as they are declared: a `percent` of `101` or an empty `code` is answered
`400` by [json-body](/addons/json-body/#reading-a-body).

The document is the same every time for the same routes: paths in the order of their templates, the
operations of a path in the order OpenAPI lists them, components in the order of their names.

## Hosts

A router with [`host`](/guide/routers/) subtrees answers different routes for different hosts.
`document` describes one site: the routes outside every `host` unless `host` is given, and otherwise
the routes of the host pattern it names, compared as turbine compares a host, without regard to case
or a trailing `.`:

```avin
import dev.turbineserver.turbine.host

val sites = router
  get("/", () -> "home")
  host("api.example.com", api)

val apiDoc = openapi.document(sites, Info("Users", "1.0.0"), host = Some("api.example.com"))
```

`apiDoc`'s paths are `/users` and `/users/{id}`; the document of `sites` without a `host` has only
`/`. `served` serves the document of the routes outside every `host`.

## Problems

A router has no document where:

| Problem | Is |
|---|---|
| `SchemaClash(name)` | two different schemas would be the component `name` |
| `TemplateClash(first, second)` | two paths differ only in their parameters' names, `/users/{id}` and `/users/{name}`, which OpenAPI takes to be one path |
| `DuplicateOperationId(name)` | two routes' `About`s give the same `name`, which OpenAPI requires to be unique |

Each has a `message`. Every problem is given, in that order, so one look at the `Err` shows them all:

```avin
import dev.turbineserver.turbine.delete

val clashing = router
  get("/users/:id", (id: long) -> "one", about = About("One user", name = "user"))
  delete("/users/:name", (name: string) -> (), about = About("Remove a user", name = "user"))

val refused = openapi.document(clashing, Info("Users", "1.0.0"))
```

`refused` is an `Err` of a `TemplateClash("/users/{id}", "/users/{name}")`, whose `message` is
``the paths `/users/{id}` and `/users/{name}` differ only in their parameters' names``, and a
`DuplicateOperationId("user")`. turbine serves both routes, since their methods differ; it is OpenAPI
that cannot tell their paths apart.

## What it leaves out

The parameters are those turbine describes, read from the path, the query and the headers, but for
the three headers [above](#header-parameters); a cookie a handler reads is not in the document, and
no security scheme is declared. The errors a route may answer without saying so, such as the
`400` of a path parameter that does not read or json-body's `415`, are not described, nor is the
`Location` a `Created` carries.
