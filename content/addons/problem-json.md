---
title: problem-json
summary: Errors as RFC 9457 application/problem+json, with problem types, extension members and lists of invalid fields.
weight: 10
---

`problemErrors` is an [error format](/guide/errors/#the-error-format). A router given it renders every
error of its subtree as a problem details object, the standard JSON shape for an API's errors
([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)). A handler with more to say than a status and a
detail attaches a `Problem` to its error.

```hocon
dependencies {
  problem-json { git = "github.com/turbineserver/problem-json", version = "0.0.3" }
}
```

It needs turbine 0.0.24 or later.

Source: [github.com/turbineserver/problem-json](https://github.com/turbineserver/problem-json).

## Using it

```avin
import dev.turbineserver.problem_json.problemErrors
import dev.turbineserver.turbine.{errorFormat, get, router, StatusError}

// The name of user `id`, or a `404` saying which user there is none of.
userName(id: long) -> Result[string, StatusError] =
  if id == 1 then Ok("ada") else Err(StatusError(404, s"there is no user $id"))

val api = router
  errorFormat(problemErrors)
  get("/users/:id", (id: long) -> userName(id))
```

`GET /users/7` is answered `404`, of the type `application/problem+json`, with

```json
{"title":"Not Found","status":404,"detail":"there is no user 7"}
```

The errors turbine makes itself come out the same way: a `404` or `405` of the table, a parameter that
does not read as its type, a body over the server's limit, and the `500` of a handler that traps, which
never shows the trap's message. So do the bodies [json-body](/addons/json-body/) refuses.

The server's own answers, made before a route has the request, are problems too, and the server's
reason is their `detail`. A body over a limit of 4 bytes is answered `413` with

```json
{"title":"Content Too Large","status":413,"detail":"the body is over the limit of 4 bytes"}
```

The reason may hold text the client sent. Like every string in the document, it is escaped as JSON, so
quotes, backslashes and control characters can never end the string or break the document. The `500`
of a trap has no detail.

## Problems with a type

A `Problem` is a type URI, which tells a client what kind of problem it is, and a title summarizing that
kind. `error(status, detail)` makes the `StatusError` carrying it:

```avin
import dev.turbineserver.problem_json.Problem
import dev.turbineserver.turbine.post

val outOfCredit = Problem(
  "https://example.com/probs/out-of-credit",
  "You do not have enough credit.",
)

val shop = router
  errorFormat(problemErrors)
  post(
    "/purchases",
    () -> outOfCredit.with("balance", 30).error(403, "Your balance is 30, but that costs 50."),
  )
```

`POST /purchases` is answered `403` with

```json
{"type":"https://example.com/probs/out-of-credit","title":"You do not have enough credit.","status":403,"detail":"Your balance is 30, but that costs 50.","balance":30}
```

A `Problem` is immutable, so each kind is a constant that an occurrence adds to:

- **`with(name, value)`** adds an extension member, any value with a `JsonEncoder`. A name the RFC
  defines (`type`, `title`, `status`, `detail`, `instance`), or one the problem already has, traps. Names
  are the program's to choose, never a client's input.
- **`withInstance(uri)`** sets `instance`, the URI of this occurrence. It is never filled in from the
  request.

## Fields that are not valid

`invalidFields` is the `422` of a request whose fields do not validate. Each `InvalidField` is a JSON
Pointer to the field, written as a URI fragment, and what is wrong with it:

```avin
import dev.turbineserver.problem_json.{InvalidField, invalidFields}

val profiles = router
  errorFormat(problemErrors)
  post("/profiles", () -> invalidFields([InvalidField("#/age", "must be a positive integer")]))
```

```json
{"title":"Unprocessable Content","status":422,"errors":[{"pointer":"#/age","detail":"must be a positive integer"}]}
```

A second argument is the error's detail. A problem with a type of its own lists fields with
`with("errors", fields)`.

## The document

| Member | Is |
|---|---|
| `type` | the problem's type URI; left out where there is none, which the RFC reads as `about:blank` |
| `title` | the problem's title; without one, the status's reason phrase, unless the problem has a type of its own |
| `status` | the response's status, always |
| `detail` | the error's detail, which for an answer the server makes itself is the server's reason; left out where it is empty |
| `instance` | the problem's instance, left out where there is none |
| others | the extension members, in the order they were added |

The format answers `application/problem+json` whatever the request's `Accept` says. An application
serving pages beside an API sets `problemErrors` on the API's router and leaves the rest its own format.
