# Rocket 0.5

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Macro-driven Rust web framework that lists speed as a focus but trails axum 1.4x to 1.8x on ordinary requests in HttpArena and the-benchmarker, and 5x or more in TechEmpower.

| | |
|---|---|
| **Beats** | axum on hyper and Tokio: TechEmpower Round 23 entry (axum 0.7.9, one current-thread runtime per core), the-benchmarker/web-frameworks November 2026 run (axum 0.8, default multi-threaded runtime) and HttpArena 2026 standard-mode entry (axum 0.8, default multi-threaded runtime) |
| **Claimed result** | the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, rocket vs axum: 94548.86666666667 vs 147567.44666666666 (0.64x) (ratios derived from page data). HttpArena, req/s rocket vs axum: baseline-4096 668747 vs 1080638, json-tls-4096 533045 vs 967831, limited-conn-4096 493183 vs 685038, pipelined-4096 1266201 vs 6474608, async-32000 393572 vs 248322 (0.62x, 0.55x, 0.72x, 0.20x, 1.58x) (ratios derived from page data). TechEmpower Round 23 peak total requests per 15 s, rocket vs axum: plaintext 15501419 vs 185884960, JSON 8109981 vs 40646919, fortunes (rocket on sqlx vs axum-pg on tokio-postgres) 3307416 vs 16713989 (0.08x, 0.20x, 0.20x) (ratios derived from page data) |
| **Workload** | the-benchmarker: GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator, 15 seconds per route, averaged over the three routes. HttpArena: mixed GET/POST with query parsing, JSON over TLS, connections closed after 10 requests and 16x pipelined requests at 4,096 connections, plus a 10 ms delay endpoint over 32,000 held connections. TechEmpower Framework Benchmarks: plaintext ("Hello, World!" with HTTP/1.1 pipelining at 256 to 16,384 connections), JSON (one small object per request at 16 to 512 connections) and fortunes (12 Postgres rows, add one, sort, render an escaped HTML template); peak requests per second, 15-second runs. |
| **Metric** | throughput |
| **Hardware** | the-benchmarker: one AMD Ryzen 7 5700U (16 threads) running server and load generator, the server using about 4 cores. HttpArena: one AMD Threadripper PRO 3995WX workstation (64 cores). TechEmpower Round 23: ProLiant DL360 Gen10 Plus servers, Intel Xeon Gold 6330 @ 2.00GHz (56 cores), 64 GB, 40 Gbps Ethernet (separate server, database and load-generator machines). |
| **OS** | Linux, in Docker |
| **Toolchain** | the-benchmarker: rocket 0.5 (requirement "0.5.2") and axum 0.8, both on Tokio's multi-threaded runtime, rust:1.100, lto, panic=abort, codegen-units 1. HttpArena: rocket 0.5 and axum 0.8 on rust:1.94, opt-level 3, codegen-units 1, lto thin. TechEmpower: rocket 0.5.0 on rust:1.76, target-cpu=native, lto, default multi-threaded runtime, logging off; axum 0.7.9 on rust:1.83, target-cpu=native, one current-thread runtime per core. |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any platform Tokio supports |
| **Install** | cargo add rocket |
| **Links** | [repository](https://github.com/rwf2/Rocket) · [documentation](https://docs.rs/rocket) · [benchmark](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json) |

## Verdict

Rocket lists speed among its focuses, but it is slower than axum in all three public benchmarks on ordinary request throughput: 36% slower on the-benchmarker's routing test, 38-45% slower on HttpArena's baseline and TLS tests, and 5x to 12x slower in TechEmpower Round 23. It wins only HttpArena's 32,000-connection delay test and a compressed-JSON test where it compresses at a cheaper level than axum.

**Why tier A:** Three public benchmarks with published implementation code, toolchain and hardware: TechEmpower Round 23, the-benchmarker/web-frameworks (data.json pinned to a commit) and HttpArena. None is run by Rocket's or axum's authors.

## Skip it when

- You are choosing a framework for request throughput: axum on the same hyper and Tokio stack is faster in every published throughput comparison.
- You need tower middleware or the hyper ecosystem's extractors.

## How it is fast

Rocket 0.5 runs on hyper and Tokio's multi-threaded runtime and generates routing and request-guard code with procedural macros. It adds request-guard, fairing and responder layers per request, and its default configuration does not use the thread-per-core setups that top TechEmpower entries rely on.

## What it costs

- Not compatible with tower middleware or axum extractors.
- Releases have been infrequent (0.5.0 in November 2023, 0.5.1 in May 2024, then nothing until 0.5.2 in October 2026), and 0.6 brings many breaking changes.

## Problems with the evidence

- All three benchmarks measure Rocket 0.5. Rocket 0.6.0-rc.1 (November 2026) has not been benchmarked yet.
- In TechEmpower Round 23 axum runs one current-thread runtime per core while Rocket uses its default multi-threaded runtime, so part of that gap is tuning. The-benchmarker and HttpArena run both frameworks in their default configurations, which is where the 1.4x to 1.8x gap comes from.
- TechEmpower fortunes is dominated by the database driver and pool: Rocket's sqlx entry (3307416 total requests) beat axum's own sqlx entry (580685) by 5.7x but trailed axum's tokio-postgres entry by 5x, so it says little about either framework.
- HttpArena's async test, a 10 ms delay over 32,000 held connections, is the one ordinary test Rocket wins (393572 vs 248322 req/s). In json-comp Rocket also leads (387157 vs 268142) but compresses at level 1 while axum's entry uses tower-http's default level, so that result is not like for like.
- TechEmpower plaintext and HttpArena pipelined use HTTP pipelining, which real clients rarely use. Requests per second for TechEmpower are derived from totalRequests over the 15-second duration; Round 23 (run 2025-01-30) is the latest round.
- the-benchmarker runs server and load generator on one 16-thread laptop-class CPU over loopback, with trivial handlers; both servers stayed at 97-99% of their CPU allotment.
- Rocket's speed claim is a one-line statement of focus with no numbers or benchmark behind it.

## Evidence

<details>
<summary>51 quotes from the sources, checked 2026-12-05</summary>

> Rocket is an async web framework for Rust with a focus on usability, security, extensibility, and speed.
>
> — [github.com/rwf2/Rocket/blob/0ca096f705d60082593a3e9b035d8c2a92595ca…](https://github.com/rwf2/Rocket/blob/0ca096f705d60082593a3e9b035d8c2a92595ca0/README.md)

> # Version 0.6.0-rc.1 (Nov 21, 2026)
>
> — [github.com/rwf2/Rocket/blob/0ca096f705d60082593a3e9b035d8c2a92595ca…](https://github.com/rwf2/Rocket/blob/0ca096f705d60082593a3e9b035d8c2a92595ca0/CHANGELOG.md)

> { "id": 411, "version": 0.5, "label": "rocket",
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 94548.86666666667, "framework_id": 411 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.988, "framework_id": 411 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9759, "framework_id": 392 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> rocket = "0.5.2"
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/rocket/Cargo.toml)

> "cpu_name": "AMD Ryzen 7 5700U with Radeon Graphics"
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> "updated_at": "2026-11-30 21:36:47 UTC"
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "id": 392, "version": 0.8, "label": "axum",
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 147567.44666666666, "framework_id": 392 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> FROM rust:1.100-slim AS build
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/Dockerfile)

> --config 'profile.release.lto=true'
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/Dockerfile)

> The default v1 benchmark runs all three routes for 15 seconds each using `zrk --closed` and keep-alive
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/README.md)

