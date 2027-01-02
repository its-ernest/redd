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

fn hello(ctx: redd.Context) -> redd.Response {
    ctx.text("Hello, World!")
}

fn home(ctx: redd.Context) -> redd.Response {
    ctx.html("views/index.html")
}

pub fn main() needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Stdio, std.sys.Fs } fails { redd.errors.RouterError, redd.errors.ServerError, redd.errors.RenderError } {
    let app = redd.App.new()

    app.load_html("views/index.html")?
    app.get("/", hello)?
    app.get("/home", home)?

    app.serve(redd.ServeConfig {
        address: "0.0.0.0:8080",
    })?
}
```

`redd.App.new()` creates an empty app. Routes are registered with `get`,
`post`, `put`, `patch`, `delete`, `head`, or `options`. Use `app.route` for
other methods.

Handlers have the shape `fn(ctx: redd.Context) -> redd.Response`. The context
carries the incoming `redd.http.Request` on `ctx.request` and returns a
`redd.Response`. Blood v0.0.26 cannot store function pointers that declare
`fails`, so stored handlers are infallible; see
[Handler failures](errors.md#handler-failures) for a wrapper pattern around
failing helpers.

Route setup fails with `redd.errors.RouterError`. HTML loading fails with
`redd.errors.RenderError` and needs `std.sys.Fs`. Serving fails with
`redd.errors.ServerError` and needs `std.sys.Net`, `std.sys.Poll`,
`std.sys.Clock`, and `std.sys.Stdio`. See [Errors](errors.md) for every
framework failure type.

`App.serve` binds an IPv4 TCP listener, prints the startup description, and
serves HTTP/1.1 until the task scope around the call is cancelled. The address
must look like `127.0.0.1:8080`.

`description` is optional and defaults to empty, which prints
`Listening on http://<address>`. You can also pass a custom message, version
line, or multiline ASCII banner. A trailing newline is added when missing.

## Build a response

```rust
fn created(ctx: redd.Context) -> redd.Response {
    ctx.status(201)
        .set_header("X-Example", "yes")
        .text("created")
}
```

`ctx.status(code)` and `ctx.set_header(name, value)` return a new context with
the middleware-seeded baseline response updated, so they can be chained before
one of the terminal helpers:

- `ctx.text(body)` sets a plain text body and default `Content-Type`.
- `ctx.html(path)` renders a loaded HTML file and sets `Content-Type`.
- `ctx.json(body)` sets a raw JSON body and `Content-Type`.
- `ctx.empty(code)` sets an empty body and status.
- `ctx.redirect(location, code)` sets a redirect status and `Location`.

Each terminal helper returns a `redd.Response`. `ctx.response` holds the
baseline response created by outer middleware, including queued logs and
timeout policy; the helpers clone and update it so middleware state survives.

Handlers cannot read files themselves, so load HTML files during setup:

```rust
app.load_html("views/index.html")?
app.load_html_dir("views")?
```

`app.load_html(path)` reads one file. `app.load_html_dir(root)` loads every
`.html` and `.htm` file below `root`. Then `ctx.html("views/index.html")`
responds with the cached content. A path that was not loaded returns
`500`.

## Read a request

- `ctx.request.method`, `ctx.request.path`, and `ctx.request.query` hold the
  parsed target.
- `ctx.request.params` holds captured route values.
- `ctx.param("id")` or `ctx.request.param("id")` returns `Option<str>`.
- `ctx.request.param_or("id", "none")` returns a fallback when missing.
- `ctx.header("x-trace")` or `ctx.request.header("x-trace")` looks up a header
  case-insensitively.

## Run the example

```bash
blood run redd._examples.quickstart.main
```

Then request a few routes:

```bash
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/users/7
curl http://127.0.0.1:8080/files/a/b.txt
curl http://127.0.0.1:8080/page
```

Unknown paths return `404 Not Found`. Known paths with the wrong method return
`405 Method Not Allowed` with an `Allow` header.

## Middleware

Add middleware with `app.use(...)`; earlier middleware wraps later middleware.
Built-ins include `Logger`, `RequestID`, `NoCache`, `Timeout`, `CORS`,
`SecureHeaders`, and `BodyLimit`:

```rust
app.use(redd.middleware.Logger {})
app.use(redd.middleware.RequestID {})
app.use(redd.middleware.NoCache {})
```

Custom middleware is any `std.Storable` value implementing
`redd.middleware.Middleware`; pass an instance directly to `app.use(...)`.
Configuration lives in its own fields, and no constructor or config struct is
required. `Logger` accepts a `skipper` implementing `redd.middleware.Skipper`.
See [Middleware](middleware.md) for built-in configuration and writing custom
middleware.

## Grouped routes

Group related routes under a shared prefix with `app.group(prefix) { mut group => ... }?`:

```rust
app.group("/api") { mut api =>
    api.use(Auth {})
    api.get("/users/:id", user)
    api.post("/users", create_user)
}?
```

Group route helpers do not fail individually; invalid patterns, duplicates, and
conflicts are reported by `app.group(...)?`. Group middleware added with
`api.use(...)` wraps only routes in that group. See [Routing](routing.md#grouped-routes)
and [Middleware](middleware.md#group-middleware).

Next: [Routing](routing.md).
