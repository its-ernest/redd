# Contributing to redd

**`redd`** is an experimental, typed HTTP framework for Blood. This file contains
the core contribution guidelines: how code is organized, what conventions to
follow, how changes are verified, and how pull requests are handled.

Long-form documentation for namespaces, objects, functions, routing, HTTP, and
other details belongs in `docs/`. We are not there yet, so this file stays
focused on contribution rules rather than becoming the API reference.

## Ground rules

- Keep changes focused. One topic per pull request.
- Preserve the existing namespace and API shape unless a proposal is accepted.
- Document the core parts of every function you write, including private
  helpers and test support functions. A function without meaningful `///` docs
  is incomplete.
- Every `.blood` file must stay at or below **350 lines**.
- Add or update tests with every behavior change.
- Run `blood check`, `blood test`, and `blood lint` before opening a PR.
- Follow existing community conventions. If a convention does not resonate,
  open an issue or discussion with a proposal before sending a convention
  change.

## Repository structure

redd is one Blood package. Subfolders are internal namespaces unless they gain
their own `package.blood` for a deliberate package boundary.

| Path | Namespace | Role |
| --- | --- | --- |
| `app.blood` | `redd` | `App` facade over routing and dispatch |
| `group.blood` | `redd` | Scoped route groups, prefixes, and group middleware |
| `context.blood` | `redd` | Handler-facing `Context` and chainable response helpers |
| `response.blood` | `redd` | `Response` builder and header helpers |
| `serve.blood` | `redd` | `ServeConfig` and `App.serve` |
| `server.blood` | `redd.server` | Blood `http.Handler` adapter (`ServerHandler`) |
| `http/` | `redd.http` | HTTP request primitives |
| `router/` | `redd.router` | Route parsing, matching, and dispatch |
| `errors/` | `redd.errors` | Typed error categories |
| `_examples/quickstart/` | `redd._examples.quickstart` | Runnable server example |

Namespace rules:

- Blood has no imports. Use qualified names such as `redd.http.Request`.
- A file's namespace is declared at the top of that file.
- Internal subfolders keep their parent namespace prefix; for example, files
  under `http/` stay in `redd.http`.
- Do not create a new package or namespace just to avoid editing a file. Split
  by object or responsibility instead.
- Sibling files in the same namespace can call private free functions, but
  private methods are file-local. Cross-file methods must be `pub`.
- Public definitions and exported fields are `pub`. Internal state and helpers
  are `priv`.

## Code conventions

### Names and objects

- Types, enum variants, and constructors use `PascalCase`.
- Struct fields and locals use `snake_case`.
- Public functions and methods use `snake_case`, including route verb helpers:
  `app.get`, not `app.Get`.
- A method is a companion function whose first parameter is the receiver:
  `pub fn Response.text(mut response: Response, body: str)`.
- Prefer small, focused objects over catch-all modules. Avoid names such as
  `utils`, `helpers`, and `misc`.
- Keep internal helpers private unless they are intentionally part of the
  public API.
- Document types and every function with `///` comments. Explain behavior and
  constraints, not syntax; this includes public methods, private helpers,
  trait implementations, and test support functions.
- Document the core parts inside functions with concise inline comments when a
  step is not obvious from a clear name—validation, matching precedence, wire
  translation, and failure mapping are typical examples.

### Blood style

- Parameters borrow by default. Use `mut` for mutation and `move` for ownership
  transfer, at both declaration and call sites.
- Blood has no `&` reference syntax. Pass values directly.
- Use `.clone()` when duplicating an owned `str`; do not use `.to_owned()` on
  ordinary `str` values.
- Declare failures explicitly: `fails { redd.errors.RouterError }`. Use `?` to
  propagate, `??` for defaults, and `try`/`catch` to handle.
