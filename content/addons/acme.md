---
title: acme
summary: Certificates from an ACME authority such as Let's Encrypt, obtained, presented and renewed by the server itself, several instances sharing one storage.
weight: 11
---

`AutoCertificates` is given the names, a contact and a place to keep certificates, and the server it
serves gets its certificates from an ACME authority, presents them and renews them without a restart.
It is a turbine `Service` and the `TlsSource` the server presents certificates from, so it is placed in
the [lifecycle](/guide/lifecycle/) like any other service. Under it is the protocol's client (RFC 8555),
for a program that wants to ask for certificates itself.

```hocon
dependencies {
  acme { git = "github.com/turbineserver/acme", version = "0.0.4" }
}
```

Source: [github.com/turbineserver/acme](https://github.com/turbineserver/acme).

## Using it

A complete HTTPS server on port 443 and its redirects on port 80, inside a `lifecycle`:

```avin
import avin.process.exit
import dev.turbineserver.acme.{AutoCertificates, DirectoryStorage}
import dev.turbineserver.turbine.{get, lifecycle, router}

main()
  val certificates = AutoCertificates(
    ["example.com", "www.example.com"],
    "admin@example.com",
    DirectoryStorage("/var/lib/shop/certificates"),
    agreesToTerms = true,
  )
  val site = router
    get("/", () -> "Hello over https")
  val table = site.compile().ok.get
  val life = lifecycle([certificates.redirects(), certificates])
  life.run(() -> certificates.serve(table)) match
    Ok(_) -> ()
    Err(e) ->
      eprintln(e.message)
      exit(1)
```

`serve(table)` serves on port 443 of every address and tells the certificates that the server listens.
`redirects()` is a resource serving port 80: it answers `http-01` challenges and sends every other
request to the same name, path and query by https with `308 Permanent Redirect`, which keeps the method
and body. The redirect is only ever to one of the names held: a request whose `Host` is any other is
answered `421 Misdirected Request` rather than sent where it says.

The start asks the authority nothing: it takes up the certificates already stored, so a server whose
authority cannot be reached starts and presents them all the same. The first certificate of a name is
asked for once the server listens. Until a name has a certificate its handshakes are refused, or go to
`fallback`, another `TlsSource`, where one is given. A renewed certificate is presented from the next
handshake on; connections already open keep the one they began with.

`agreesToTerms = true` says that whoever runs the program has read the authority's terms of service and
agrees to them; with `false` no account is made. `contact` is an email address, a URL such as
`mailto:…`, or `""` for none. Each name has a certificate of its own, in lower case and ASCII as a
certificate writes it.

## Challenges

`kinds` are the challenges answered, the preferred first:

| Kind | The authority asks | Answered by |
|---|---|---|
| `TlsAlpn01` (the default) | port 443 of the name, in a TLS handshake offering only `acme-tls/1` | the server itself |
| `Http01` | `GET /.well-known/acme-challenge/…` on port 80 of the name | `redirects()`, or `answering(next)` |

`TlsAlpn01` needs the server on port 443 of every name and nothing else. With `Http01`, `redirects()`
answers the challenge, and so does any server of your own whose handler is wrapped by `answering(next)`:
it answers the challenge pages and gives every other request to `next`. A path under
`/.well-known/acme-challenge/` that is no challenge being shown is `404`, never `next`'s.
`redirecting(httpsPort)` is the redirecting handler alone.

`serve` and `redirects()` both take `listen`, the socket options to bind with. Giving both
`reusePort = true` lets a new process bind ports 443 and 80 while the old one drains, as in
[Restarting without dropping requests](/guide/lifecycle/#restarting-without-dropping-requests).

## Staging and production

The `authority` is the real Let's Encrypt unless another is given. While trying a program out, use
`LetsEncryptStaging`, whose certificates nothing trusts but whose limits are far higher; `Authority(url)`
is any other, by its directory's URL:

```avin
import avin.net.tls.TlsServer

import dev.turbineserver.acme.{
  AutoCertificates, CertificateEvent, DirectoryStorage, Http01, LetsEncryptStaging, TlsAlpn01,
  logEvent
}

trial(usual: TlsServer) -> AutoCertificates = AutoCertificates(
  ["example.com"],
  "admin@example.com",
  DirectoryStorage("/var/lib/shop/certificates"),
  agreesToTerms = true,
  authority = LetsEncryptStaging,
  kinds = [TlsAlpn01, Http01],
  fallback = Some(usual),
  onEvent = (e: CertificateEvent) ->
    logEvent(e)
    if e.isTrouble then eprintln(s"page the operator: $e")
)
```

A `DirectoryStorage` keeps each authority in a directory of its own, so a staging certificate is never
taken for a real one, and changing `authority` while keeping the storage is safe. Under it are the
account, each name's certificate (its chain and private key in one file), the failures and the
challenges. Every file is `0600` from the moment it exists and every directory made is `0700`; a file
is written beside its place, synced and renamed over it, so a reader or a crash sees the old text or the
new. The keys are unencrypted, readable by the program's user. `CertificateStorage` is a trait, so
another place to keep them is a class implementing `read`, `write`, `remove` and `lock`.

What cannot be used, a certificate whose key is not its own or an account that does not read, is reported
as `Damaged` once, and a new one is asked for in its place.

## Renewal and failures

A certificate is renewed when about a third of its lifetime is left (between 30 and 36 per cent, drawn
for each), so a certificate of 90 days is renewed some 60 days in and instances and names do not all ask
at once.

A failed attempt keeps the current certificate presented. The next waits `firstRetry` (five minutes),
then twice as long each time up to `longestRetry` (six hours), with up to a quarter more at random;
where the authority says how long to wait, a `RateLimited` or `Refused` error's `retryAfter`, the wait
is at least that. The attempt is recorded in the storage before the authority is asked, so a program
that crashes and starts again counts it as failed and asks no sooner: a crash loop never orders again on
every start, and every instance waits for the same time.

## Several instances

Instances given the same storage, on one machine or on several sharing a file system with its locks,
share the account, the certificates and the challenges. One at a time holds a name's lock and asks for
its certificate; having taken the lock it reads the storage again and uses what another just stored.
Every instance looks every `interval` (a minute) and takes up a certificate another stored, with no
restart. A challenge is kept in the storage, so whichever instance the authority reaches answers it.

## Status and events

`status()` answers a `CertificateStatus` for each name: the dates of the certificate presented, when it
is renewed, the last `CertificateFailure` (its reason, attempts, when it failed and when the next
attempt is), and a storage problem while there is one. `allValid()` says whether every name has a
certificate valid now, which is what a readiness check wants:

```avin
import avin.process.exit
import dev.turbineserver.acme.{AutoCertificates, DirectoryStorage}
import dev.turbineserver.health.{check, health}
import dev.turbineserver.turbine.{get, lifecycle, mount, router}

main()
  val certificates = AutoCertificates(
    ["example.com"],
    "admin@example.com",
    DirectoryStorage("/var/lib/shop/certificates"),
    agreesToTerms = true,
  )
  val life = lifecycle([certificates.redirects(), certificates])
  val ops = health(
    life,
    [
      check(
        "certificates",
        () -> if certificates.allValid() then Ok(()) else Err("a name has no valid certificate"),
      ),
    ],
  )
  val site = router
    get("/", () -> "Hello over https")
    mount("/", ops.routes())
  val table = site.compile().ok.get
  life.run(() -> certificates.serve(table)) match
    Ok(_) -> ()
    Err(e) ->
      eprintln(e.message)
      exit(1)
```

`onEvent` is given each `CertificateEvent`: `Obtained`, `PickedUp` (a certificate another instance
stored), `Failed` (with the client's `AcmeError`), `Damaged` and `StorageFailed`. `isTrouble` says
whether one is a problem. Unless given, `logEvent` writes them to the log, trouble as warnings. Neither
the status nor an event holds a private key.

## What it does not do

- DNS-01 challenges are not answered, so a wildcard name is refused as `WildcardName` before the
  authority is asked, and an IP address as `UnusableName`.
- A certificate is asked for each name alone, never one for several.
- Accounts that need an external binding, revocation, the choice of an alternate chain, ARI (the
  authority's own renewal window) and OCSP stapling are not there.
- The storage is not kept tidy of names it no longer has.
- `DirectoryStorage` locks are tested on macOS; on a network file system they are as good as the file
  system's own.
