---
title: The application lifecycle
summary: Services started before the server listens and stopped after the last request, a drain on a signal, a second signal that forces the end, and readiness that follows the state.
weight: 12
---

A `Lifecycle` runs a server between the services it needs: a database pool, a background worker,
anything opened before the first request and closed after the last. It is what an application serves
with in production, in place of the table's own `serve`, which listens and nothing more.

## Services

A `Service` has a `name`, a `start()` and a `stop()`, each answering `Err` with a reason where it
fails; `service(name, start, stop)` makes one from two functions. The services are ordinary values
made first, so the routers are built with them, each handler given what it uses:

```avin
import avin.net.http.Response
import avin.threads.Atomic
import avin.time.seconds
import dev.turbineserver.turbine.{get, lifecycle, Lifecycle, router, Router, service, Service}

// A pool of database connections, opened before the server listens and closed once it has drained.
class Pool(val url: string): Service
  private val open = Atomic(false)

  override name -> string = "db"

  override start() -> Result[unit, string]
    open.store(true)
    Ok(())

  override stop() -> Result[unit, string]
    open.store(false)
    Ok(())

  query(sql: string) -> string = if open.load() then s"the rows of $sql" else fail(
    "the pool is closed"
  )

// The routes, given the pool they read and the lifecycle whose state they answer.
routes(pool: Pool, life: Lifecycle) -> Router = router
  get("/items", () -> pool.query("items"))
  get(
    "/readyz",
    () -> if life.isReady() then Response.text(200, "ok") else Response.text(
      503,
      s"${life.state()}",
    ),
  )

main()
  val pool = Pool("postgres://localhost/shop")
  val mailer = service("mailer", () -> Ok(()), () -> Ok(()))
  val life = lifecycle([pool, mailer], grace = seconds(5), deadline = seconds(30))
  val table = routes(pool, life).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(ended) -> if not ended.drained then eprintln("requests were still running at the deadline")
    Err(e) -> eprintln(e.message)
```

## Starting

`serve(table, host, port)` starts `db`, then `mailer`, each only once the one before it has started,
and the server listens once both have. A service that cannot start stops those already started,
newest first, and `serve` answers `Err(StartFailed(…))` without listening; a server that cannot
listen stops them too (`ListenFailed`). A stop asked for while the services start starts no more of
them and stops those that did.

`run(listen)` is the same with the server started by a function, for a table served with other
settings or at a Unix socket: `life.run(() -> table.serveUnix("/run/shop.sock"))`. A lifecycle runs once.

## Draining

`SIGTERM` and `SIGINT` ask the lifecycle to stop, and so does `requestStop()`, from any thread, and a
server stopped by other code. It then drains, in this order:

1. The state turns `Draining` at once, so a readiness route answers `503`.
2. The server goes on accepting for the `grace` (none by default), which lets a load balancer see it.
3. The server stops accepting.
4. The requests in flight are given the `deadline` (thirty seconds by default) to finish.
5. The services stop in the reverse of their order, `mailer` before `db`, every one even where one
   before it fails.

`serve` answers an `Ended`: whether the server listened, whether every request finished within the
deadline (`drained`), whether the end was forced, and each service that did not stop cleanly, as a
`StopFailure`.

## Forcing the end

A second request to stop, the operator pressing Ctrl-C again, forces the end: `onForce` runs, given
the signal that forced it, or `None` where `requestStop` did. Unless the lifecycle is given another,
it is `forcedExit`, which ends the program with the shell's status for a program a signal ended, 128
and the signal's number (`130` for a second `SIGINT`, `143` for a second `SIGTERM`), or `1` without a
signal; `forcedStatus` answers that number. An `onForce` that returns cuts the grace and the deadline
short and the services are stopped.

## The parameters

| Parameter | Default | Meaning |
|---|---|---|
| the services | none | The services, started in order and stopped in the reverse. |
| `grace` | none | How long the server goes on accepting once draining begins. |
| `deadline` | thirty seconds | How long the requests in flight have to finish. |
| `signals` | `[signal.Terminate, signal.Interrupt]` | The signals watched; `[]` watches none, leaving `requestStop` and the server. |
| `onForce` | `forcedExit` | What runs on a second request to stop. |

