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
  openapi { git = "github.com/turbineserver/openapi", version = "0.0.2" }
  json-body { git = "github.com/turbineserver/json-body", version = "0.0.8" }
  json { git = "github.com/avin-lang/json", version = "0.0.10" }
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
| parameters | `path` parameters, always required, then `query` parameters, required where the type has no default and is no `Option`, each with its description |
| body | the `requestBody`, required, with a media type for each `Content` it reads, or `*/*` where it says none, such as a streamed body |
| answers | the `responses`, by status |

A parameter read as an `int` or a `long` is an `integer` of the format `int32` or `int64`, a `real` a
`number` (`double`), a `bool` a `boolean` and a `Uuid` a `string` (`uuid`). Any other type, and a
parameter nothing says the type of, as a raw handler's, is a `string`. A `*name` parameter's value may
hold `/`, which an OpenAPI path parameter does not; the document says what turbine knows, and a reader
takes `{name}` as the rest of the path.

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

## Schemas

A `Content` carrying the json package's `JsonSchema`, as json-body's do, is its media type's schema.
Each definition of a schema becomes a component of `components/schemas`, and every `$ref` to it refers
to the component:

- A definition is a component under its name, `app.User`, with every character a component's name
  may not hold, such as the brackets of `app.Box[int]`, as `_`: `app.Box_int_`.
- One type in several schemas is one component.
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

The parameters are those turbine describes, read from the path and the query: a header or a cookie a
handler reads is not in the document. The errors a route may answer without saying so, such as the
`400` of a path parameter that does not read or json-body's `415`, are not described, nor is the
`Location` a `Created` carries.
