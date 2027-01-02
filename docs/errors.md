# Errors

redd exposes framework failures through typed Blood failure enums under
`redd.errors`. Functions declare exactly which failure types they can produce,
so use `?` to propagate, `??` for a fallback, or `try`/`catch` to handle them.

Every category type has:

- `.category()` returning `redd.errors.Category`.
- `.status_code()` returning the suggested HTTP response status.
- `ServerError` and `ClientError` additionally have `.is_retryable()`.

## Umbrella Error

`redd.errors.Error` wraps any category when a boundary needs one common type:

```rust
pub enum Error {
    Http(HttpError),
    Server(ServerError),
    Client(ClientError),
    Router(RouterError),
    Middleware(MiddlewareError),
    Body(BodyError),
    Render(RenderError),
    Config(ConfigError),
}
```

`Error.category()` and `Error.status_code()` delegate to the wrapped type.
`Error.is_retryable()` delegates for `Server` and `Client` errors and returns
`false` for all other categories.

`redd.errors.Category` has: `Http`, `Server`, `Client`, `Router`, `Middleware`,
`Body`, `Render`, and `Config`.

## HttpError

Wire-level HTTP protocol and semantic violations:

| Variant | Status |
| --- | --- |
| `InvalidMethod { value }` | 400 |
| `InvalidVersion { value }` | 400 |
| `UnsupportedVersion { version }` | 505 |
| `InvalidStatus { code }` | 500 |
| `InvalidTarget { value }` | 400 |
| `InvalidHeaderName { name }` | 400 |
| `InvalidHeaderValue { name }` | 400 |
| `MissingHeader { name }` | 400 |
| `DuplicateHeader { name }` | 400 |
| `ConflictingFraming { detail }` | 400 |
| `UnsupportedTransferEncoding { coding }` | 501 |
| `UnsupportedContentEncoding { coding }` | 415 |
| `HeaderTooLarge { bytes, limit }` | 431 |
| `TooManyHeaders { count, limit }` | 431 |
| `InvalidUpgrade { detail }` | 400 |
| `ExpectationFailed { value }` | 417 |

## ServerError

Server setup, lifecycle, and connection failures. Retryable variants:
`AcceptFailed`, `ConnectionFailed`, `ConnectionTimeout`, and `Overloaded`.

| Variant | Status |
| --- | --- |
| `InvalidAddress { address }` | 500 |
| `BindFailed { address }` | 500 |
| `OutputFailed { detail }` | 500 |
| `AcceptFailed { detail }` | 503 |
| `ConnectionFailed { detail }` | 503 |
| `ConnectionClosed` | 503 |
| `ConnectionTimeout { after_ms }` | 504 |
| `Overloaded { active, limit }` | 503 |
| `GracefulShutdown` | 503 |
| `WorkerFailed { detail }` | 500 |
| `TlsFailed { detail }` | 500 |
| `UnsupportedFeature { feature }` | 501 |

## ClientError

Outbound request and upstream failures. Retryable variants: `ConnectFailed`,
`ConnectionClosed`, `Timeout`, and `PoolExhausted`.

| Variant | Status |
| --- | --- |
| `UnsupportedScheme { scheme }` | 400 |
| `InvalidUrl { url }` | 400 |
| `ConnectFailed { detail }` | 502 |
| `ConnectionClosed` | 502 |
| `Timeout { after_ms }` | 504 |
| `TlsFailed { detail }` | 502 |
| `TooManyRedirects { limit }` | 502 |
| `RedirectLoop { url }` | 502 |
| `ProtocolError { detail }` | 502 |
| `PoolExhausted { limit }` | 503 |
| `Cancelled` | 503 |

## RouterError

Route registration, matching, and parameter lookup failures:

