# Routing

Routes connect HTTP methods and path patterns to handlers.

## Register routes

```rust
let app = redd.App.new()

app.get("/", home)?
app.post("/users", create_user)?
app.put("/users/:id", update_user)?
app.route(redd.http.Method.Patch, "/users/:id", patch_user)?
```

Verb helpers work for `get`, `post`, `put`, `patch`, `delete`, `head`, and
`options`. `app.route(method, pattern, handler)` registers any `redd.http.Method`.

Registration fails with `redd.errors.RouterError`. Use `?` to propagate, `??`
for a fallback, or `try`/`catch` to handle it.

## Grouped routes

`app.group(prefix) { mut group => ... }` registers a scoped set of routes under
a shared prefix. The callback receives a `redd.Group` with the same verb
helpers, plus `group.route` for explicit methods:

```rust
app.group("/api") { mut api =>
    api.get("/users/:id", user)
    api.post("/users", create_user)
}?
```

Route patterns registered on a group are joined to the group prefix. For
example, `/users/:id` inside a `/api` group becomes `/api/users/:id`; registering
`/` adds the group root `/api`. Parameters and wildcards work as usual in both
prefixes and child routes, and duplicate names across the joined pattern are
rejected. The resulting routes participate in normal precedence, `404`, `405`,
`app.resolve`, and `app.len()` behavior.

Groups report registration errors from the `app.group(...)?` call rather than
from individual group methods. `Group.get`, `Group.post`, and the other group
helpers do not have `fails` clauses; the first invalid pattern, duplicate,
conflict, or invalid prefix is recorded and returned when the group finishes.
If a group fails, none of its routes are added to the app.

Groups can be nested:

```rust
app.group("/api") { mut api =>
    api.group("/v1") { mut v1 =>
        v1.get("/users", users)
    }
}?
```

The prefixes join to `/api/v1/users`. Group middleware registered with
`api.use(...)` wraps only the routes in that group; see
[Group middleware](middleware.md#group-middleware).

## Patterns

redd supports three segment kinds:

- `/users/me` is a static segment.
- `/users/:id` captures one non-empty segment as `id`.
- `/files/*path` captures the rest of the path as `path`.

Pattern rules:

- A pattern must start with `/`.
- `/` is valid. Other patterns cannot contain empty segments such as `//` or a
  trailing `/`.
- Parameter and wildcard names use letters, digits, or `_`. Names cannot be
  empty or repeated in the same pattern.
- `:param` matches exactly one non-empty segment.
- `*wildcard` must be the last segment. It matches zero or more remaining
  segments, joined with `/`.
- Markers must start a segment. `/x/:id` is valid; `/x=:id` is not.
- Query strings are not part of route patterns. Use `ctx.request.query`.

Example: `/files/*path` matches `/files`, `/files/a`, and `/files/a/b.txt`. The
captured `path` values are `""`, `"a"`, and `"a/b.txt"`.

## Precedence

When several routes match the same path, redd prefers the most specific one at
the first segment that differs:

1. static segment
2. `:param` segment
3. `*wildcard` segment

For these routes:

```rust
app.get("/users/me", profile)?
app.get("/users/:id", user)?
app.get("/users/*rest", rest)?
```

- `/users/me` uses `profile`
- `/users/7` uses `user`
- `/users/a/b` uses `rest`

Equal specificity keeps registration order.

## Reading parameters

```rust
let id = ctx.param("id") ?? "unknown"
let tab = ctx.request.param_or("tab", "posts")
```

`ctx.param(name)` and `ctx.request.param(name)` return `Option<str>`.
`ctx.request.param_or(name, fallback)` returns the fallback when the parameter
is missing.

For a wildcard route `/files/*path`, a request to `/files/docs/readme.md`
gives `ctx.request.param("path") == .Some("docs/readme.md")`.

## Conflicts and errors

Two routes with the same method cannot share a pattern shape:

- Repeating `/users/:id` fails with `RouterError.DuplicateRoute`.
- Registering `/users/:name` after `/users/:id` fails with
  `RouterError.ConflictingRoute`, because the shapes match.
- Different methods may use the same pattern, such as `GET /users/:id` and
  `DELETE /users/:id`.

Invalid patterns fail with `RouterError.EmptyPattern` or
`RouterError.InvalidPattern`.

## Not found and wrong method

Matching uses the request path and method:

- No route matches the path: `404 Not Found`.
- The path matches other methods: `405 Method Not Allowed` with an `Allow`
  header listing the matching methods.

`app.resolve(method, path)` performs the same lookup without running a handler.
It returns `Resolved.Found`, `Resolved.NotFound`, or
`Resolved.MethodNotAllowed`.

`app.handle(request)` dispatches a full request. `app.dispatch(method, target)`
builds a request from a target such as `/users/7?tab=posts` and dispatches it.

## Handlers

Handlers take a `redd.Context` and return a `redd.Response`:

```rust
fn handler(ctx: redd.Context) -> redd.Response {
    ctx.status(201).set_header("X-Example", "yes").text("ok")
}
```

`ctx.request` is the incoming `redd.http.Request`, and `ctx.response` is the
middleware-seeded baseline response. Terminal helpers such as `ctx.text`,
`ctx.html`, `ctx.json`, `ctx.empty`, and `ctx.redirect` clone that baseline and
return the response. `ctx.status` and `ctx.set_header` return an updated
context for chaining.

Stored handlers are function pointers. They cannot capture locals or declare
`fails` in Blood v0.0.26. Keep failing logic in a helper with a `fails` clause
and catch it in an infallible wrapper handler; see
[Handler failures](errors.md#handler-failures).

Previous: [Getting Started](getting-started.md).
Next: [Middleware](middleware.md).
