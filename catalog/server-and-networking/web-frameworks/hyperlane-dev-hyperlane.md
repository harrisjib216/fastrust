# hyperlane

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Tokio-based web framework with its own HTTP stack that beats default axum 1.2x on a three-route hello-world benchmark, the only independent numbers published for it.

| | |
|---|---|
| **Beats** | axum 0.8 on hyper and Tokio's default multi-threaded runtime, the-benchmarker/web-frameworks runs of 2026-11-30 and 2026-12-08 |
| **Claimed result** | the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, hyperlane vs axum: 182596.48333333334 vs 151353.64 in the run of 2026-12-08 (hyperlane 23.4) and 207504.40333333332 vs 147567.44666666666 in the run of 2026-11-30 (hyperlane 23.2) (1.21x, 1.41x) (ratios derived from page data) |
| **Workload** | GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator (zrk --closed), 15 seconds per route, averaged over the three routes; trivial handlers that return an empty body or the path parameter. |
| **Metric** | throughput |
| **Hardware** | One AMD Ryzen 7 5700U (16 threads) running server and load generator on disjoint cores, the server using about 4 cores. |
| **OS** | Linux, in Docker |
| **Toolchain** | rust:1.100, release with lto, panic=abort, codegen-units 1. hyperlane =23.4.1 with RequestConfig::low_security() and TCP_NODELAY under #[tokio::main]; axum 0.8 with #[tokio::main] and axum::serve. |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo add hyperlane |
| **Links** | [repository](https://github.com/hyperlane-dev/hyperlane) · [documentation](https://docs.rs/hyperlane) · [benchmark](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json) |

## Verdict

hyperlane calls itself high-performance, and in the one independent benchmark that includes it, it beats default-config axum by 1.21x on three trivial routes in the latest, valid run. The 1.41x from the run a week earlier came with the server at 64% CPU, which the benchmark's own rule treats as not clearly server-bound. There are no published JSON, database, TLS or pipelining numbers and no comparison against a thread-per-core axum, and in the same run ohkami on the nio runtime was faster still.

**Why tier A:** Public third-party harness with published implementation code, Dockerfile, toolchain and CPU (the-benchmarker/web-frameworks); the hyperlane implementation there is maintained by hyperlane's author.

## Use it when

- You serve high rates of small HTTP/1.1 requests and can follow a fast-moving API for a ~20% throughput gain over default axum.

## Skip it when

- You want evidence beyond hello-world routing: there are no published JSON, database, TLS or HTTP/2 comparisons with axum.
- You need tower or hyper middleware, which do not plug into hyperlane.
- You need a stable API: the crate reached version 23 with 768 releases since December 2024.

## How it is fast

hyperlane does not use hyper: it parses HTTP/1 and builds responses with its own http-type crate on Tokio. In the benchmark implementation, handlers only fill in the response and one response middleware serializes it into a single buffer and sends it with one write.

## What it costs

- Its own HTTP/1 implementation has much less production exposure than hyper.
- Very fast release cadence with frequent breaking major versions.
- Not compatible with tower middleware or the hyper ecosystem.

## Problems with the evidence

- One benchmark only, and its three routes do almost no work. The result moved from 1.41x to 1.21x between runs a week apart (hyperlane 23.2 then 23.4); in the earlier run hyperlane's server used 64% of its CPU allotment, below the 75% the benchmark requires before a number describes the framework.
- In the 2026-12-08 run ohkami on the nio runtime reached 201254.40333333332 req/s against hyperlane's 182596.48333333334, so hyperlane was not the fastest Rust entry.
- The hyperlane implementation is maintained by hyperlane's author and selects RequestConfig::low_security(), larger request limits and timeouts than the default; axum's is a plain #[tokio::main] app.
- hyperlane has a TechEmpower implementation, added after Round 23 ran; no official TechEmpower round has run since, and the continuous-run results site was not reachable, so there are no TechEmpower numbers. It is not in HttpArena.
- hyperlane's own README benchmark section compares hyperlane revisions against each other, not against other frameworks.
- Server and load generator share one laptop-class CPU (on disjoint cores).

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> is a high-performance asynchronous Rust web framework built on Tokio.
>
> — [github.com/hyperlane-dev/hyperlane/blob/2748202b1b32b42730b1be121cf…](https://github.com/hyperlane-dev/hyperlane/blob/2748202b1b32b42730b1be121cf45ae4b7aa44d3/README.md)

> in a CPU-pinned Docker harness comparing baseline and candidate revisions in the same measurement window
>
> — [github.com/hyperlane-dev/hyperlane/blob/2748202b1b32b42730b1be121cf…](https://github.com/hyperlane-dev/hyperlane/blob/2748202b1b32b42730b1be121cf45ae4b7aa44d3/README.md)

> { "id": 399, "version": 23.4, "label": "hyperlane",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 182596.48333333334, "framework_id": 399 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9685, "framework_id": 399 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "id": 395, "version": 0.8, "label": "axum",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 151353.64, "framework_id": 395 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9742, "framework_id": 395 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 201254.40333333332, "framework_id": 406 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "id": 406, "version": 0.24, "label": "ohkami-nio",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> "updated_at": "2026-12-08 07:19:31 UTC"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> "cpu_name": "AMD Ryzen 7 5700U with Radeon Graphics"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> The default v1 benchmark runs all three routes for 15 seconds each using `zrk --closed` and keep-alive
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/README.md)

> Above 75% the server was the bottleneck and the number is the framework's; below 50% something else was, usually the generator or the network path, and the number describes that instead.
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/README.md)

> FROM rust:1.100-slim AS build
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/Dockerfile)

> hyperlane = "=23.4.1"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/hyperlane/Cargo.toml)

> RequestConfig::low_security()
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/hyperlane/src/main.rs)

> The response is only filled here; the bytes leave the process in the /// response middleware, so every route pays for one send and not one /// send per handler.
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/hyperlane/src/main.rs)

> #[hyperlane(server: Server)] #[tokio::main]
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/hyperlane/src/main.rs)

> axum::serve(listener, router.into_make_service())
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/axum/src/main.rs)

> { "id": 396, "version": 23.2, "label": "hyperlane",
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 207504.40333333332, "framework_id": 396 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.642, "framework_id": 396 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 147567.44666666666, "framework_id": 392 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> "updated_at": "2026-11-30 21:36:47 UTC"
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

</details>
