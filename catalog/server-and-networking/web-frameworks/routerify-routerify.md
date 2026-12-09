# routerify (router and middleware for hyper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A hyper 0.14 router that matched bare hyper in its own 2021 hello-world benchmark; no axum comparison, and the project stopped before hyper 1.0.

| | |
|---|---|
| **Beats** | Bare hyper 0.14, with actix-web 3, warp 0.3 and Rocket (master) alongside; axum, today's default, was not measured |
| **Claimed result** | wrk -t4 -c200 -d8s, hello world: routerify v2.0.0 on hyper v0.14 144,621 requests/s vs hyper v0.14 alone 144,583, warp v0.3 145,362, actix-web v3 131,292, Rocket (master) 130,045, Go httprouter 130,662. routerify is level with bare hyper and warp and 1.10x actix-web (derived from page data) |
| **Workload** | A hello-world HTTP server per framework, loaded with wrk using 4 threads and 200 connections for 8 seconds |
| **Metric** | requests per second |
| **Hardware** | MacBook Pro, 2.2 GHz Intel Core i7 processor with 4 cores, 16GB of RAM |
| **OS** | macOS (implied by the MacBook Pro; not stated) |
| **Toolchain** | Rust 1.50.0; Go 1.16 for httprouter |
| **Measured** | 2021-03 |
| **Last commit** | 2021-12-24 |
| **Platforms** | Wherever hyper 0.14 and Tokio run |
| **Install** | cargo add routerify |
| **Links** | [repository](https://github.com/routerify/routerify) · [documentation](https://docs.rs/routerify) · [benchmark](https://github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93ff215e8694e60ee35db1/README.md) |

## Verdict

The README's table shows routerify adding no measurable cost over a bare hyper 0.14 hello world (144,621 vs 144,583 requests/s) and beating actix-web 3 by about 10% (derived from page data), but it is a single-route laptop run from March 2021 that never includes axum, and routerify itself stopped in December 2021 on hyper 0.14, so it cannot sit on hyper 1.x where axum and today's stack run.

**Why tier C:** First-party wrk run with the servers' code in a public benchmark repository and the laptop and rustc version stated, but no build flags or route set beyond hello world.

## Use it when

- Maintaining an existing hyper 0.14 service that already routes with it

## Skip it when

- Starting anything new: axum on hyper 1.x is maintained and was never shown slower
- You need hyper 1.x, HTTP/2 tuning or current Tokio integrations

## How it is fast

It is a thin layer over hyper: each route's path compiles to a regular expression, the router matches a request against all of them at once through a RegexSet, and middleware are plain functions, so a one-route server does almost no work beyond hyper's own.

## What it costs

- Route matching runs a RegexSet over every route pattern and then the matching routes' own regexes, rather than the radix-tree lookup axum (matchit) and actix-web use

## Problems with the evidence

- One route, a hello-world body and a laptop with client and server on the same 4-core machine; routing cost with many routes was not measured
- March 2021 figures for routerify 2.0 beta and hyper 0.14; the crate later released 3.0.0 without new numbers
- The routerify row names v2.0.0 in the README and v2.0.0-beta-4 in the benchmark repository

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | [hyper v0.14](https://github.com/hyperium/hyper) | Rust 1.50.0 | 144,583 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> | [routerify v2.0.0](https://github.com/routerify/routerify) with [hyper v0.14](https://github.com/hyperium/hyper) | Rust 1.50.0 | 144,621 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> | [actix-web v3](https://github.com/actix/actix-web) | Rust 1.50.0 | 131,292 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> | [warp v0.3](https://github.com/seanmonstar/warp) | Rust 1.50.0 | 145,362 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> | [go-httprouter, branch master](https://github.com/julienschmidt/httprouter) | Go 1.16 | 130,662 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> | [Rocket, branch master](https://github.com/SergioBenitez/Rocket) | Rust 1.50.0 | 130,045 |
>
> — [github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40…](https://github.com/routerify/routerify/blob/0707951ed48d2d4724e4b9332c81c40e30fc356d/README.md)

> $ wrk --latency -t4 -c200 -d8s http://127.0.0.1:8081
>
> — [github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93f…](https://github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93ff215e8694e60ee35db1/README.md)

> MacBook Pro, 2.2 GHz Intel Core i7 processor with 4 cores, 16GB of RAM
>
> — [github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93f…](https://github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93ff215e8694e60ee35db1/README.md)

> | [routerify v2.0.0-beta-4](https://github.com/routerify/routerify) with [hyper v0.14](https://github.com/hyperium/hyper) | Rust 1.50.0 | 144,621 |
>
> — [github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93f…](https://github.com/routerify/routerify-benchmark/blob/1a046828bf9ab18cff93ff215e8694e60ee35db1/README.md)

</details>
