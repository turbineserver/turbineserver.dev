---
title: A turbine app backed by TernDB
summary: A TernDB connection pool as a lifecycle resource, typed handlers that decode rows into a derived type, a 404 where there is no row, and the pool's ping as a readiness check.
weight: 13
---

This page builds a small catalogue API over [TernDB](https://github.com/terndb), through its Avin
client, `terndb`. The client connects over a **Unix socket for now, so the database runs on the same
host as the server**; a TCP connection with TLS exists in the client but is not what this page uses.

```hocon
dependencies {
  terndb { git = "github.com/terndb/terndb-avin", version = "0.0.1" }
}
```

The module is `org.terndb.client`. Its source is
[github.com/terndb/terndb-avin](https://github.com/terndb/terndb-avin).

## The pool as a resource

A `TernPool` is shared by every handler and closes gracefully: `close()` refuses new callers and
waits for the connections lent out, and so for the queries in flight, to come back. A pool is what a
turbine [lifecycle](/guide/lifecycle/#resources) calls a `Resource`: `resource(name, open, close)`
opens it before the server listens and closes it once the server has drained. `open` pings the pool,
so a server whose database cannot be reached never listens.

```avin
import avin.time.seconds
import dev.avinlang.json.JsonEncoder
import dev.turbineserver.health.{check, health, Health}
import dev.turbineserver.json_body.Json

import dev.turbineserver.turbine.{
  get, lifecycle, mount, resource, Resource, router, Router, StatusError
}

import org.terndb.client.{FromRow, TernColumn, TernConfig, TernError, TernPool}

// A TernDB pool as a lifecycle resource: opened and pinged before the server listens, closed once it
// has drained.
database(config: TernConfig) -> Resource[TernPool] = resource(
  "terndb",
  () ->
    val pool = TernPool.open(config, maxSize = 8)
    pool.ping() match
      Ok(_) -> Ok(pool)
      Err(e) ->
        pool.close()
        Err(s"cannot reach TernDB: $e"),
  pool -> Ok(pool.close())
)
```

`TernPool.open` connects nothing; a connection is made when one is first asked for, up to `maxSize`,
and `ping()` is the first such request. A handler takes the pool by `get()`, which answers the pool
itself, not an `Option`: the server listens only once the resource is open and stops accepting before
it closes, so there is no request that finds it missing.

## Rows into types

`row.decode[T]()` reads a row into a type that `derives FromRow`, each field from the column of its
name, or of the name its `@TernColumn("name")` gives. A column that is missing or of another type is
an `Err(TernError)`, never a trap. `pool.use(c -> c.sql(text, params*))` lends a connection to the
query, and takes it back however the query ends; parameters follow the text, numbered `$1`, `$2`, ….

```avin
data Product(
    id: long,
    @TernColumn("product_name") name: string,
    price: long,
) derives FromRow, JsonEncoder

// A failed query is answered `502`; its reason is the operator's business, not the client's.
unavailable(e: TernError) -> StatusError = StatusError(502, "the database did not answer")

product(db: Resource[TernPool], id: long) -> Result[Json[Product], StatusError]
  val pool = db.get()
  val result = pool.use(
    c -> c.sql("select id, product_name, price from products where id = $1", id)
  ).mapErr(unavailable)?
  result.rows.headOption match
    Some(row) -> Ok(Json(row.decode[Product]().mapErr(unavailable)?))
    None -> Err(StatusError(404, s"there is no product $id"))

products(db: Resource[TernPool]) -> Result[Json[Vector[Product]], StatusError]
  val pool = db.get()
  val result = pool.use(
    c -> c.sql("select id, product_name, price from products order by id")
  ).mapErr(unavailable)?
  var found: Vector[Product] = []
  for row in result.rows
    found = found :+ row.decode[Product]().mapErr(unavailable)?
  Ok(Json(found))
```

Each handler answers a `Result[Json[T], StatusError]`: `?` ends it early with the error, which the
router's [error format](/guide/errors/) renders, and `Json` is [json-body](/addons/json-body/)'s
reply. A query with no row is a `404` and a query that fails is a `502`.

## The routes and the health check

The resource is passed to the function that builds the router, as the [lifecycle](/guide/lifecycle/)
page does, so each handler has what it uses and nothing is looked up when a request comes. The typed
handler `(id: long) -> …` reads `:id` from the path, answering `400` for an `id` that is not a number
before `product` is called; see [typed handlers](/guide/typed-handlers/). The pool's ping is the
[health](/addons/health/) add-on's readiness check, run only while the lifecycle is ready.

```avin
routes(db: Resource[TernPool], ops: Health) -> Router = router
  get("/products", () -> products(db))
  get("/products/:id", (id: long) -> product(db, id))
  mount("/", ops.routes())

main()
  val db = database(TernConfig(socket = Some("/run/terndb.sock"), password = Some("secret")))
  val life = lifecycle([db], grace = seconds(5))
  val ops = health(
    life,
    [check("terndb", () -> db.get().ping().mapErr(e -> s"$e"), timeout = seconds(1))],
  )
  val table = routes(db, ops).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

While the pool opens, `/readyz` answers `503`; if the database cannot be reached `serve` answers
`Err(StartFailed(…))` and the server never listens. Once serving, `GET /products/1` answers the row
as JSON, `GET /products/99` answers `404`, and `/readyz` answers `503 failed` as soon as a ping fails.
On `SIGTERM` the lifecycle drains first and closes the pool last, so the queries in flight finish
before the pool closes.

The dependencies of this page are `turbine`, `health`, `json-body`, `json` (for `derives JsonEncoder`)
and `terndb`, each as its own page lists it.