| Variant | Status |
| --- | --- |
| `EmptyPattern` | 500 |
| `InvalidPattern { pattern, reason }` | 500 |
| `DuplicateRoute { method, path }` | 500 |
| `ConflictingRoute { method, path, existing }` | 500 |
| `RouteNotFound { method, path }` | 404 |
| `MethodNotAllowed { method, path, allowed }` | 405 |
| `InvalidParam { name, value }` | 400 |
| `MissingParam { name }` | 400 |
| `TooManyRoutes { limit }` | 500 |

## MiddlewareError

Middleware registration and execution failures. Middleware `handle` methods
have no `fails` clause; built-in rejections are HTTP responses documented in
[Middleware](middleware.md#erroring).

| Variant | Status |
| --- | --- |
| `Unknown { name }` | 500 |
| `Duplicate { name }` | 500 |
| `Cycle { detail }` | 500 |
| `MissingDependency { middleware, needs }` | 500 |
| `Aborted { reason }` | 503 |
| `Rejected { reason }` | 403 |
| `Timeout { name, after_ms }` | 504 |
| `Failed { name, detail }` | 500 |

## BodyError

Request and response body framing, limits, and codec failures:

| Variant | Status |
| --- | --- |
| `TooLarge { bytes, limit }` | 413 |
| `UnexpectedEof { expected, actual }` | 400 |
| `InvalidChunk { detail }` | 400 |
| `InvalidContentLength { value }` | 400 |
| `LengthMismatch { declared, actual }` | 400 |
| `UnsupportedContentType { value }` | 415 |
| `UnsupportedEncoding { value }` | 415 |
| `DecodeFailed { detail }` | 400 |
| `EncodeFailed { detail }` | 500 |
| `TrailingData { bytes }` | 400 |
| `AlreadyConsumed` | 500 |

## RenderError

HTML loading and page-cache failures:

| Variant | Status |
| --- | --- |
| `ReadFailed { path }` | 500 |
| `WalkFailed { path }` | 500 |
| `PageNotFound { path }` | 404 |

## ConfigError

Invalid server, router, client, or middleware configuration:

| Variant | Status |
| --- | --- |
| `Missing { name }` | 500 |
| `InvalidValue { name, value }` | 500 |
| `InvalidAddress { value }` | 500 |
| `InvalidLimit { name, value }` | 500 |
| `UnknownOption { name }` | 500 |
| `Conflicting { a, b }` | 500 |
| `InvalidTls { detail }` | 500 |

## Handler failures

Blood v0.0.26 cannot store function pointers that declare `fails`, so route
handlers registered with `App.get`, `App.post`, and the other route helpers are
infallible: `fn(ctx: redd.Context) -> redd.Response`. Put failing work in a
helper that declares its failures, then catch them in a small infallible
wrapper handler:

```rust
fn find_user(ctx: redd.Context) -> redd.Response fails { redd.errors.HttpError } {
    let id = ctx.param("id") ?? ""
    if id.is_empty() {
        fail redd.errors.HttpError.InvalidTarget { value: ctx.request.path.clone() }
    }
    ctx.text("user $id")
}

fn find_user_handler(ctx: redd.Context) -> redd.Response {
    find_user(ctx) catch {
        redd.errors.HttpError.InvalidTarget { .. } => ctx.status(400).text("invalid user"),
        _ => ctx.status(500).text("request failed"),
    }
}

app.get("/users/:id", find_user_handler)?
```

The wrapper can map failures to statuses with `.status_code()` or any other
response policy. This keeps route registration type-safe without requiring
support for storing failing function pointers.

## Using errors

```rust
fn parse_status(code: u16) -> u16 fails { redd.errors.HttpError } {
    if code < 100 || code > 599 {
        fail redd.errors.HttpError.InvalidStatus { code }
    }
    code
}

let ok = parse_status(200)?
let fallback = parse_status(700) ?? 500
let reported = try { parse_status(700)? } catch {
    redd.errors.HttpError.InvalidStatus { code } => code
    _ => ?
}
```

Previous: [Middleware](middleware.md).  
Back to [README](../README.md).