> axum::serve(listener, router.into_make_service())
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/axum/src/main.rs)

> "baseline-4096": { "framework": "rocket", "language": "Rust", "rps": 668747,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "baseline-4096": { "framework": "axum", "language": "Rust", "rps": 1080638,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "json-tls-4096": { "framework": "rocket", "language": "Rust", "rps": 533045,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "json-tls-4096": { "framework": "axum", "language": "Rust", "rps": 967831,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "limited-conn-4096": { "framework": "rocket", "language": "Rust", "rps": 493183,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "limited-conn-4096": { "framework": "axum", "language": "Rust", "rps": 685038,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "pipelined-4096": { "framework": "rocket", "language": "Rust", "rps": 1266201,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "pipelined-4096": { "framework": "axum", "language": "Rust", "rps": 6474608,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "async-32000": { "framework": "rocket", "language": "Rust", "rps": 393572,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "async-32000": { "framework": "axum", "language": "Rust", "rps": 248322,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "json-comp-4096": { "framework": "rocket", "language": "Rust", "rps": 387157,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/rocket.json)

> "json-comp-4096": { "framework": "axum", "language": "Rust", "rps": 268142,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> Rocket 0.5 on hyper with the multi-threaded Tokio runtime, default configuration.
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/rocket/meta.json)

> Compress(Json(ProcessResponse { items, count }), Level::Precise(1))
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/rocket/src/main.rs)

> .layer(CompressionLayer::new())
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/axum/src/main.rs)

> with the wait named in the route, 32K held connections
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/README.md)

> Axum 0.8 on hyper with the multi-threaded Tokio runtime, default configuration.
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/axum/meta.json)

> The reference hardware for HttpArena results is a single-socket AMD Threadripper PRO 3995WX workstation.
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/content/docs/hardware/_index.md)

> Mixed GET/POST with query parsing (512/4K conns)
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/README.md)

> "rocket": [ { "latencyAvg": "2.29ms", "latencyStdev": "1.53ms", "latencyMax": "14.70ms", "totalRequests": 15501419
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "188.83us", "latencyStdev": "134.69us", "latencyMax": "19.43ms", "totalRequests": 170630176, "startTime": 1738792996, "endTime": 1738793011 }, { "latencyAvg": "756.90us", "latencyStdev": "487.97us", "latencyMax": "26.12ms", "totalRequests": 185884960
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "rocket": [ { "latencyAvg": "597.71us", "latencyStdev": "161.69us", "latencyMax": "1.34ms", "totalRequests": 399143, "startTime": 1738391525, "endTime": 1738391540 }, { "latencyAvg": "579.10us", "latencyStdev": "194.43us", "latencyMax": "1.53ms", "totalRequests": 823316, "startTime": 1738391542, "endTime": 1738391557 }, { "latencyAvg": "547.61us", "latencyStdev": "216.05us", "latencyMax": "1.98ms"…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "571.66us", "latencyStdev": "177.18us", "latencyMax": "1.15ms", "totalRequests": 417065, "startTime": 1738792863, "endTime": 1738792878 }, { "latencyAvg": "522.36us", "latencyStdev": "200.74us", "latencyMax": "1.29ms", "totalRequests": 911833, "startTime": 1738792880, "endTime": 1738792895 }, { "latencyAvg": "53.42us", "latencyStdev": "19.10us", "latencyMax": "1.61ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "rocket": [ { "latencyAvg": "1.70ms", "latencyStdev": "283.16us", "latencyMax": "3.33ms", "totalRequests": 140360, "startTime": 1738391891, "endTime": 1738391906 }, { "latencyAvg": "1.63ms", "latencyStdev": "323.33us", "latencyMax": "3.49ms", "totalRequests": 293119, "startTime": 1738391908, "endTime": 1738391923 }, { "latencyAvg": "1.54ms", "latencyStdev": "345.89us", "latencyMax": "3.53ms", "tot…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-pg": [ { "latencyAvg": "1.33ms", "latencyStdev": "180.99us", "latencyMax": "2.07ms", "totalRequests": 179234, "startTime": 1738790959, "endTime": 1738790974 }, { "latencyAvg": "1.31ms", "latencyStdev": "233.59us", "latencyMax": "2.35ms", "totalRequests": 365430, "startTime": 1738790976, "endTime": 1738790991 }, { "latencyAvg": "1.14ms", "latencyStdev": "293.02us", "latencyMax": "2.68ms", "to…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-sqlx": [ { "latencyAvg": "1.33ms", "latencyStdev": "216.51us", "latencyMax": "2.38ms", "totalRequests": 179192, "startTime": 1738789217, "endTime": 1738789232 }, { "latencyAvg": "1.29ms", "latencyStdev": "264.72us", "latencyMax": "2.74ms", "totalRequests": 370283, "startTime": 1738789234, "endTime": 1738789249 }, { "latencyAvg": "1.46ms", "latencyStdev": "328.20us", "latencyMax": "3.74ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> FROM rust:1.76
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/rocket/rocket.dockerfile)

> RUN RUSTFLAGS="-C target-cpu=native" cargo build --release
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/rocket/rocket.dockerfile)

> rocket_db_pools = { version = "0.1.0", features = [ "sqlx_postgres" ] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/rocket/Cargo.toml)

> log_level = "off"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/rocket/Rocket.toml)

> "name": "Continuous Benchmarking Run 2025-01-30 18:47:41"
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "duration": 15, "rawData": {
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> Intel Xeon Gold 6330 CPU @ 2.00GHz (56 cores)
>
> — [techempower.com/blog/2025/03/17/framework-benchmarks-round-23/](https://www.techempower.com/blog/2025/03/17/framework-benchmarks-round-23/)

> Mellanox Technologies MT28908 Family [ConnectX-6] 40Gbps Ethernet
>
> — [techempower.com/blog/2025/03/17/framework-benchmarks-round-23/](https://www.techempower.com/blog/2025/03/17/framework-benchmarks-round-23/)

> Requests will be sent using HTTP pipelining.
>
> — [github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information…](https://github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information-Framework-Tests-Overview)

> Start a single-threaded tokio runtime on multiple threads.
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/axum/src/server.rs)

</details>