While the lifecycle runs, the signals it watches no longer end the program. It looks for a signal
every 20 milliseconds, and the arrivals of one signal between two looks count as one request, so a
second signal must come at least that long after the first to force the end. A signal that cannot be
watched is `Err(SignalRefused(…))` before anything starts.

## Resources

A service that makes a value, a database pool or a client, is a `Resource[T]`:
`resource(name, open, close)` opens the value with `open`, answering `Err` with a reason where it
cannot, and closes it with `close` (nothing by default). A resource is a `Service`, given to the
lifecycle in the same list, opened in its order and closed in the reverse with the others. It is made
before the lifecycle, so the routers are built with it, and a handler takes the value by `get()`:

```avin
import avin.threads.Atomic
import dev.turbineserver.turbine.{get, lifecycle, resource, Resource, router, Router, service}

// A pool of connections to `url`, which refuses queries once it is closed.
class ShopPool(val url: string): Sendable
  private val closed = Atomic(false)

  query(sql: string) -> string = if closed.load() then fail(
    "the pool is closed"
  ) else s"the rows of $sql"

  close() = closed.store(true)

// What the shop knows at its start, read from the pool once it is open.
data Catalogue(items: string)

routes(db: Resource[ShopPool], catalogue: Resource[Catalogue]) -> Router = router
  get("/items", () -> db.get().query("items"))
  get("/catalogue", () -> catalogue.get().items)

main()
  val db = resource(
    "db",
    () -> Ok(ShopPool("postgres://localhost/shop")),
    pool ->
      pool.close()
      Ok(())
  )
  val catalogue = resource("catalogue", () -> Ok(Catalogue(db.get().query("catalogue"))))
  val life = lifecycle([db, catalogue, service("mailer", () -> Ok(()))])
  val table = routes(db, catalogue).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

`serve` opens `db`, then `catalogue`, whose `open` reads `db` by `get()`, since a resource listed
earlier is open by then; then it starts `mailer` and listens. A failed `open` is a failed start: the
resources and services before it are closed and stopped, newest first, and the server never listens.
At the end `mailer` stops, then `catalogue` and `db` close, each even where one before it fails; a
failed `close` is a `StopFailure`, and the value is gone either way.

The server listens only once every resource is open and stops accepting before any closes, so in a
handler `get()` always answers the value, read from any thread without a lock. Outside that time
`get()` traps, naming the resource (in a handler, a `500`): code that reads a resource before the
lifecycle has started it is wrong, and the trap says so rather than handing every handler an `Option`
to unwrap. Code that may run outside that time asks `current()`, an `Option[T]`, or `isOpen()`. A
request that is still running when the `deadline` passes may find its resources closed. A resource
opens once per run: listed twice, its second open fails.

## Restarting without dropping requests

`serve` takes the socket options to listen with, `listen`, the engine's `ServerListen` unless given
others. With `reusePort = true` a new process binds the port the old one still listens on, so a
deploy is: start the new process, then signal the old one. The old lifecycle drains, its requests in
flight finishing within the `deadline`, and the process exits, while the new one has been answering
since it bound:

```avin
import avin.net.ListenOptions
import avin.net.http.ServerListen
import dev.turbineserver.turbine.{Lifecycle, RouteTable}

restart(life: Lifecycle, table: RouteTable)
  val sharing = ListenOptions(reusePort = true, connections = ServerListen.connections)
  _ = life.serve(table, "0.0.0.0", 8080, listen = sharing)
```

Every process sharing the port sets `reusePort`; one that does not fails to bind with the engine's
error. While both listen, the system decides which gets each new connection: Linux spreads them
across both, so for a moment the old process still receives some, while macOS gives them to the
newest listener. The old process finishes what it received as part of its drain; a connection already
waiting in its queue when it stops accepting may be refused, which a load balancer's retry covers.

## State and readiness

`state()` is `Starting`, `Ready`, `Draining` or `Stopped`, and `isReady()` is true exactly while it is
`Ready`. Both may be read from any thread, so a readiness route, the [health](/addons/health/)
add-on's among them, answers from the lifecycle rather than from a flag of its own.

## Passing services to routers

Passing services to the functions that build routers, as `routes(pool, life)` does above, is all the
wiring there is. There is no container to register them in and no lookup by name: the compiler checks
that each handler has what it uses, and nothing is looked up when a request comes. A handler that
needs a service it was not given is an error before the program runs, not a failure on the first
request.
