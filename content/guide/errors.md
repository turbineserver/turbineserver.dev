---
title: Errors
summary: StatusError, the error format that renders every error response, and how it is scoped.
weight: 8
---

## One shape, one renderer

Every error response turbine makes is a `StatusError(status, detail, headers)`, rendered by one
function, the router's `ErrorFormat`. That covers the table's `404` and `405`, a typed handler's
input that does not read as its type (`400`, or an add-on's `415`), a `None` reply, an error a
handler or a middleware answers, the `500` of either trapping, and the answers the server makes
itself. A handler signals an error as a value, never by trapping.

A `StatusError` is itself a reply, so a handler answers one directly, or as the error side of a
`Result[T, StatusError]`, which ends the handler early with the error. `?` passes a parameter's
`ParamError` on as a `400`, and a form's `FormError` as the status the engine gives it:

```avin
import avin.net.http.ServerRequest
import dev.turbineserver.turbine.{get, router, StatusError}

// The `n` query parameter halved; a missing or malformed one is a `400` by `?`.
half(r: ServerRequest) -> Result[string, StatusError]
  val n = r.queryAs[int]("n")?
  if n rem 2 != 0 then return Err(StatusError(422, s"$n is odd"))
  Ok(s"${n / 2}")

val halves = router
  get("/half", (r: ServerRequest) -> half(r))
```

`GET /half?n=8` answers `200` with `4`, `?n=7` answers `422` with `7 is odd`, and `?n=x` answers
`400` with ``the query parameter `n` is `x`, which is not an int``.

## The error format

A format is a function from the error and the request (`None` for an answer the server makes
before a route has the request) to the response's headers and body. `errorFormat` sets one on a router, in either form, and a
middleware or a raw handler answers an error through `errorResponse(request, error)`, which renders
it in the format in scope for the request:

```avin
import avin.net.http.Response

import dev.turbineserver.turbine.{
  ErrorFormat, errorFormat, errorResponse, get, Middleware, mount, router, use
}

// The name of user `id`, or a `404` saying which user there is none of.
userName(id: long) -> Result[string, StatusError] =
  if id == 1 then Ok("ada") else Err(StatusError(404, s"there is no user $id"))

// Errors as one line, `error 404: there is no user 7`.
val oneLine: ErrorFormat = (e, _) -> Response.text(e.status, s"error ${e.status}: ${e.detail}")

// A `401` with a challenge, in whatever format the request's router renders errors in.
val requireKey: Middleware = h -> r ->
  if r.header("X-Key").isDefined then h(r)
  else
    errorResponse(
      r,
      StatusError(401, "an API key is required").withHeader("WWW-Authenticate", "Key"),
    )

val api = router
  errorFormat(oneLine)
  use(requireKey)
  get("/users/:id", (id: long) -> userName(id))

val site = router
  get("/", () -> "home")
  mount("/api", api)
```

As a builder, `router().errorFormat(oneLine).use(requireKey).get("/users/:id", (id: long) -> userName(id))`.

Here, given an `X-Key`, `/api/users/7` answers `404` with `error 404: there is no user 7`,
`/api/users/x` `400` with ``error 400: the route parameter `id` is `x`, which is not a long``, and
`/api/nothing` `404` with `error 404: `. Without one, anything under `/api` answers `401` with
`error 401: an API key is required` and `WWW-Authenticate: Key`. And `/nothing` answers a plain `404`.

A `StatusError`'s detail is a sentence for the client. Its headers are sent whatever the format
answers, in place of any of the same name the format gave, so a custom format never loses a `405`'s
`Allow`; the status and reason phrase are always the error's.

## Values for the format

A format sometimes needs more than the status and the detail: an error code, say, or the fields that
did not validate. An error carries these as typed values. `error.withValue(v)` answers the error
carrying `v`, and the format reads it with `error.value[T]()`, `None` where the error has no `T`:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{ErrorFormat, errorFormat, get, router, StatusError}

// The fields of a request that did not validate.
data Invalid(fields: Vector[string])

// Errors as their detail, then the invalid fields where the error carries them.
val withFields: ErrorFormat = (e, _) -> e.value[Invalid]() match
  Some(invalid) -> Response.text(e.status, s"${e.detail}: ${invalid.fields.mkString(", ")}")
  None -> Response.text(e.status, e.detail)

val signup = router
  errorFormat(withFields)
  get(
    "/signup",
    () -> StatusError(422, "some fields are not valid").withValue(Invalid(["name", "age"])),
  )
```

`GET /signup` answers `422` with `some fields are not valid: name, age`.

The type is the key, compared exactly, so a second value of one type replaces the first. Values are for
the format alone: turbine never sends them, `plainErrors` ignores them, and the errors turbine makes
itself carry none.

## Where a format applies

`errorFormat` is scoped as [`use`](/guide/middleware/) is: it renders the errors of its router's
subtree. Every router mounted under it that sets none of its own takes it, and the root's renders
where no router sets one. When the root sets none either, the default is `plainErrors`: the detail as
plain text, or the reason phrase where there is none.

Every middleware covering a route renders in the route's format, the root's `requireKey` included, so
a request is answered in one format however far out the error is made. A `404` or `405` takes the
format as it takes the middleware: that of the router at the most specific prefix the path reaches,
or of every route matching the path, and where several routers stand there, only one they share.

## Traps

A trap is answered `500` in the route's format, whether the handler traps or a middleware covering it,
before or after calling it. The trap's message is never sent: it is the server's to log. So a handler
trapping on a missing map key, whose report shows the key, keeps a key it took from a header or a
token out of the `500`. The `500` is rendered before any failure observer runs, so a middleware's
`onFailed` observer sees it as the response so far. A format that itself traps while rendering is
passed over, and the client still gets a `500`.

A streamed body whose read fails in the handler or a middleware is answered in the route's format too:
`413` over the reader's limit, `408` too slow, `400` malformed.

For these answers the format is given the request as the server read it. The method, target, path,
query, headers and `remote` are there. The body, the route and its parameters, and whatever a
middleware changed or added with `withValue` are not.

Every answer the server makes before a route or its middleware has the request, such as the `413` of a
buffered body past `maxBodyBytes`, `table.serve` renders in the root's format. The table's `errorPage`
is that rendering, for [serving](/guide/serving/#error-pages) `handle` with the engine's `serve`
directly.

The server's reason for such an answer, a phrase for the client like `the body is over the limit of 8
bytes`, is the error's `detail`, so `plainErrors` sends it as the body. It may hold text the client
sent, so a format writing HTML or JSON escapes the detail as it escapes any text. The `500` of a trap
has no detail.

```avin
import avin.html.escapeHtml

// Errors as a small HTML page, the detail escaped where there is one.
val htmlErrors: ErrorFormat = (e, _) ->
  val said = if e.detail == "" then "" else s"<p>${escapeHtml(e.detail)}</p>"
  Response.html(e.status, s"<h1>${e.status}</h1>$said")
```

With `router().errorFormat(htmlErrors)` compiled to `table`, `table.errorPage(414, "the target /<b>
is too long")` answers `<h1>414</h1><p>the target /&lt;b&gt; is too long</p>`, and
`table.errorPage(408, "")` answers `<h1>408</h1>`.

## Other formats

The [problem-json](/addons/problem-json/) add-on is an `ErrorFormat` rendering errors as RFC 9457's
`application/problem+json`. The add-ons that refuse a request, [json-body](/addons/json-body/),
[rate-limit](/addons/rate-limit/) and [static](/addons/static/), raise `StatusError`s, so they take
whatever format the application sets.
