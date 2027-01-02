# redd

A fast, safe, and effortless HTTP framework for Blood.

> Status: **Experimental**. Public APIs and architecture is being still shaped

## Showcase

<!-- screenshots, examples or benchmarks -->

## Installation

```bash
blood add github.com/its-ernest/redd
```

## Quickstart

<!--MD Viewers not familiar with blood yet-->

```rust
namespace app

fn hello(ctx: redd.Context) -> redd.Response {
    ctx.text("Hello, World!")
}

fn user(ctx: redd.Context) -> redd.Response {
    ctx.text("user ${ctx.request.param("id") ?? "?"}")
}

pub fn main() 
    needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Stdio } 
    fails { redd.errors.RouterError, redd.errors.ServerError } {
    let app = redd.App.new()

    app.use(redd.middleware.Logger {})
    app.get("/", hello)?
    app.get("/users/:id", user)?

    app.serve(redd.ServeConfig {
        address: "0.0.0.0:8080",
    })?
}
```

Routes support static paths, `:param` captures, and a trailing `*wildcard`.
Group routes under a shared prefix and group middleware with
`app.group("/api") { mut api => api.use(...); api.get(...) }?`. Handlers use
`fn(ctx: redd.Context) -> redd.Response`. `ctx.request` is the
incoming `redd.http.Request`; `ctx.text`, `ctx.html`, `ctx.json`, `ctx.empty`,
and `ctx.redirect` return a `redd.Response` seeded from middleware state.
`ctx.status(code)` and `ctx.set_header(name, value)` return a context that can
be chained into a terminal helper, as in `ctx.status(201).text("created")`.
`ctx.html(path)` renders an HTML file loaded during setup with
`app.load_html(path)` or `app.load_html_dir(root)`. The router answers unmatched
paths with `404` and wrong methods with `405` plus an `Allow` header.

Blood v0.0.26 cannot store function pointers that declare `fails`, so stored
handlers are infallible. Put failing logic in a helper with a `fails` clause and
catch it in a small wrapper handler; see [Errors](docs/errors.md).

Middleware uses an onion model with `app.use(...)` for all routes and
`api.use(...)` for a route group, accepting any `std.Storable` value implementing
`redd.middleware.Middleware`. Built-ins include `Logger` (with optional `Skipper`
support), `RequestID`, `NoCache`, `Timeout`, `CORS`, `SecureHeaders`, and
`BodyLimit`; `Logger` queues request logs that `App.serve` writes to stdout.
Custom middleware configuration lives in its own fields; no `.new()`
constructor or config struct is required.

Run the complete server example from the repository root, then try it:

```bash
blood run redd._examples.quickstart.main
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/users/7
```

## Docs

* Getting started: [`docs/getting-started.md`](docs/getting-started.md)
* Routing: [`docs/routing.md`](docs/routing.md)
* Middleware: [`docs/middleware.md`](docs/middleware.md)
* Errors: [`docs/errors.md`](docs/errors.md)
* Request, context, and response: [`docs/http.md`](docs/http.md)
* Concurrency: `docs/concurrency.md`

## More Details

* Native Blood APIs and ownership semantics.
* Safe request and response lifecycle management.
* Composable middleware and routing.
* Efficient resource and buffer reuse.
* Structured concurrency and predictable cleanup.

**FAST. SAFE. EFFORTLESS.**