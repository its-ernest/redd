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
- `skipper: .None`

### Skipping log records

`redd.middleware.Skipper` decides whether a middleware should skip work for a
request. Implement `should_skip(ctx)` and pass the value in `Logger.skipper`:

```rust
struct HealthCheckSkipper {}

impl redd.middleware.Skipper for HealthCheckSkipper {
    fn should_skip(ctx: redd.middleware.Context) -> bool {
        ctx.request.path == "/health"
    }
}

app.use(redd.middleware.Logger {
    skipper: Option.Some(HealthCheckSkipper {}),
})
```

Skipped requests still run through the rest of the stack and the route
handler; `Logger` only omits the log record. The `Option.Some(...)` spelling
lets Blood infer the skipper type. The leading-dot form works when the generic
type is written explicitly:

```rust
app.use(redd.middleware.Logger<HealthCheckSkipper> {
    skipper: .Some(HealthCheckSkipper {}),
})
```

`Logger {}` uses `NoSkipper`, which never skips. The same `Skipper` trait can
be used by custom middleware components.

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

## Built-in RequestID

`redd.middleware.RequestID` preserves an incoming request ID or derives a
deterministic one, exposes it to handlers on the request, and echoes it on the
response:

```rust
app.use(redd.middleware.RequestID {})
```

Defaults are `header: "X-Request-ID"` and `prefix: "redd-"`. A non-empty
incoming header is kept as-is. A missing or empty header is derived from the
request method, path, and query as a 16-character FNV-1a hex suffix after
`prefix`.

## Built-in NoCache

`redd.middleware.NoCache` adds cache-prevention headers after inner dispatch:

```rust
app.use(redd.middleware.NoCache {})
```

Defaults are:

- `cache_control: "no-store, no-cache, must-revalidate, max-age=0"` on
  `Cache-Control`
- `pragma: "no-cache"` on `Pragma`
- `expires: "0"` on `Expires`

## Built-in Timeout

`redd.middleware.Timeout` records a timeout policy on the response:

```rust
app.use(redd.middleware.Timeout {
    after_ms: 5_000,
    status: 408,
    message: "Request Timeout",
})
```

Defaults are `after_ms: 30_000`, `status: 408`, and
`message: "Request Timeout"`. Dispatch is synchronous, so `App.serve` checks
the elapsed time with `std.sys.Clock` after the handler returns and replaces an
over-budget response with the configured status and message; the running
handler itself cannot be interrupted. Queued log records are preserved and
updated to the timeout status. `App.handle` and `App.dispatch` are pure and
leave the policy on `response.pending_timeout`; tests can apply it with
`redd.middleware.enforce_timeout(response, elapsed_ns)`.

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
