# ohkami

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Runtime-agnostic Rust web framework with its own HTTP/1 stack that beats default axum 1.2-1.3x on trivial routing but trailed it on TechEmpower's database tests.

| | |
|---|---|
| **Beats** | axum on hyper and Tokio: the-benchmarker/web-frameworks December 2026 run (axum 0.8, default multi-threaded runtime) and TechEmpower Round 23 entries (axum 0.7.9; axum-sqlx on the default multi-threaded runtime, the plaintext/JSON entry on one current-thread runtime per core) |
| **Claimed result** | the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, vs axum 151353.64: ohkami on Tokio 179669.09, ohkami on nio 201254.40333333332 (1.19x, 1.33x) (ratios derived from page data); TechEmpower Round 23 peak total requests per 15 s, ohkami 0.20 vs axum: single query 487070 vs 616587 and fortunes 468840 vs 580685 (both on sqlx and #[tokio::main]), JSON 12601878 vs 40646919 (axum thread-per-core) (0.79x, 0.81x, 0.31x) (ratios derived from page data); pipelined plaintext: 1929511 total requests with 1929476 read errors |
| **Workload** | the-benchmarker: GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator (zrk --closed), 15 seconds per route, averaged over the three routes. TechEmpower Framework Benchmarks: single random Postgres row as JSON, fortunes (12 Postgres rows, add one, sort, render an escaped HTML template), JSON (one small object per request) and plaintext with HTTP/1.1 pipelining; peak requests per second across concurrency levels, 15-second runs. |
| **Metric** | throughput |
| **Hardware** | the-benchmarker: one AMD Ryzen 7 5700U (16 threads) running server and load generator on disjoint cores, the server using about 4 cores. TechEmpower Round 23: Intel Xeon Gold 6330 @ 2.00GHz (56 cores) servers with 40 Gbps Ethernet (separate server, database and load-generator machines). |
| **OS** | Linux, in Docker |
| **Toolchain** | the-benchmarker: ohkami 0.24 (rt_tokio with #[tokio::main], or rt_nio with nio 0.1) and axum 0.8 with #[tokio::main], rust:1.100, lto, panic=abort, codegen-units 1. TechEmpower Round 23: ohkami 0.20.0 with rt_tokio and sqlx 0.8 on rust:1.80, RUSTFLAGS="-C target-cpu=native", lto, codegen-units 1; axum 0.7.9 on rust:1.83 with target-cpu=native. |
| **Measured** | 2026-12 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux, macOS, Windows; also Cloudflare Workers and AWS Lambda |
| **Install** | cargo add ohkami --features rt_tokio |
| **Links** | [repository](https://github.com/ohkami-rs/ohkami) · [documentation](https://docs.rs/ohkami) · [benchmark](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json) |

## Verdict

ohkami calls itself performant, and on the-benchmarker's three trivial routes it beats default-config axum by 1.19x on Tokio and 1.33x on the nio runtime. In TechEmpower Round 23, with both frameworks on sqlx and Tokio's multi-threaded runtime, ohkami 0.20 was 19-21% slower on the single-query and fortunes tests, and it failed the pipelined plaintext test with read errors on nearly every request.

**Why tier A:** Two public benchmarks with published implementation code, stated toolchains and hardware, run by third parties: the-benchmarker/web-frameworks and TechEmpower Round 23. ohkami's author wrote or contributed to both ohkami implementations.

## Use it when

- Your service is dominated by small, cheap requests and you want a little more throughput than default axum.
- You want one framework that runs on several async runtimes or on Cloudflare Workers and AWS Lambda.

## Skip it when

- Requests are dominated by database work; TechEmpower Round 23 measured ohkami 19-21% behind axum there, on the same driver.
- You need tower or hyper middleware, which do not plug into ohkami.
- Clients pipeline HTTP/1.1 requests; ohkami 0.20 failed TechEmpower's pipelined test.

## How it is fast

ohkami parses HTTP/1 and writes responses with its own code instead of hyper, and its router is built at startup from a tuple of routes, so a trivial request goes through less generic machinery than axum's hyper and tower stack. It runs on Tokio, smol, nio, monoio or compio; the nio runtime gave it a further 12% on the-benchmarker.

## What it costs

- Its own HTTP/1 implementation has seen far less production traffic than hyper; it failed TechEmpower's pipelining test in Round 23.
- Not compatible with tower middleware or hyper-based server crates.
- Pre-1.0 (0.24), with breaking changes between minor versions.

## Problems with the evidence

- the-benchmarker only routes three trivial endpoints, on one laptop-class CPU shared with the load generator. ohkami-smol ran on about one core (1.15) and reached 58569.706666666665 req/s, so the runtime choice matters more than the framework.
- TechEmpower Round 23 (run 2025-01-30) tested ohkami 0.20; the current release is 0.24, and the TechEmpower implementation has been reworked since (February 2026), but no official round has run since Round 23.
- Round 23 JSON is not like for like: axum's entry runs one current-thread runtime per core, ohkami's the default multi-threaded runtime. viz, which also runs #[tokio::main] on hyper, reached 13273760 there, 5% above ohkami's 12601878.
- TechEmpower implementations are written and tuned by each framework's community, so they show a ceiling, not what a default application gets. Requests per second are totalRequests over the 15-second duration.

## Evidence

<details>
<summary>39 quotes from the sources, checked 2026-12-08</summary>

> is a performant, declarative, and runtime-flexible web framework for Rust.
>
> — [github.com/ohkami-rs/ohkami/blob/0a3f6a8aaa97e7d472467fd6e000fe3660…](https://github.com/ohkami-rs/ohkami/blob/0a3f6a8aaa97e7d472467fd6e000fe3660b8af33/README.md)

> good performance, no-network testing, well-structured middlewares
>
> — [github.com/ohkami-rs/ohkami/blob/0a3f6a8aaa97e7d472467fd6e000fe3660…](https://github.com/ohkami-rs/ohkami/blob/0a3f6a8aaa97e7d472467fd6e000fe3660b8af33/README.md)

> { "id": 408, "version": 0.24, "label": "ohkami-tokio",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 179669.09, "framework_id": 408 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9727, "framework_id": 408 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "id": 406, "version": 0.24, "label": "ohkami-nio",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 201254.40333333332, "framework_id": 406 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9905, "framework_id": 406 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "id": 407, "version": 0.24, "label": "ohkami-smol",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 58569.706666666665, "framework_id": 407 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_cores", "value": 1.15, "framework_id": 407 }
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

> "updated_at": "2026-12-08 07:19:31 UTC"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> "cpu_name": "AMD Ryzen 7 5700U with Radeon Graphics"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> The default v1 benchmark runs all three routes for 15 seconds each using `zrk --closed` and keep-alive
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/README.md)

> FROM rust:1.100-slim AS build
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/Dockerfile)

> ohkami = { version = "0.24", features = ["rt_tokio"] }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/ohkami-tokio/Cargo.toml)

> #[tokio::main] async fn main() { Ohkami::new((
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/ohkami-tokio/src/main.rs)

> ohkami = { version = "0.24", features = ["rt_nio"] }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/ohkami-nio/Cargo.toml)

> axum::serve(listener, router.into_make_service())
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/axum/src/main.rs)

