# Middleware

Middleware wraps route dispatch in an onion model. Register middleware with
`app.use(...)`; the first middleware added is the outermost layer.

```rust
let app = redd.App.new()

app.use(redd.middleware.Logger.new())
app.get("/", hello)?
app.serve(redd.ServeConfig {
    address: "0.0.0.0:8080",
})?
```

For `Logger` → custom A → custom B → handler, the order is:

1. `Logger` enters
2. A enters
3. B enters
4. The route handler runs
5. B unwinds
6. A unwinds
7. `Logger` finishes and records the final status

Each `app.use` call appends one middleware and does not fail.
`app.middleware_count()` returns the number registered.

## Built-in Logger

`redd.middleware.Logger` is the built-in request logger. Every built-in
middleware follows the `.new()` + config struct pattern with defaults, so
`Logger.new()` works without arguments and config fields can be overridden:

```rust
app.use(redd.middleware.Logger.new(redd.middleware.LoggerConfig {
    format: .JSON,
    level: .Info,
    color: false,
}))
```

`LoggerConfig` defaults are:

- `format: .Text`
- `level: .Info`
- `color: false`

`LoggerFormat` has `.Text` and `.JSON`. `LoggerLevel` has `.Debug`, `.Info`,
`.Warn`, and `.Error`. `LoggerLevel.for_status(status)` maps each response
status to a severity:

- Status below `400`: `.Info`
- Status `400..499`: `.Warn`
- Status `500` or above: `.Error`

`LoggerConfig.level` is the minimum severity that gets logged, ordered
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

## Custom middleware

Custom middleware is a pure function pointer with this shape:

```rust
fn trace(mut ctx: redd.middleware.Context, next: redd.middleware.Next) {
    ctx.response.set_header("X-Trace", "on")
    next.call(mut ctx)
    ctx.response.set_header("X-Done", "yes")
}

app.use(redd.middleware.Custom.new(trace))
```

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
fn deny(mut ctx: redd.middleware.Context, _next: redd.middleware.Next) {
    ctx.response.status(403)
    ctx.response.text("denied")
}

app.use(redd.middleware.Custom.new(deny))
```

Custom middleware functions cannot capture locals, declare failures, or use
ambient services. Use them for pure request/response transforms such as header
injection, request rewriting, response post-processing, and short-circuit
responses.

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
