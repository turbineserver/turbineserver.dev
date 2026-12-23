---
title: Configuration
summary: Reading a program's settings at startup with the config package, a typed settings value from a file and the environment, secrets kept out of every message, and every mistake reported at once.
weight: 16
---

A turbine program reads its settings when it starts and hands them to the server. The
[config](https://github.com/avin-lang/config) package, which is Avin's and not an add-on of turbine,
reads them from a HOCON file and the process's environment into a type the program describes, and
where anything is wrong it reports every problem together, each at the line or the variable it came
from. A program depends on it in its `avin.hocon`:

```hocon
dependencies {
  config { git = "github.com/avin-lang/config", version = "0.0.1" }
}
```

HOCON is read by a binding, so **building a program that uses config needs the `sysl` command** on
the machine, which Homebrew installs along with `avin`. The program built does not need it.

## A settings type

Settings are ordinary data types that end `derives FromConfig`. A field is a setting under its own name; a
field with a default may be left out, and a field whose type is a data type is a section:

```avin
import avin.net.http.Response
import avin.process.exit
import avin.time.{Duration, seconds}
import dev.avinlang.config
import dev.avinlang.config.{FromConfig, Invalid, Secret, Validate}
import dev.turbineserver.turbine.{get, lifecycle, router, Router}

data Database(url: string, password: Secret, poolSize: int = 10) derives FromConfig

impl Validate for Database
  validate() -> Vector[Invalid] = if poolSize < 1 then [
    Invalid("poolSize", "must be at least 1"),
  ] else []

data Settings(
    host: string = "0.0.0.0",
    port: int = 8080,
    database: Database,
    grace: Duration = seconds(10),
) derives FromConfig
```

A `Secret` is text that is never shown: it displays as `<secret>` in interpolation, in `println`, in the
derived display of the type holding it and in every problem, and `password.reveal` is its text, asked
for by name. A `Duration` is written with its unit, `30s`, `500ms` or `5 minutes`. Implementing
`Validate` checks a value once it is read, each refusal a problem placed where the setting was
written.

## Reading at startup

`config.load[Settings]("app.hocon", env = "APP")` reads the file and the variables that begin `APP_`.
It answers `Ok(settings)` or an `Err` holding every problem; the program prints that and stops, and
otherwise builds the server from what it read:

```avin
routes(settings: Settings) -> Router = router
  get("/", () -> Response.text(200, s"serving with ${settings.database}"))

main()
  config.load[Settings]("app.hocon", env = "APP") match
    Err(e) ->
      eprintln(e)
      exit(1)
    Ok(settings) ->
      val table = routes(settings).compile().ok.get
      val life = lifecycle([], grace = settings.grace)
      life.serve(table, settings.host, settings.port) match
        Ok(_) -> ()
        Err(e) ->
          eprintln(e.message)
          exit(1)
```

The routes take the settings they need as an argument, as they take a service, so a test builds the
router with settings of its own, and the host, port and drain grace of the server are the program's
settings. With this `app.hocon` and `APP_DATABASE_PASSWORD` set, the server listens on `0.0.0.0:8080`
and `/` answers `serving with Database(postgres://db/app, <secret>, 4)`:

```hocon
database {
  url = "postgres://db/app"
  poolSize = 4
}
```

## The environment

With `env = "APP"` a variable overrides the file, and the file overrides the default. A variable is
the prefix, `_`, and the setting's path in upper case, a camel-case name's words separated by `_`:

| Setting | Variable |
| --- | --- |
| `port` | `APP_PORT` |
| `grace` | `APP_GRACE` |
| `database.poolSize` | `APP_DATABASE_POOL_SIZE` |
| `database.password` | `APP_DATABASE_PASSWORD` |

A variable's text is read as the setting's type reads text, so `APP_PORT=9090` is the `int` 9090 and
`APP_GRACE=30s` is a duration, and a problem with one is placed at the variable: `APP_PORT: port: "x"
is not an integer`. A variable with the prefix that no setting has is a problem too, with the nearest
name suggested, because a typing slip in production is worse than one in a file.

A secret may be read from a file, as a container's secrets are mounted: `APP_DATABASE_PASSWORD_FILE`
names a file whose text, one trailing new line taken off, is `database.password`. Setting both
`APP_DATABASE_PASSWORD` and `APP_DATABASE_PASSWORD_FILE` is a problem. Without `env`, no variable
overrides anything, and `optional = true` reads a file that does not exist as an empty one, so a
container may be configured by variables alone.

## When the settings are wrong

Every problem is reported in one run, in the order of the settings, one a line, each at where the
setting was written, `file:line:column`, or at the name of the variable that set it. With this file:

```hocon
port = eighty
database {
  url = "postgres://db/app"
  poolsize = 4
}
grace = 30
```

and no variables, the program prints:

```text
app.hocon:1:8: port: "eighty" is not an integer
database.password: missing: set it in app.hocon or with APP_DATABASE_PASSWORD or APP_DATABASE_PASSWORD_FILE
app.hocon:4:3: database.poolsize: unknown setting; did you mean poolSize?
app.hocon:6:9: grace: "30" has no unit: write 30s, 30ms or 30 minutes
```

A key no setting has is a problem, with the nearest known one suggested, and a missing setting names
the file and the variables that would set it. No message shows a secret's text, not even one about
text that could not be read.

## Testing the settings

`config.parse[Settings](text, "app.hocon", "APP", variables)` is the same reading of text and a map of
variables given to it, with nothing read from the machine, so a test checks the file's examples, each
override and each problem without touching the environment or the disk. Its `readFile` argument
stands in for the file a `_FILE` variable names.
