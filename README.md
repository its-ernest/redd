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

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError, redd.errors.RouterError } {
    let app = redd.App.new()

    app.get("/", hello)?
    app.get("/users/:id", user)?

    let res = app.dispatch(redd.http.Method.Get, "/users/7")
    std.sys.Stdio.write_out("${res.status} ${res.body}\n")?
}
```

Routes support static paths, `:param` captures, and a trailing `*wildcard`.
Handlers use `fn(req: redd.http.Request, mut res: redd.http.Response)` and
fill `res` with `text`, `html`, `json`, `status`, `header`, `redirect`, or `empty`.
The router answers unmatched paths with `404` and wrong methods with `405` plus
an `Allow` header. A live `listen` transport is not wired yet.

Run the complete dispatch example from the repository root:

```bash
blood run redd.examples.quickstart.main
```

## Docs

* Getting started: `docs/getting-started.md`
* Routing: `docs/routing.md`
* Middleware: `docs/middleware.md`
* Request and response: `docs/http.md`
* Concurrency: `docs/concurrency.md`

## More Details

* Native Blood APIs and ownership semantics.
* Safe request and response lifecycle management.
* Composable middleware and routing.
* Efficient resource and buffer reuse.
* Structured concurrency and predictable cleanup.

**FAST. SAFE. EFFORTLESS.**