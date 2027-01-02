# Middleware

- [Tier 1: Request handling built-ins](middleware/tier1.md)
- [Tier 2: Skippers and timeouts](middleware/tier2.md)
- [Tier 3: Security and limits built-ins](middleware/tier3.md)
- [Writing custom middleware](#writing-middleware)
- [Erroring](#erroring)
- [Testing middleware](#testing-middleware)

Middleware wraps route dispatch in an onion model. Register middleware with
`app.use(...)` or group middleware with `api.use(...)` inside a route group;
the first middleware added is the outermost layer.

```rust
let app = redd.App.new()

app.use(redd.middleware.Logger {})
app.use(redd.middleware.RequestID {})
app.use(redd.middleware.NoCache {})
app.get("/", hello)?
app.serve(redd.ServeConfig {
    address: "0.0.0.0:8080",
})?
```

For `Logger` → middleware A → middleware B → handler, the order is:

1. `Logger` enters
2. A enters
3. B enters
4. The route handler runs
5. B unwinds
6. A unwinds
7. `Logger` finishes and records the final status

`app.use(...)` accepts any `std.Storable` value implementing
`redd.middleware.Middleware`. Each call appends one middleware and does not
fail. `app.middleware_count()` returns the number registered.

Built-in middleware documentation:

- [Tier 1: Request handling built-ins](middleware/tier1.md) covers `Logger`,
  `RequestID`, and `NoCache`.
- [Tier 2: Skippers and timeouts](middleware/tier2.md) covers `Skipper` and
  `Timeout`.
- [Tier 3: Security and limits built-ins](middleware/tier3.md) covers `CORS`,
  `SecureHeaders`, and `BodyLimit`.

## Writing middleware

A middleware component is any `std.Storable` value that implements
`redd.middleware.Middleware`. Storable values are plain data such as numbers,
bools, strings, `Vec`s, structs, and enums; function-pointer fields are not
allowed. Configuration lives directly in the middleware's own fields. The only
required method is `handle`:

```rust
namespace app.auth

pub struct Auth {
    pub header: str = "X-Auth",
    pub token: str = "secret",
}

impl redd.middleware.Middleware for Auth {
    fn handle(auth: Auth, mut ctx: redd.middleware.Context, next: redd.middleware.Next) {
        let supplied = ctx.request.header(auth.header) ?? ""
        if supplied != auth.token {
            ctx.response.status(401)
            ctx.response.text("unauthorized")
            return
        }
        next.call(mut ctx)
    }
}
```

Use the value directly with `app.use(...)`:

```rust
app.use(app.auth.Auth { header: "X-Key", token: "s3cret" })
```

There is no required config struct, constructor, namespace layout, or extra
signature. A `.new(...)` function or config struct is optional: add one only
when it makes your middleware nicer to use.

The app boxes and owns the middleware value, so components can carry owned
fields such as strings and `Vec`s across requests. When an app is not passed to
`App.serve`, call `app.dispose()` once it is no longer needed to release boxed
middleware state; `App.serve` disposes middleware automatically before
returning.

`Context` exposes:

- `ctx.request`: the incoming `redd.http.Request`, which can be modified before
  routing.
- `ctx.response`: the response state shared between middleware layers. It starts
  as an empty `200` response. Middleware can set headers or fields before or
  after calling `next`.

Call `next.call(mut ctx)` to continue through the remaining middleware to the
matched route handler, including its `404` or `405` handling. The handler
receives a separate `redd.Context` containing the request and a cloned baseline
of `ctx.response`; its returned `redd.Response` becomes `ctx.response` for
outer middleware. This preserves headers, logs, and timeout policy set by
middleware. Code before the call runs on the way in; code after it runs on the
way out and sees the final response.

Return without calling `next` to short-circuit inner layers and the handler:

```rust
struct Deny {}

impl redd.middleware.Middleware for Deny {
    fn handle(_middleware: Deny, mut ctx: redd.middleware.Context, _next: redd.middleware.Next) {
        ctx.response.status(403)
        ctx.response.text("denied")
    }
}

app.use(Deny {})
```

## Group middleware

Inside `app.group(...)`, call `api.use(...)` to register middleware for that
group. It accepts the same `std.Storable` values implementing
`redd.middleware.Middleware` as `app.use(...)`:

```rust
app.use(redd.middleware.Logger {})
app.group("/api") { mut api =>
    api.use(Auth {})
    api.use(redd.middleware.NoCache {})
    api.get("/users/:id", user)
}?
```

Group middleware wraps only handlers registered in that group. App-level
middleware is always outermost, then outer group middleware, then nested group
middleware, then the route handler:

```text
Logger -> api group middleware -> /v1 group middleware -> handler
```

For a nested group, outer group middleware wraps inner group middleware, and
group middleware never runs for routes outside that group or for unmatched
`404`/`405` responses. All middleware registered with `api.use(...)` applies to
every route in the group, including routes registered before the `use` call and
routes in nested groups. Group middleware receives the matched route parameters
on `ctx.request.params`, can short-circuit without calling `next`, and unwinds
through app-level middleware the same way as `app.use(...)` middleware.

Group middleware values are boxed and owned by the app. When an app is not
passed to `App.serve`, call `app.dispose()` once it is no longer needed to
release both app-level and group middleware state; `App.serve` disposes both
automatically. If group setup fails, any middleware registered in that group is
released before the error is returned.

## Erroring

Middleware `handle` methods have no `fails` clause. To reject a request,
middleware sets the status and body on `ctx.response` and returns without
calling `next.call(mut ctx)`, which short-circuits inner middleware and the
route handler. The resulting response still unwinds through outer middleware,
so outer `Logger` records its final status and level.

See [Errors](errors.md) for the framework's typed failure enums.

Built-in rejections are HTTP responses rather than Blood failures:

- `BodyLimit` returns `413` for an oversized `Content-Length` and `400` for a
  malformed or overflowing value.
- `Timeout` returns its configured status (default `408`) after `App.serve`
  detects an over-budget response.
- `CORS` answers disallowed preflights with `204` and no
  `Access-Control-Allow-*` headers instead of returning an error status.
- `Logger`, `RequestID`, `NoCache`, and `SecureHeaders` never reject requests.

## Testing middleware

Pure dispatch returns the response without writing logs. Inspect queued
records with `res.pending_logs`, or use a captured stdout layer when testing
`emit_logs`:

```rust
provide { std.sys.Stdio.Capture } {
    let written = redd.middleware.emit_logs(logs, started_ns, finished_ns)
    assert written
    let output = std.sys.Stdio.Capture.stdout_text()?
}
```

Previous: [Routing](routing.md).  
Next: [Tier 1: Request handling built-ins](middleware/tier1.md).
