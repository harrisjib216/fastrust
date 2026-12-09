# Web frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** axum on hyper and Tokio.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Campfire in Rust (port of ONCE Campfire)**](basecamp-once-campfire-rust.md) | Rust port of Basecamp's ONCE Campfire chat app on the same SQLite data and cookies; 9-26x the Rails app's page throughput and a 10x faster cold start. | A | ✅ Holds up |
| [**ferrings (io_uring HTTP and TCP transport for Node.js, in Rust through napi-rs)**](avifenesh-ferrings.md) | io_uring transport for Node.js in Rust: 2.0-2.5x the throughput of Node's http and net on loopback, with about half the syscalls per connection. | A | ✅ Holds up |
| [**Oxidize (Rust routes inside a Symfony app)**](dziulatex-oxidize.md) | An experimental bridge for moving Symfony routes to Rust, inside the PHP request or in an axum server in front of php-fpm: 6-21x on CPU- and memory-heavy endpoints, nothing on trivial ones. | A | ✅ Holds up |
| [**rxpress (Express 5-compatible Node.js server with an HTTP/TLS engine in Rust via N-API)**](denerfernandes-rxpress.md) | Express 5's API on a Rust HTTP engine: 37-87% less CPU per request and about a third to a half less peak memory than Express 5 on minimal handlers, by its own careful benchmarks. | A | ✅ Holds up |
| [**matchit (radix-tree URL router)**](ibraheemdev-matchit.md) | Zero-copy radix-tree URL router (the one inside axum) that matched 130 routes in 2.4 µs, about 186x faster than actix-router and 20x faster than route-recognizer in its own benchmark. | C | ✅ Holds up |
| [**PostHog feature-flags service (Rust rewrite of the Django flag endpoints)**](posthog-posthog-feature-flags.md) | PostHog's feature-flag endpoints moved from Django to Rust: p99 latency 10.6x lower for evaluation and p50 10x lower for local-evaluation polling, on far fewer pods. | C | ✅ Holds up |
| [**simoom (embeddable HTTP/1.1, HTTP/2 and HTTP/3 server without external crates)**](cameleering-simoom.md) | Dependency-free embeddable HTTP server that beat hyper on start-up, per-connection memory and CPU per request in a same-droplet campaign, with its losses published. | C | ✅ Holds up |
| [**actix-web 4**](actix-actix-web.md) | Mature Rust web framework that beats default-config axum 1.1-2.6x on small-request benchmarks; the lead shrinks to ~15% once a database is involved. | A | 🟡 Holds up in part |
| [**hyper (raw server, without axum)**](hyperium-hyper.md) | Serving straight from hyper beats axum 1.4-3.5x on trivial handlers, but the gap is 6% on JSON and reverses on TechEmpower fortunes. | A | 🟡 Holds up in part |
| [**hyperlane**](hyperlane-dev-hyperlane.md) | Tokio-based web framework with its own HTTP stack that beats default axum 1.2x on a three-route hello-world benchmark, the only independent numbers published for it. | A | 🟡 Holds up in part |
| [**may_minihttp (HTTP/1.1 server on stackful coroutines)**](xudong-huang-may-minihttp.md) | Minimal HTTP/1.1 server on the may coroutine runtime; tops TechEmpower plaintext but leads axum by only 14-19% on JSON and fortunes. | A | 🟡 Holds up in part |
| [**ntex (web framework, actix-web fork)**](ntex-rs-ntex.md) | actix-style web framework that beats default-config axum 1.3-2.2x on HttpArena but is within 2-9% of thread-per-core axum on TechEmpower. | A | 🟡 Holds up in part |
| [**ohkami**](ohkami-rs-ohkami.md) | Runtime-agnostic Rust web framework with its own HTTP/1 stack that beats default axum 1.2-1.3x on trivial routing but trailed it on TechEmpower's database tests. | A | 🟡 Holds up in part |
| [**xitca-web (HTTP library and web framework)**](hfqr-xitca-web.md) | Rust web framework with its own HTTP stack; ahead of axum on pipelined plaintext in TechEmpower, level on JSON and fortunes. | A | 🟡 Holds up in part |
| [**Encore.ts (TypeScript backend framework on a Rust/Tokio/Hyper runtime)**](encoredev-encore.md) | TypeScript backend framework whose Rust runtime handles HTTP and validation: 9x Express's req/s in its own hello-world benchmark, about 2x Fastify's. | C | 🟡 Holds up in part |
| [**fasterapi (FastAPI drop-in with a Rust Hyper/Tokio host and router, PyPI: fasterapi-rs)**](seyamalam-fasterapi.md) | A FastAPI-compatible framework with a Rust HTTP host and router; about 1.35x the RPS of FastAPI+uvicorn in one loopback run, with a worse p99. | C | 🟡 Holds up in part |
| [**Laravel Rust (Laravel for Rust web framework)**](laravel-rust-framework.md) | Laravel's full-stack Rust framework; 18x Laravel PHP's throughput in its vendor benchmark, but only about 9% ahead of Rocket on the same test. | C | 🟡 Holds up in part |
| [**wayfind (HTTP path router)**](swornsystems-wayfind.md) | Radix-tree HTTP path router with inline and multi-segment wildcards; its own benchmarks show it beating matchit by about 1.3x, matchit's show the reverse. | C | 🟡 Holds up in part |
| [**zap (minihttp-based web framework)**](oltdaniel-zap.md) | Tiny 2017 web framework on tokio-minihttp that served 2.96x Iron's hello-world requests per second; abandoned along with its tokio-proto base. | C | 🟡 Holds up in part |
| [**water_http**](hassansharara-water-http.md) | Macro-driven HTTP/1 and HTTP/2 framework claiming 2.3x actix-web's throughput, from rounded local numbers with no setup described. | D | 🟡 Holds up in part |
| [**Rocket 0.5**](rwf2-rocket.md) | Macro-driven Rust web framework that lists speed as a focus but trails axum 1.4x to 1.8x on ordinary requests in HttpArena and the-benchmarker, and 5x or more in TechEmpower. | A | ❌ Doesn't hold up |
| [**Salvo**](salvo-rs-salvo.md) | Feature-rich Rust web framework on hyper whose README claims top-tier speed, but it trails axum in three public benchmarks, from 13% to 4.6x behind. | A | ❌ Doesn't hold up |
| [**viz**](crates-io-crates-viz.md) | Small web framework on hyper and Tokio that benchmarks level with axum, not faster, in TechEmpower and the-benchmarker. | A | ❌ Doesn't hold up |
| [**warp**](seanmonstar-warp.md) | Filter-based Rust web framework on hyper that promises warp speeds but benchmarks level with axum on the same stack (+3%, +2%) and 2.7x behind on pipelined plaintext. | A | ❌ Doesn't hold up |
| [**Axeon (Express-style web framework, against axum)**](axeon-rs-axeon.md) | Express-style Rust web framework that beats Express 4-5x but runs 6-10% below axum and actix-web on the same benchmark. | C | ❌ Doesn't hold up |
| [**Direkuta (REST web framework on Hyper)**](gitlab-com-akibisuto-direkuta.md) | Small REST framework over Hyper 0.12 billed as fast; its own benchmark puts it slightly below raw Hyper and at under half of Actix and Warp. | C | ❌ Doesn't hold up |
| [**gonzales (DFA HTTP router from darpi)**](rust-darpi-darpi-gonzales.md) | DFA-based HTTP router that edged out matchit in 2021 and is now about 1.7x slower than current matchit. | C | ❌ Doesn't hold up |
| [**routerify (router and middleware for hyper)**](routerify-routerify.md) | A hyper 0.14 router that matched bare hyper in its own 2021 hello-world benchmark; no axum comparison, and the project stopped before hyper 1.0. | C | ❌ Doesn't hold up |
