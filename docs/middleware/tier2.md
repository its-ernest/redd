# Tier 2: Skippers and timeouts

[Back to Middleware](../middleware.md) ·
[Previous: Tier 1: Request handling built-ins](tier1.md) ·
[Next: Tier 3: Security and limits built-ins](tier3.md)

These built-ins cover skipping middleware work and enforcing timeout policies.

## Skipping log records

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

## Erroring

`Skipper` never errors; it only controls whether `Logger` omits a record.
`Timeout` reports an over-budget request as a response: `App.serve` replaces it
with the configured `status` and `message` (defaults `408` and
`Request Timeout`). The handler cannot be interrupted while it is running, and
pure `App.handle`/`App.dispatch` calls do not apply the timeout, leaving
`pending_timeout` for tests or the server layer.

Previous: [Tier 1: Request handling built-ins](tier1.md).  
Next: [Tier 3: Security and limits built-ins](tier3.md).
