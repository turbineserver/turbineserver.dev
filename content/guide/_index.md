---
title: Guide
summary: Routers, patterns, mounting, middleware, typed handlers, serving, the lifecycle and testing, in the order they build on each other.
weight: 2
---

A turbine application is made of three things, each a plain value:

- a **router**, an immutable tree of routes, the middleware covering them, and other routers
  mounted under prefixes;
- the **route table** that `compile()` makes of the tree, checked whole before it answers anything;
- the table's **`serve`**, which serves it with Avin's HTTP engine, calling the table's `handle` for
  each request.

```text
router … → compile() → RouteTable → serve
```

Everything a request meets on the way is decided when the table is compiled: which route answers
which path, which middleware covers it, and what each typed handler reads. So the questions that
other frameworks answer at request time, in declaration order, turbine answers once, up front, and
refuses a tree whose answers would be ambiguous.

The pages follow that path. [Routers](/guide/routers/) declares routes;
[patterns and specificity](/guide/patterns/) says which one answers a request;
[mounting and scopes](/guide/mounting/) composes routers; [middleware](/guide/middleware/) wraps
them; [typed handlers](/guide/typed-handlers/), [route data](/guide/route-data/) and
[replies and errors](/guide/replies/) say what a handler reads and answers, and
[errors](/guide/errors/) how every error is rendered;
[streamed request bodies](/guide/streaming/) read a large body as it arrives;
[behind a reverse proxy](/guide/proxy/), [compiling and serving](/guide/serving/) and
[the application lifecycle](/guide/lifecycle/) put it in production,
[an app backed by TernDB](/guide/terndb/) puts a database pool in that lifecycle, and
[testing](/guide/testing/) asks the table for responses without one.
[Describing routes](/guide/describing/) has a router say what its routes are, for documentation and
other programs. [Serving on the internet](/guide/edge/) puts the pieces and the add-ons together in
one program serving a site with nothing in front of it.

The examples on each page build on those above them, each showing only the imports it adds, and
every one of them is compiled and checked by this site's tests.
