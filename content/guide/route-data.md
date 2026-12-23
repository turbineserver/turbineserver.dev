---
title: Route data
summary: One data type gathering what a route reads, route parameters by name; and how handlers read the parameters of mount prefixes.
weight: 6
---

## Route parameters by name

Instead of positions, one data type can gather everything a route reads. A type that
`derives RouteData` reads each field marked `@Bound` from the route parameter of its own name, and
every other field as its type says: a query type from the query string, a headers type from the
headers, a body input from the body, another route data type through its own fields.

```avin
import dev.turbineserver.turbine.{Bound, put, Query, RouteData, router}

data Page(page: int = 1, size: int = 20) derives Query

data Rename(@Bound org: string, @Bound id: long, page: Page) derives RouteData

val renames = router
  put("/orgs/:org/users/:id", (r: Rename) -> s"${r.org} ${r.id} page ${r.page.page}")
```

`PUT /orgs/acme/users/3?page=2` answers `acme 3 page 2`. A field read by name may have any path
input type, `PathRest` for a `*name` parameter among them, or a type of your own that
[`derives PathParam`](/guide/typed-handlers/#parameter-types-of-your-own).

## Mount prefixes

Positions are counted in the full pattern a route is reached through, its mount and scope prefixes
included. **A handler taking no more path inputs than its own pattern binds reads its own
parameters**, first to last, wherever its router is mounted. One taking more reads the rest from its
prefixes: its path inputs line up with the last parameters of the full pattern, so a nested resource
takes its parent's parameter as its first input. A prefix's parameter is also reached by name,
through a route data field:

```avin
import dev.turbineserver.turbine.{get, mount}

val members = router
  get("/:id", (id: long) -> s"member $id")
  get("/:id/role", (org: string, id: long) -> s"member $id of $org")
  get("/:id/org", (m: Membership) -> s"${m.id} of ${m.org}")

data Membership(@Bound org: string, @Bound id: long) derives RouteData

val orgs = router
  mount("/orgs/:org/members", members)
  mount("/teams/:org/members", members)
```

`/orgs/acme/members/7` answers `member 7`, its handler reading only its own `id`.
`/orgs/acme/members/7/role` answers `member 7 of acme`: its handler takes one input more than
`/:id/role` binds, which reads the prefix's `org`. `/teams/acme/members/7/org` answers `7 of acme`,
reading `org` from the prefix by name. A route data field reads a parameter by its name; a
positional input reads whichever parameter stands at its place, whatever it is named.

Each place a router is mounted is checked on its own. Mounting `members` under `/people`, a prefix
binding nothing, is refused for two routes: `/:id/role` takes two inputs from a full pattern binding
one, and `/:id/org` reads `org` by name:

```text
the route GET `/people/:id/role` does not fit its handler: its full pattern binds 1 parameter and its handler takes 2 from the path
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
