---
title: Route data
summary: One data type gathering what a route reads, route parameters by name; and why positions ignore mount prefixes.
weight: 6
---

## Route parameters by name

Instead of positions, one data type can gather everything a route reads. A type that
`derives RouteData` reads each field marked `@Bound` from the route parameter of its own name, and
every other field as its type says: a query type from the query string, a body input from the
body, another route data type through its own fields.

```avin
import dev.turbineserver.turbine.{Bound, put, Query, RouteData, router}

data Page(page: int = 1, size: int = 20) derives Query

data Rename(@Bound org: string, @Bound id: long, page: Page) derives RouteData

val renames = router
  put("/orgs/:org/users/:id", (r: Rename) -> s"${r.org} ${r.id} page ${r.page.page}")
```

`PUT /orgs/acme/users/3?page=2` answers `acme 3 page 2`. A field read by name may have any path
input type, `PathRest` for a `*name` parameter among them.

## Mount prefixes

Positions count only the parameters of the route's own pattern, as written in the router that
declares it. **A parameter bound by the prefix a router is mounted under takes no position**; it is
reached by name, through a route data field. So a router means the same wherever it is mounted:

```avin
import dev.turbineserver.turbine.{get, mount}

val members = router
  get("/:id", (id: long) -> s"member $id")
  get("/:id/org", (m: Membership) -> s"${m.id} of ${m.org}")

data Membership(@Bound org: string, @Bound id: long) derives RouteData

val orgs = router
  mount("/orgs/:org/members", members)
  mount("/teams/:org/members", members)
```

`/orgs/acme/members/7` answers `member 7`: `id` is the first parameter of `members`' own pattern,
and `:org` is not counted. `/teams/acme/members/7/org` answers `7 of acme`, reading `org` from the
prefix by name.

Mounting `members` under a prefix that binds no `org` is refused, since its second route reads
`org` by name:

```text
the route GET `/people/:id/org` does not fit its handler: its handler reads the parameter `org`, which the route does not bind
```

## Checked before serving

`compile` checks every route data type against the route's full pattern, prefixes counted: a field
naming a parameter the route does not bind, a field read from the path without `@Bound`, and a
`@Bound` field that is not read from the path are each a `RouteError`.

```avin
data Loose(id: long) derives RouteData

val loose = router
  get("/loose/:id", (l: Loose) -> s"loose ${l.id}")
```

```text
the route GET `/loose/:id` does not fit its handler: the field `id` of `Loose` is read from the path but is not marked `@Bound`
```

`@Bound` is required so that a field's name is a promise: renaming a route parameter without
renaming the field is caught by `compile`, not by a request.
