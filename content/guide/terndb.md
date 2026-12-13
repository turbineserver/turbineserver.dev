---
title: A turbine app backed by TernDB
summary: A TernDB connection pool as a lifecycle service, typed handlers that decode rows into a derived type, a 404 where there is no row, and the pool's ping as a readiness check.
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

## The pool as a service

A `TernPool` is shared by every handler and closes gracefully: `close()` refuses new callers and
waits for the connections lent out, and so for the queries in flight, to come back. That is the shape
of a [lifecycle](/guide/lifecycle/) `Service`: `start` opens the pool and pings it, so a server whose
database cannot be reached never listens, and `stop` closes it once the server has drained.

```avin
import avin.threads.Atomic
import avin.time.seconds
import dev.avinlang.json.JsonEncoder
import dev.turbineserver.health.{check, health, Health}
import dev.turbineserver.json_body.Json
import dev.turbineserver.turbine.{get, lifecycle, mount, router, Router, Service, StatusError}
import org.terndb.client.{FromRow, TernColumn, TernConfig, TernError, TernPool}

// A TernDB pool as a lifecycle service: opened and pinged before the server listens, closed once it
// has drained.
class Database(val config: TernConfig): Service
  private val current = Atomic[Option[TernPool]](None)

  override name -> string = "terndb"

  override start() -> Result[unit, string]
    val pool = TernPool.open(config, maxSize = 8)
    pool.ping() match
      Ok(_) ->
        current.store(Some(pool))
        Ok(())
      Err(e) ->
        pool.close()
        Err(s"cannot reach TernDB: $e")

  override stop() -> Result[unit, string]
    current.swap(None) match
      Some(pool) -> Ok(pool.close())
      None -> Ok(())

  // The pool, or the `503` a request meets before the service has started or after it has stopped.
  pool() -> Result[TernPool, StatusError] = current.load() match
    Some(p) -> Ok(p)
    None -> Err(StatusError(503, "the database is not available"))

  // Readiness: a pooled connection answers a ping.
  ping() -> Result[unit, string] = pool() match
    Ok(p) -> p.ping().mapErr(e -> s"$e")
    Err(e) -> Err(e.detail)
```

`TernPool.open` connects nothing; a connection is made when one is first asked for, up to `maxSize`,
and `ping()` is the first such request. `Database` holds the pool in an `Atomic`, so a handler reads
it from any thread and sees `None`, answered `503`, outside the time the server is serving.

## Rows into types

`row.decode[T]()` reads a row into a type that `derives FromRow`, each field from the column of its
name, or of the name its `@TernColumn("name")` gives. A column that is missing or of another type is
an `Err(TernError)`, never a trap. `pool.use(c -> c.sql(text, params*))` lends a connection to the
query, and takes it back however the query ends; parameters follow the text, numbered `$1`, `$2`, ….

```avin
data Product(id: long, @TernColumn("product_name") name: string, price: long) derives FromRow, JsonEncoder

// A failed query is answered `502`; its reason is the operator's business, not the client's.
unavailable(e: TernError) -> StatusError = StatusError(502, "the database did not answer")

product(db: Database, id: long) -> Result[Json[Product], StatusError]
  val pool = db.pool()?
  val result = pool.use(
    c -> c.sql("select id, product_name, price from products where id = $1", id)
  ).mapErr(unavailable)?
  result.rows.headOption match
    Some(row) -> Ok(Json(row.decode[Product]().mapErr(unavailable)?))
    None -> Err(StatusError(404, s"there is no product $id"))

products(db: Database) -> Result[Json[Vector[Product]], StatusError]
  val pool = db.pool()?
  val result = pool.use(c -> c.sql("select id, product_name, price from products order by id")).mapErr(unavailable)?
  var found: Vector[Product] = []
  for row in result.rows
    found = found :+ row.decode[Product]().mapErr(unavailable)?
  Ok(Json(found))
```

Each handler answers a `Result[Json[T], StatusError]`: `?` ends it early with the error, which the
router's [error format](/guide/errors/) renders, and `Json` is [json-body](/addons/json-body/)'s
reply. A query with no row is a `404`, a query that fails is a `502`, and a pool that is not there is
a `503`.

## The routes and the health check

The pool is passed to the function that builds the router, as the [lifecycle](/guide/lifecycle/)
page does, so each handler has what it uses and nothing is looked up when a request comes. The typed
handler `(id: long) -> …` reads `:id` from the path, answering `400` for an `id` that is not a number
before `product` is called; see [typed handlers](/guide/typed-handlers/). The pool's ping is the
[health](/addons/health/) add-on's readiness check, run only while the lifecycle is ready.

```avin
routes(db: Database, ops: Health) -> Router = router
  get("/products", () -> products(db))
  get("/products/:id", (id: long) -> product(db, id))
  mount("/", ops.routes())

main()
  val db = Database(TernConfig(socket = Some("/run/terndb.sock"), password = Some("secret")))
  val life = lifecycle([db], grace = seconds(5))
  val ops = health(life, [check("terndb", () -> db.ping(), timeout = seconds(1))])
  val table = routes(db, ops).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

While the pool starts, `/readyz` answers `503`; if the database cannot be reached `serve` answers
`Err(StartFailed(…))` and the server never listens. Once serving, `GET /products/1` answers the row
as JSON, `GET /products/99` answers `404`, and `/readyz` answers `503 failed` as soon as a ping fails.
On `SIGTERM` the lifecycle drains first and stops `Database` last, so the queries in flight finish
before the pool closes.

The dependencies of this page are `turbine`, `health`, `json-body`, `json` (for `derives JsonEncoder`)
and `terndb`, each as its own page lists it.
