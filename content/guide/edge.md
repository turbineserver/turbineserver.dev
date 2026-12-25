---
title: Serving on the internet
summary: One complete program serving a site on ports 80 and 443 with nothing in front of it, its certificates obtained and renewed by itself, files, an API forwarded to upstreams, health, logs and limits, and how to run it.
weight: 17
---

A turbine program can face the internet itself, with no other server in front of it: it holds its own
certificates, answers port 80 and port 443, serves its files and forwards an API to the servers behind
it. This page puts together, in one program, what the pages it links to describe one at a time.

The program depends on turbine and these add-ons, and on Avin's `config` package for its settings:

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.27" }
  acme { git = "github.com/turbineserver/acme", version = "0.0.7" }
  static { git = "github.com/turbineserver/static", version = "0.0.7" }
  compress { git = "github.com/turbineserver/compress", version = "0.0.7" }
  proxy { git = "github.com/turbineserver/proxy", version = "0.0.8" }
  health { git = "github.com/turbineserver/health", version = "0.0.8" }
  access-log { git = "github.com/turbineserver/access-log", version = "0.0.8" }
  rate-limit { git = "github.com/turbineserver/rate-limit", version = "0.0.7" }
  config { git = "github.com/avin-lang/config", version = "0.0.3" }
}
```

## The program

```avin
import avin.net.http.Response
import avin.process.exit
import avin.time.seconds
import dev.avinlang.config
import dev.avinlang.config.FromConfig
import dev.turbineserver.access_log.accessLog
import dev.turbineserver.acme.{AutoCertificates, DirectoryStorage, LetsEncrypt, LetsEncryptStaging}
import dev.turbineserver.compress.compress
import dev.turbineserver.health.{check, Check, health, Health}
import dev.turbineserver.proxy.{HealthCheck, ReverseProxy}
import dev.turbineserver.rate_limit.rateLimit
import dev.turbineserver.static.files
import dev.turbineserver.turbine.{get, host, lifecycle, mount, router, Router, scope, use}

data Settings(
    name: string,
    contact: string,
    upstreams: Vector[string],
    storage: string = "/var/lib/site/certificates",
    root: string = "/srv/site/public",
    staging: bool = false,
    address: string = "0.0.0.0",
    httpPort: int = 80,
    httpsPort: int = 443,
) derives FromConfig

// The site: `www.` sent to the bare name, the health routes, the API forwarded to the upstreams and
// every other path a file, compressed where that is worth it, each request logged.
routes(settings: Settings, api: ReverseProxy, ops: Health) -> Router = router
  use(accessLog())
  host(s"www.${settings.name}")
    get(
      "/*rest",
      r -> Response.empty(308).withHeader("Location", s"https://${settings.name}${r.target}"),
    )
  mount("/", ops.routes())
  scope("/api")
    use(rateLimit(20, seconds(1), burst = 40))
    mount("/", api.routes)
  scope("/")
    use(compress())
    get("/*page", files(settings.root))

// What the program serves with, made from its settings.
class Site(settings: Settings)
  val certificates = AutoCertificates(
    [settings.name, s"www.${settings.name}"],
    settings.contact,
    DirectoryStorage(settings.storage),
    agreesToTerms = true,
    authority = if settings.staging then LetsEncryptStaging else LetsEncrypt,
  )
  val api = ReverseProxy(
    settings.upstreams,
    stripPrefix = "/api",
    healthCheck = Some(HealthCheck("/health", seconds(5))),
  )
  val redirects = certificates.redirects(settings.address, settings.httpPort, settings.httpsPort)
  val life = lifecycle([redirects, certificates, api], grace = seconds(5), deadline = seconds(30))
  val ops = health(life, [held(certificates)], readyPath = "/healthz")
  val table = routes(settings, api, ops).compile().ok.get

// A check that passes while every name has a valid certificate.
held(certificates: AutoCertificates) -> Check =
  check(
    "certificates",
    () -> if certificates.allValid() then Ok(()) else Err("a name has no valid certificate"),
  )

main()
  config.load[Settings]("app.hocon", env = "APP") match
    Err(e) ->
      eprintln(e)
      exit(1)
    Ok(settings) ->
      val site = Site(settings)
      site.life.run(() -> site.certificates.serve(
        site.table,
        settings.address,
        settings.httpsPort,
      )) match
        Ok(_) -> ()
        Err(e) ->
          eprintln(e.message)
          exit(1)
```

With this `app.hocon` beside it, and every other setting left at its default:

```hocon
name = "example.com"
contact = "admin@example.com"
upstreams = ["http://10.0.0.5:8080", "http://10.0.0.6:8080"]
```

the program serves `example.com` and `www.example.com` by https on port 443 of every address, and
port 80 of every address sends each request there.

## What each part does

- **The settings** are read as [configuration](/guide/configuration/) describes: from `app.hocon`,
  each overridden by an `APP_` variable, `APP_STAGING=true` or
  `APP_UPSTREAMS=http://10.0.0.7:8080, http://10.0.0.8:8080`. Every problem with them is printed
  together and the program ends with status 1, as it does when the lifecycle cannot start or the
  server cannot listen.
