# Middleware

Middleware wraps route dispatch in an onion model. Register middleware with
`app.use(...)`; the first middleware added is the outermost layer.

```rust
let app = redd.App.new()

app.use(redd.middleware.Logger {})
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

## Built-in Logger

`redd.middleware.Logger` is the built-in request logger. Configure it directly
through its fields:

```rust
app.use(redd.middleware.Logger {
    format: .JSON,
    level: .Info,
    color: false,
})
```

`Logger` field defaults are:

- `format: .Text`
- `level: .Info`
- `color: false`

`LoggerFormat` has `.Text` and `.JSON`. `LoggerLevel` has `.Debug`, `.Info`,
`.Warn`, and `.Error`. `LoggerLevel.for_status(status)` maps each response
status to a severity:

- Status below `400`: `.Info`
- Status `400..499`: `.Warn`
- Status `500` or above: `.Error`

`Logger.level` is the minimum severity that gets logged, ordered
`.Debug` < `.Info` < `.Warn` < `.Error`. With the default `.Info`, successful
requests are logged, and with `.Warn`, only `4xx` and `5xx` responses are
logged.

Text output uses one line per request:

```text
[INFO] GET / 200 42us
```

With `color: true`, the level label is wrapped in ANSI color codes:
`.Debug` cyan, `.Info` green, `.Warn` yellow, and `.Error` red. JSON output
ignores `color` and uses one object per line:

```json
{"level":"info","method":"GET","target":"/","status":200,"duration_us":42}
```

`target` includes the query string when the request had one, such as
`/users/7?tab=posts`. `duration_us` is the elapsed serving time in microseconds.

Logger dispatch is pure: it queues records on `Response.pending_logs` and does
not write during `app.handle` or `app.dispatch`. `App.serve` measures request
time with `std.sys.Clock` and writes the queued records to stdout after the
response is written. Log write failures are ignored so serving continues.
Tests can inspect `response.pending_logs` directly after dispatch, or call
`redd.middleware.emit_logs(...)` inside a `std.sys.Stdio.Capture` block.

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
- `ctx.response`: the response being built. Middleware enters with an empty
  `200` response, and the handler writes into it.

Call `next.call(mut ctx)` to continue through the remaining middleware to the
matched route handler, including its `404` or `405` handling. Code before the
call runs on the way in; code after it runs on the way out and sees the result.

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