- Stored handlers use the current function-pointer shape:
  `fn(redd.Context) -> redd.Response`. Handlers cannot capture locals. Blood
  v0.0.26 cannot store function pointers declaring `fails`, so keep failing
  logic in a `fails` helper and catch it in an infallible wrapper handler; do
  not assume handlers can declare failures without a design proposal.
- Keep error types in the category that owns the failure. New variants need a
  category mapping, status mapping, and tests.
- Avoid placeholder APIs, silent behavior changes, and undocumented
  additions.

### Files and tests

- Keep every `.blood` file at or below 350 lines.
- Split files by responsibility when they approach the limit: methods, headers,
  requests, responses, route segments, matching, resolution, and individual
  error categories are examples of good boundaries.
- Tests live beside the code in matching `*_tests.blood` files and follow the
  same line limit.
- Test deterministic behavior without network access or a live listener.
- Add regression tests for bug fixes and failure-path tests for new errors.
- Do not weaken `blood-lint.json` without a clear reason in the PR.

## Making changes

1. Decide which namespace owns the change.
2. Keep protocol behavior in `redd.http`, routing behavior in
   `redd.router`, and application conveniences in `redd`.
3. Document the core behavior of every function you add or change, including
   non-obvious steps inside the body.
4. Add or update tests in the matching `*_tests.blood` file.
5. Update the example or `README.md` if user-visible behavior changes.
6. Put longer explanations in `docs/` when those docs exist; do not turn this
   file into an API manual.
7. Run the verification commands.

Required commands from the repository root:

```bash
blood check
blood test
blood lint
```

Runnable example:

```bash
blood run redd._examples.quickstart.main
```

Check file sizes if you added or split files:

```bash
find . -name '*.blood' -not -path './.blood/*' -print0 | xargs -0 wc -l
```

Do not claim or document unwired features as available. `App.serve` serves
HTTP/1.1 through Blood's first-party `http` package; advanced transport
features are still experimental.

## Pull request policy

To prevent pull-request spam and keep review load healthy:

- **Each person may have at most three (3) open pull requests at a time.**
- If you already have three open pull requests, new PRs wait until at least one
  of yours is closed or merged.
- This limit is per person and applies across the repository.
- Draft PRs count as open while they remain open.
- The limit does **not** apply to issues. Open as many focused issues as useful.
- Keep PRs small and scoped. Split unrelated refactors, docs, and behavior
  changes when they can be reviewed independently.
- Link the relevant issue or proposal and describe what changed and how you
  verified it.

Maintainers may ask you to split or close a PR that exceeds this policy, is too
broad, or duplicates an existing discussion.

## Issues, proposals, and community conventions

Issues are always welcome for bugs, questions, feature requests, and design
discussions. Include a minimal reproduction and the commands you ran.

Follow the conventions already established in redd: typed namespaces, small
files, explicit Blood effects, lowercase public functions, tested error
categories, and documented behavior. If a convention does not resonate with
your change:

1. Do not silently introduce a competing convention in a PR.
2. Open an issue or discussion describing the problem, proposed convention, and
   migration cost.
3. Wait for agreement before implementing a convention-wide change.
4. Update this guide and related docs once accepted.

Small fixes that clearly follow existing conventions do not need a separate
proposal. When in doubt, ask first.

## Pull request checklist

- [ ] Change belongs in the right namespace and files.
- [ ] Every touched `.blood` file is 350 lines or fewer.
- [ ] Public names follow the existing naming and ownership style.
- [ ] Every new or changed function documents its core behavior and any
      non-obvious steps.
- [ ] Tests cover the change, including failure paths where relevant.
- [ ] `blood check` passes.
- [ ] `blood test` passes.
- [ ] `blood lint` reports no new findings.
- [ ] `blood run redd._examples.quickstart.main` still works if API or dispatch
      changed.
- [ ] User-visible changes are reflected in `README.md`, examples, or `docs/`.
- [ ] You have no more than three open pull requests.
- [ ] Convention changes have a linked proposal or discussion.
