---
title: static
summary: Files from a directory on a wildcard route, with types, caching validators, ranges and no way out.
weight: 7
---

A handler serving the files under a directory. Each file is sent with its content type, an `ETag`
and a `Last-Modified`, streamed from the disk so a large file never sits in memory whole;
conditional requests are answered `304` or `412`, a byte range `206`, and every path that would lead
out of the directory is refused.

```hocon
dependencies {
  static { git = "github.com/turbineserver/static", version = "0.0.7" }
}
```

Source: [github.com/turbineserver/static](https://github.com/turbineserver/static).

## Using it

`files(root)` is a `Handler` serving the directory `root`, routed by a pattern whose last segment is
a `*name` wildcard: the rest of the path that segment matches names the file.

```avin
import avin.net.http.Response
import dev.turbineserver.static.{files, FileServer}
import dev.turbineserver.turbine.{get, router}

val assets = FileServer("public", cacheControl = Some("public, max-age=3600"))

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  get("/assets/*file", files(assets))
  get("/*page", files("site"))

main()
  val table = app.compile().ok.get
  val server = table.serve("127.0.0.1", 8080).ok.get
  server.join()
```

`/assets/app.css` is `public/app.css`, sent with `Cache-Control: public, max-age=3600`; `/assets`
is redirected to `/assets/`, which is answered with `public/index.html`. Every other path is a file
under `site`: `/` is `site/index.html`, `/about/` is `site/about/index.html`. `/health` is answered by
its own route, since a literal pattern is more specific than a wildcard wherever it is declared.

The server is a handler on a route rather than a router to mount, so that the wildcard is written
where it is matched: the table lists it with its full pattern, it competes by
[specificity](/guide/patterns/) with the routes beside it, and the table answers `HEAD` by it and
another method `405` with `Allow: GET, HEAD`. It can stand anywhere a route can: in a `scope` with
its middleware, under a mount, or below a parameter (`/users/:id/files/*file`).

## The server

`files(root)` is `files(FileServer(root))`; `FileServer(...)` takes `root` and these options:

| Option | Default | Meaning |
|---|---|---|
| `index` | `Some("index.html")` | The file a directory is answered with; `None` for none. |
| `listing` | `false` | Whether a directory with no index is answered with an HTML listing of its entries. |
| `dotfiles` | `false` | Whether names beginning with `.` are served and listed. |
| `linksOutside` | `false` | Whether a link leading outside the root is followed. |
| `cacheControl` | `None` | A `Cache-Control` sent with each file and each `304`. |
| `types` | `MimeTypes.standard` | The content types of files, by extension. |
| `chunkBytes` | `65536` | How much of a file is read at a time as it is sent. |

`MimeTypes.standard` knows the types of the web's pages, styles, scripts, data, images, fonts, audio,
video and archives; `types.with("avin", "text/x-avin; charset=utf-8")` adds or replaces one.

## What it answers, and refuses

- A file: `200` with its type, length, `Accept-Ranges: bytes`, a weak `ETag` and `Last-Modified`.
- Conditional requests in RFC 9110's order, failing `412` or answered `304`.
- A `Range` of one byte range: `206` with `Content-Range`; one past the end `416`.
- A directory named without its final `/`: `301` to the path with it.
- A segment that is `.` or `..`, or holds a `/`, `\` or NUL, plain or escaped: `400`.
- A name beginning with `.`, unless `dotfiles`: `404`. A link out of the root, unless
  `linksOutside`, or a file that may not be read: `403`.

## Where it applies

The handler answers what its route matches. Middleware in the router or scope holding the route
covers its answers, its errors among them. A path no route matches is the table's `404`.

## Errors

Every error the handler answers is a turbine `StatusError` rendered by the [errors](/guide/errors/)
machinery: in the `errorFormat` of the router holding the route (a mounted router's own, else the one
it is mounted in), and in `plainErrors` where the request has no router, as when the handler is called
directly. The bodies are the format's; a `405` always carries `Allow: GET, HEAD` and a `416` its
`Content-Range`, whatever the format answers.

```avin
import dev.turbineserver.turbine.errorFormat

val formatted = router
  errorFormat((e, _) -> Response.text(e.status, s"error ${e.status}"))
  get("/assets/*file", files(assets))
```

Here a `POST /assets/app.css` is answered `405` with `error 405` and `Allow: GET, HEAD`.
