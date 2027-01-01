# Tier 3: Security and limits built-ins

[Back to Middleware](../middleware.md) ·
[Previous: Tier 2: Skippers and timeouts](tier2.md)

These built-ins cover cross-origin access, response hardening, and request
body limits.

## Built-in CORS

`redd.middleware.CORS` adds cross-origin resource sharing headers and answers
preflight requests:

```rust
app.use(redd.middleware.CORS {
    allow_origin: "https://app.example",
    allow_methods: "GET, POST",
    allow_headers: "Content-Type, Authorization",
    expose_headers: "X-Request-ID",
    allow_credentials: true,
    max_age_seconds: 86_400,
})
```

Defaults are:

- `allow_origin: "*"`
- `allow_methods: "GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS"`
- `allow_headers: "Content-Type, Authorization"`
- `expose_headers: ""`
- `allow_credentials: false`
- `max_age_seconds: 86_400`

Requests without an `Origin` header are routed normally with no CORS headers.
When `allow_origin` is an exact origin, only matching origins receive CORS
headers. A wildcard `"*"` stays `"*"` unless `allow_credentials` is true, in
which case the request origin is reflected and `Access-Control-Allow-Credentials:
true` is added. Explicit allowlists, reflected origins, and credentialed
requests add or extend `Vary: Origin`.

A preflight request is `OPTIONS` with both `Origin` and
`Access-Control-Request-Method`. It is answered with an empty `204` without
calling the route handler, adding `Access-Control-Allow-Methods`,
`Access-Control-Allow-Headers`, and `Access-Control-Max-Age` when the origin is
allowed. Preflights from disallowed origins still return `204` but omit the
`Access-Control-Allow-*` headers.

## Built-in SecureHeaders

`redd.middleware.SecureHeaders` applies common security headers after inner
dispatch completes:

```rust
app.use(redd.middleware.SecureHeaders {})
```

Defaults are:

- `content_security_policy: "default-src 'self'"` on `Content-Security-Policy`
- `x_content_type_options: "nosniff"` on `X-Content-Type-Options`
- `x_frame_options: "DENY"` on `X-Frame-Options`
- `referrer_policy: "no-referrer"` on `Referrer-Policy`
- `permissions_policy: "geolocation=(), microphone=(), camera=()"` on
  `Permissions-Policy`
- `strict_transport_security: "max-age=31536000; includeSubDomains"` on
  `Strict-Transport-Security`
- `cross_origin_opener_policy: "same-origin"` on `Cross-Origin-Opener-Policy`

Set any field to `""` to skip that header. Headers are applied after the
handler returns, so configured values replace any existing response header with
the same name.

## Built-in BodyLimit

`redd.middleware.BodyLimit` rejects requests whose declared `Content-Length`
exceeds the configured limit before continuing inward:

```rust
app.use(redd.middleware.BodyLimit {
    max_bytes: 1_048_576,
    status: 413,
    message: "Payload Too Large",
})
```

Defaults are `max_bytes: 1_048_576` (1 MiB), `status: 413`, and
`message: "Payload Too Large"`. Requests at or below the limit continue to the
next middleware and handler. Requests above the limit short-circuit with the
configured status and message. Requests without `Content-Length` are allowed,
and malformed or overflowing values are rejected with `400` and
`Invalid Content-Length`. redd requests do not expose a body field yet, so the
middleware enforces the declared length rather than counting streamed bytes.

## Erroring

- `CORS` never returns an error status. Disallowed normal requests receive no
  CORS headers, and disallowed preflights return an empty `204` without
  `Access-Control-Allow-*` headers so the browser blocks the request.
- `SecureHeaders` never rejects requests; it only writes response headers.
- `BodyLimit` short-circuits without calling the handler:
  - `Content-Length` greater than `max_bytes` returns the configured `status`
    and `message` (defaults `413` and `Payload Too Large`).
  - A malformed or overflowing `Content-Length` returns `400` with
    `Invalid Content-Length`.
  - A missing `Content-Length` is allowed.

Rejections are plain HTTP responses, not Blood failures, so outer middleware
such as `Logger` still runs and records the rejection status.

Previous: [Tier 2: Skippers and timeouts](tier2.md).  
Back to [Middleware](../middleware.md).
