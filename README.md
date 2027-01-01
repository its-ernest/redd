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

fn hello(req: redd.http.Request, mut res: redd.http.Response) {
    res.text("Hello, World!")
}

fn user(req: redd.http.Request, mut res: redd.http.Response) {
    res.text("user ${req.param("id") ?? "?"}")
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
Handlers use `fn(req: redd.http.Request, mut res: redd.http.Response)` and
fill `res` with `text`, `html`, `json`, `status`, `header`, `redirect`, or `empty`.
`res.html(path)` renders an HTML file loaded during setup with
`app.load_html(path)` or `app.load_html_dir(root)`. The router answers unmatched
paths with `404` and wrong methods with `405` plus an `Allow` header.

Middleware uses an onion model with a single `app.use(...)` call accepting any
`std.Storable` value implementing `redd.middleware.Middleware`. Built-ins include
`Logger` (with optional `Skipper` support), `RequestID`, `NoCache`, `Timeout`,
`CORS`, `SecureHeaders`, and `BodyLimit`; `Logger` queues request logs that
`App.serve` writes to stdout. Custom middleware configuration lives in its own
fields; no `.new()` constructor or config struct is required.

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
* Request and response: `docs/http.md`
* Concurrency: `docs/concurrency.md`

## More Details

* Native Blood APIs and ownership semantics.
* Safe request and response lifecycle management.
* Composable middleware and routing.
* Efficient resource and buffer reuse.
* Structured concurrency and predictable cleanup.

**FAST. SAFE. EFFORTLESS.**