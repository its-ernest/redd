# redd

A fast, safe, and effortless HTTP framework for Blood.

> Status: **Experimental**

## Showcase

<!-- screenshots, examples or benchmarks -->

## Installation

```bash
blood add github.com/its-ernest/redd
```

## Quickstart

```blood
namespace app

use redd

pub fn main()
    needs { std.sys.Stdio, std.net.Tcp }
    fails { redd.Error }
{
    let app = redd.App.new()

    app.get("/", fn(req, res) fails {redd.Error} {
        res.text("Hello, World!")
    })

    app.listen("0.0.0.0:8080")?
}
```

## Docs

* Getting started: `docs/getting-started.md`
* Routing: `docs/routing.md`
* Middleware: `docs/middleware.md`
* Request and response: `docs/http.md`
* Concurrency: `docs/concurrency.md`

## More Details

* Native Blood APIs and ownership semantics.
* Safe request and response lifecycle management.
* Composable middleware and routing.
* Efficient resource and buffer reuse.
* Structured concurrency and predictable cleanup.

**FAST. SAFE. EFFORTLESS.**