- **The certificates** are [acme](/addons/acme/)'s `AutoCertificates`, one for the name and one for
  its `www.`, kept in `storage`. `serve` presents them on the https port. `redirects()` serves port
  80, answering the authority's `http-01` challenges and sending every other request to https with
  `308`; a request naming a host that is none of the two is answered `421`.
- **`www.`** is a [host](/guide/mounting/#several-sites-on-one-port) of its own whose one route
  sends a `GET` or `HEAD` of any path and query to the same path and query on the bare name, with
  `308`. Every other host, the bare name among them, gets the routes outside it.
- **The files** under `root` are [static](/addons/static/)'s, `/` answered with `index.html`, and
  [compress](/addons/compress/) compresses those worth it for the clients that accept it. It covers
  only the files, not the API, whose responses are the upstreams' own.
- **The API** is [proxy](/addons/proxy/)'s `ReverseProxy`: `/api/users/7` reaches an upstream as
  `/users/7`, the upstreams taking turns, one that fails passed over, and a WebSocket or other upgrade
  carried through both ways. Each upstream is asked `GET /health` every five seconds.
- **The limit** is [rate-limit](/addons/rate-limit/)'s, twenty requests a second for each client with
  bursts of forty, on the API alone. With nothing in front of the server a request's address is the
  client's own, so no [trusted proxies](/guide/proxy/) are declared.
- **Health** is [health](/addons/health/)'s: `/livez` answers while the process answers, and
  `/healthz` while the lifecycle serves and every name has a valid certificate, which is what a
  supervisor or a monitor asks. `/healthz?verbose` says which check failed.
- **The log** is [access-log](/addons/access-log/)'s, one line a request on standard error, covering
  every route, the `www.` redirects and the health routes among them.
- **The lifecycle** ([the application lifecycle](/guide/lifecycle/)) starts port 80, then the
  certificates, then the proxy's health checks, and the https server listens once all three have. On
  `SIGTERM` or `SIGINT` `/healthz` turns `503`, the server goes on accepting for five seconds, the
  requests in flight have thirty to finish, and the three stop in the reverse order.

## Running it

Ports 80 and 443 are privileged: a program binds them as `root` or with the `CAP_NET_BIND_SERVICE`
capability. Run it as a user of its own with that one capability, under systemd for example:

```ini
[Unit]
Description=example.com
After=network-online.target
Wants=network-online.target

[Service]
User=site
Group=site
WorkingDirectory=/srv/site
ExecStart=/srv/site/bin/site
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
Restart=on-failure
TimeoutStopSec=45

[Install]
WantedBy=multi-user.target
```

`WorkingDirectory` is where `app.hocon` is read from. `TimeoutStopSec` is longer than the grace and
the deadline together, so systemd's `SIGTERM` is given the whole drain before it kills the process.
The certificate storage holds the account and the private keys, so it belongs to the service's user
and no one else:

```sh
sudo install -d -o site -g site -m 0700 /var/lib/site/certificates
```

To deploy a new version without dropping requests, both servers take `listen`: give `serve` and
`redirects` the same `ListenOptions(reusePort = true, ...)` as in
[Restarting without dropping requests](/guide/lifecycle/#restarting-without-dropping-requests), and the
new process binds ports 443 and 80 while the old one drains.

## Before the first start

The authority checks each name by connecting to it, on port 443 for the default `tls-alpn-01`
challenge. So before the program first starts, the DNS records of the name and of `www.` must point
at the machine, `A` and, where it has one, `AAAA`, and ports 80 and 443 must be open to the
internet. A name whose records point elsewhere fails, and its next attempt waits, five minutes at
first and longer each time ([renewal and failures](/addons/acme/#renewal-and-failures)).

## Staging first

Start with `APP_STAGING=true`. Let's Encrypt's staging authority checks the names in the same way,
with limits far higher than production's, so a mistake in DNS or the firewall costs nothing. Its
certificates are trusted by no browser, but `/healthz` turning `200` shows that every name has one.
Then remove the variable and restart: staging and production are kept apart in the storage, so the
production certificates are asked for afresh and a staging one is never presented in their place.

## What to watch

- **`/healthz`**, which answers `503` while any name lacks a valid certificate. A monitor asking it
  from outside also sees the DNS, the firewall and the certificate together.
- **The certificates' events**, written to the log: a certificate obtained, a renewal among them, or
  picked up from the storage is information, and a failed attempt, a damaged file or a storage
  problem is a warning. Given `onEvent`, the program sends them where it likes.
- **`site.certificates.status()`**, a `CertificateStatus` for each name: when its certificate
  expires, when it is renewed, and the last failure, with how many attempts and when the next is.
  See [status and events](/addons/acme/#status-and-events).
