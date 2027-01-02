# Request, Context, and Response

redd keeps `redd.http.Request` and `redd.Response` as separate types. Route
handlers receive a `redd.Context` that coordinates the incoming request with
the middleware-seeded response.

## Request

`redd.http.Request` holds the parsed request:

- `method: redd.http.Method`
- `path: str`
- `query: str`
- `headers: Vec<redd.http.Header>`
- `params: Vec<redd.http.Param>`

Helpers:

- `request.param(name)` returns `Option<str>` for a captured route parameter.
- `request.param_or(name, fallback)` returns `fallback` when missing.
- `request.header(name)` looks up a request header case-insensitively.
- `request.set_header(name, value)` sets or replaces a request header.

## Context

A route handler has the shape `fn(ctx: redd.Context) -> redd.Response`.
`redd.Context` exposes:

- `ctx.request`: the incoming `redd.http.Request` with matched route parameters.
- `ctx.response`: a baseline `redd.Response` cloned from outer middleware state.

Request helpers:

- `ctx.param(name)` returns `Option<str>`.
- `ctx.header(name)` looks up a request header case-insensitively.

Chainable response builders:

- `ctx.status(code)` returns a context with the baseline status changed.
- `ctx.set_header(name, value)` returns a context with a response header set.

Terminal response helpers:

- `ctx.text(body)` sets a plain text body and default `Content-Type`.
- `ctx.html(path)` renders a page loaded into the app HTML cache.
- `ctx.json(body)` sets a raw JSON body and `Content-Type`.
- `ctx.empty(code)` sets an empty body and status.
- `ctx.redirect(location, code)` sets the status, `Location`, and empty body.

Each terminal helper clones `ctx.response` before applying its change, so
headers, queued log records, and timeout policy recorded by middleware are
preserved.

```rust
fn created(ctx: redd.Context) -> redd.Response {
    ctx.status(201)
        .set_header("X-Example", "yes")
        .text("created")
}
```

## Response

`redd.Response` is returned by handlers and middleware dispatch. It has public
fields `status`, `headers`, `body`, `pending_html`, `pending_logs`, and
`pending_timeout`, plus these mutating methods:

- `response.status(code)`
- `response.text(body)`
- `response.html(path)`
- `response.json(body)`
- `response.empty(code)`
- `response.redirect(location, code)`
- `response.set_header(name, value)`
- `response.header(name)` (read-only lookup returning `Option<str>`)

`redd.Response.new()` creates an empty `200` response. These methods mutate a
local response in place; inside a handler, prefer the `ctx` helpers above for
chainable construction.

## Handler failures

Stored handlers in Blood v0.0.26 cannot declare `fails`. Keep failing logic in
a helper and catch it in an infallible wrapper handler; see
[Errors](errors.md#handler-failures).

Previous: [Routing](routing.md).  
Next: [Middleware](middleware.md).