> "ohkami": [ { "latencyAvg": "528.15us", "latencyStdev": "137.19us", "latencyMax": "2.11ms", "totalRequests": 450830, "startTime": 1738479764, "endTime": 1738479779 }, { "latencyAvg": "495.34us", "latencyStdev": "159.53us", "latencyMax": "2.19ms", "totalRequests": 960661, "startTime": 1738479781, "endTime": 1738479796 }, { "latencyAvg": "461.68us", "latencyStdev": "162.94us", "latencyMax": "2.35ms"…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "571.66us", "latencyStdev": "177.18us", "latencyMax": "1.15ms", "totalRequests": 417065, "startTime": 1738792863, "endTime": 1738792878 }, { "latencyAvg": "522.36us", "latencyStdev": "200.74us", "latencyMax": "1.29ms", "totalRequests": 911833, "startTime": 1738792880, "endTime": 1738792895 }, { "latencyAvg": "53.42us", "latencyStdev": "19.10us", "latencyMax": "1.61ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "viz": [ { "latencyAvg": "541.50us", "latencyStdev": "149.22us", "latencyMax": "1.18ms", "totalRequests": 439577, "startTime": 1738289730, "endTime": 1738289745 }, { "latencyAvg": "512.31us", "latencyStdev": "167.28us", "latencyMax": "1.52ms", "totalRequests": 929393, "startTime": 1738289747, "endTime": 1738289762 }, { "latencyAvg": "502.28us", "latencyStdev": "178.36us", "latencyMax": "1.50ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "ohkami": [ { "latencyAvg": "1.80ms", "latencyStdev": "257.46us", "latencyMax": "2.85ms", "totalRequests": 132450, "startTime": 1738479630, "endTime": 1738479645 }, { "latencyAvg": "1.72ms", "latencyStdev": "301.13us", "latencyMax": "3.29ms", "totalRequests": 278228, "startTime": 1738479647, "endTime": 1738479663 }, { "latencyAvg": "1.79ms", "latencyStdev": "346.92us", "latencyMax": "3.88ms", "tot…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-sqlx": [ { "latencyAvg": "1.29ms", "latencyStdev": "209.02us", "latencyMax": "2.30ms", "totalRequests": 184925, "startTime": 1738789084, "endTime": 1738789099 }, { "latencyAvg": "1.26ms", "latencyStdev": "250.06us", "latencyMax": "2.54ms", "totalRequests": 380344, "startTime": 1738789101, "endTime": 1738789116 }, { "latencyAvg": "1.36ms", "latencyStdev": "306.03us", "latencyMax": "3.26ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "ohkami": [ { "latencyAvg": "1.84ms", "latencyStdev": "269.23us", "latencyMax": "3.04ms", "totalRequests": 130284, "startTime": 1738480130, "endTime": 1738480145 }, { "latencyAvg": "1.78ms", "latencyStdev": "316.28us", "latencyMax": "3.34ms", "totalRequests": 268046, "startTime": 1738480147, "endTime": 1738480162 }, { "latencyAvg": "1.86ms", "latencyStdev": "358.85us", "latencyMax": "3.82ms", "tot…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-sqlx": [ { "latencyAvg": "1.33ms", "latencyStdev": "216.51us", "latencyMax": "2.38ms", "totalRequests": 179192, "startTime": 1738789217, "endTime": 1738789232 }, { "latencyAvg": "1.29ms", "latencyStdev": "264.72us", "latencyMax": "2.74ms", "totalRequests": 370283, "startTime": 1738789234, "endTime": 1738789249 }, { "latencyAvg": "1.46ms", "latencyStdev": "328.20us", "latencyMax": "3.74ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "ohkami": [ { "totalRequests": 1912875, "connect": 0, "read": 1912840, "write": 0, "timeout": 0, "startTime": 1738480263, "endTime": 1738480278 }, { "totalRequests": 1929511, "connect": 0, "read": 1929476
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "name": "Continuous Benchmarking Run 2025-01-30 18:47:41"
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "duration": 15, "rawData": {
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> Intel Xeon Gold 6330 CPU @ 2.00GHz (56 cores)
>
> — [techempower.com/blog/2025/03/17/framework-benchmarks-round-23/](https://www.techempower.com/blog/2025/03/17/framework-benchmarks-round-23/)

> ohkami = { version = "=0.20.0", features = ["rt_tokio"] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/ohkami/Cargo.toml)

> sqlx = { version = "0.8.1" , features = ["postgres", "macros", "runtime-tokio-native-tls"] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/ohkami/Cargo.toml)

> #[tokio::main] async fn main() {
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/ohkami/src/main.rs)

> FROM rust:1.80-slim-bullseye
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/ohkami/ohkami.dockerfile)

> #[tokio::main] async fn main() {
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/axum/src/main_sqlx.rs)

> Start a single-threaded tokio runtime on multiple threads.
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/axum/src/server.rs)

</details>
