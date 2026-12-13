---
title: Getting started
summary: Install Avin, add turbine to a project, and serve and test a first API.
weight: 1
---

## Install Avin

turbine is written in [Avin](https://avinlang.dev/) and compiled with it. On an Apple silicon Mac,
with Homebrew:

```sh
brew install avin-lang/tap/avin
avin --version
```

Avin's own [getting started](https://avinlang.dev/getting-started/) has the other ways to install
it and what it needs beside itself.

## Make a project

`avin new` writes a program package: its manifest `avin.hocon`, a module named after the project,
a `main.avin` that uses it, and a test.

```sh
avin new hello-api
cd hello-api
```

## Add turbine

turbine is a package fetched from its git repository. `avin add` adds its highest release to the
manifest:

```sh
avin add github.com/turbineserver/turbine
```

or write the line in `avin.hocon` yourself:

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.10" }
}
```

Its modules come in under `dev.turbineserver.turbine`. The HTTP engine it is built on is Avin's
standard `avin.net.http`, which needs no dependency.

## A first API

The routes go in the project's module, `hello_api/hello_api.avin`, where the tests can reach them:

```avin
module hello_api

import avin.net.http.Response
import dev.turbineserver.turbine.{get, post, router}

val app = router
  get("/", () -> "hello from turbine")
  get("/greet/:name", (name: string) -> s"hello, $name")
  get("/add/:a/:b", (a: int, b: int) -> s"${a + b}")
  post("/echo", r -> Response.text(200, r.text))
```

`router` followed by an indented block declares a router, one route on each line. The first three
handlers are **typed**: their parameter types say what each reads from the path, in order, and the
string each answers is sent as a `200` with a plain-text body. The last is a **raw** handler, given
the whole `ServerRequest` and answering a `Response` of its own making.

`main.avin` serves it:

```avin
import hello_api.app

main()
  val table = app.compile().ok.get
  val server = table.serve("127.0.0.1", 8080).ok.get
  println(s"listening on http://127.0.0.1:${server.port()}")
  server.join()
```

`compile()` turns the router into a route table, checking it as it goes: a malformed pattern, two
routes that would match the same paths, or a handler that does not fit its route is reported here,
before the server listens. The table's `serve` listens and answers each request through the table.
[Compiling and serving](/guide/serving/) shows how to report those problems rather than
stop on them. A server that is to run in production is served through a
[lifecycle](/guide/lifecycle/), which starts and stops the services it needs and drains on a signal;
this `serve` is the plain form, for trying the API out.

## Run it

```sh
avin run
```

and from another terminal:

```sh
curl http://127.0.0.1:8080/greet/ada
curl http://127.0.0.1:8080/add/2/40
curl http://127.0.0.1:8080/add/2/forty
curl -d 'round trip' http://127.0.0.1:8080/echo
curl -i -X DELETE http://127.0.0.1:8080/
```

which answer

```text
hello, ada
42
the route parameter `b` is `forty`, which is not an int
round trip
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
…
```

The third is a `400`: a value that does not read as its parameter's type is answered for you,
naming it, and the handler never runs. The last is the table's own `405`, since `/` has a route but
not for `DELETE`; a path no route matches gets its `404`.

## Test it

A route table answers a request without a network, so a test asks it directly. Replace the test in
`tests/` with:

```avin
module tests

import avin.net.http.ServerRequest
import hello_api.app

@test("the greeting names its guest")
greets()
  val table = app.compile().ok.get
  assertEq(table.handle(ServerRequest("GET", "/greet/ada")).text, "hello, ada")
  assertEq(table.handle(ServerRequest("GET", "/add/2/forty")).status, 400)
```

and run

```sh
avin test
```

## Next

The [guide](/guide/) goes through routers, patterns, mounting, middleware and typed handlers in
order. The [add-ons](/addons/) are the packages for what a production API needs beside routing.
