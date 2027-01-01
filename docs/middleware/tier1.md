# Tier 1: Request handling built-ins

[Back to Middleware](../middleware.md) ·
[Next: Tier 2: Skippers and timeouts](tier2.md)

These built-ins cover everyday request handling: logging, request IDs, and
cache prevention.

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
- `skipper: .None` — see [Tier 2](tier2.md#skipping-log-records)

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

## Erroring

`Logger`, `RequestID`, and `NoCache` never reject requests and never
short-circuit the stack. They run around inner dispatch and continue routing,
including router `404` and `405` responses. `Logger` records those responses at
`.Warn` because they are `4xx` statuses.

Previous: [Middleware](../middleware.md).  
Next: [Tier 2: Skippers and timeouts](tier2.md).
