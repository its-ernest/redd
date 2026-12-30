# Getting Started

redd is an experimental HTTP framework for Blood. This guide shows how to
install it and run a small server.

## Install

```bash
blood add github.com/its-ernest/redd
```

## Create an app

```rust
namespace app

fn hello(req: redd.http.Request, mut res: redd.http.Response) {
    res.text("Hello, World!")
}

fn user(req: redd.http.Request, mut res: redd.http.Response) {
    res.text("user ${req.param("id") ?? "?"}")
}

pub fn main() needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { redd.errors.RouterError, redd.errors.ServerError } {
    let app = redd.App.new()

    app.get("/", hello)?
    app.get("/users/:id", user)?

    app.serve(redd.ServeConfig {
        address: "0.0.0.0:8080",
    })?
}
```

`redd.App.new()` creates an empty app. Routes are registered with `get`,
`post`, `put`, `patch`, `delete`, `head`, or `options`. Use `app.route` for
other methods.

Handlers receive a `redd.http.Request` and fill a `redd.http.Response`.
Stored handlers cannot capture locals or declare failures.

Route setup fails with `redd.errors.RouterError`. Serving fails with
`redd.errors.ServerError` and needs `std.sys.Net`, `std.sys.Poll`, and
`std.sys.Clock`.

`App.serve` binds an IPv4 TCP listener and serves HTTP/1.1 until the task scope
around the call is cancelled. The address must look like `127.0.0.1:8080`.

## Build a response

```rust
res.status(201)
res.set_header("X-Example", "yes")
res.text("created")
```

Other helpers:

- `res.text(body)` sets a plain text body and default `Content-Type`.
- `res.html(body)` sets an HTML body and `Content-Type`.
- `res.json(body)` sets a raw JSON body and `Content-Type`.
- `res.empty(code)` sets an empty body and status.
- `res.redirect(location, code)` sets a redirect status and `Location`.

## Read a request

- `req.method`, `req.path`, and `req.query` hold the parsed target.
- `req.params` holds captured route values.
- `req.param("id")` returns `Option<str>`.
- `req.param_or("id", "none")` returns a fallback when missing.
- `req.header("x-trace")` looks up a header case-insensitively.

## Run the example

```bash
blood run redd.examples.quickstart.main
```

Then request a few routes:

```bash
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/users/7
curl http://127.0.0.1:8080/files/a/b.txt
```

Unknown paths return `404 Not Found`. Known paths with the wrong method return
`405 Method Not Allowed` with an `Allow` header.

Next: [Routing](routing.md).
