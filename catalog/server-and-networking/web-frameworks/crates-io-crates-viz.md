# viz

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · ⚪ unknown

> Small web framework on hyper and Tokio that benchmarks level with axum, not faster, in TechEmpower and the-benchmarker.

| | |
|---|---|
| **Beats** | axum on hyper and Tokio: TechEmpower Round 23 entries (axum 0.7.9, one current-thread runtime per core), Round 22 entries (axum 0.6.16, default multi-threaded runtime for plaintext and JSON) and the-benchmarker/web-frameworks December 2026 run (axum 0.8, default multi-threaded runtime) |
| **Claimed result** | TechEmpower Round 23 peak total requests per 15 s, viz vs axum: plaintext 185323360 vs 185884960, JSON 13273760 vs 40646919, fortunes (viz-pg vs axum-pg) 15901587 vs 16713989 (1.00x, 0.33x, 0.95x) (ratios derived from page data); TechEmpower Round 22, viz vs axum: plaintext 61288256 vs 57504288, JSON 12003293 vs 11657647, fortunes (viz-pg vs axum-pg) 6489087 vs 6584951 (1.07x, 1.03x, 0.99x) (ratios derived from page data); the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, viz vs axum: 153119.76333333334 vs 151353.64 (1.01x) (ratios derived from page data) |
| **Workload** | TechEmpower Framework Benchmarks: plaintext ("Hello, World!" with HTTP/1.1 pipelining), JSON (one small object per request at 16 to 512 connections) and fortunes (12 Postgres rows, add one, sort, render an escaped HTML template); peak requests per second across concurrency levels, 15-second runs. the-benchmarker: GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator (zrk --closed), 15 seconds per route, averaged over the three routes. |
| **Metric** | throughput |
| **Hardware** | TechEmpower Round 23: Intel Xeon Gold 6330 @ 2.00GHz (56 cores) servers with 40 Gbps Ethernet (separate server, database and load-generator machines). Round 22: Intel Xeon Gold 5120 @ 2.20GHz (28 HT cores), 10-gigabit Ethernet. the-benchmarker: one AMD Ryzen 7 5700U (16 threads) running server and load generator on disjoint cores, the server using about 4 cores. |
| **OS** | Linux, in Docker |
| **Toolchain** | Round 23: viz 0.10 and axum 0.7.9 on rust:1.83 with RUSTFLAGS="-C target-cpu=native"; viz's plaintext/JSON binary uses #[tokio::main], its viz-pg binary and all of axum's use one current-thread runtime per core. Round 22: viz 0.4 on rust:1.72 and axum 0.6.16 on rust:1.67, both #[tokio::main] for plaintext and JSON and thread-per-core for Postgres. the-benchmarker: viz 0.11 and axum 0.8, both #[tokio::main], rust:1.100, lto, panic=abort, codegen-units 1. |
| **Measured** | 2026-12 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo add viz |
| **Links** | [documentation](https://docs.rs/viz) · [benchmark](https://www.techempower.com/benchmarks/results/round23/ph.json) |

## Verdict

viz calls itself fast, and it is as fast as axum but not faster: both are thin layers over hyper and Tokio. It is within 1% of axum on the-benchmarker's routing test and on TechEmpower Round 23 plaintext, 3-7% ahead on Round 22 plaintext and JSON, and 1-5% behind on fortunes in both rounds. Its 0.33x on Round 23 JSON comes from running Tokio's default multi-threaded runtime against axum's tuned one-runtime-per-core setup, not from the framework.

**Why tier A:** Two public benchmarks with published implementation code, stated toolchains and hardware, neither run by viz's authors: TechEmpower Rounds 22 and 23, and the-benchmarker/web-frameworks.

## Use it when

- You prefer viz's handler and middleware API and accept axum-level performance.

## Skip it when

- You are choosing it for speed: axum on the same hyper and Tokio stack matches it.
- You need an actively maintained project with a public repository; the GitHub repository it lists is no longer public.

## How it is fast

viz is a thin handler-and-middleware layer over hyper's server with a radix-tree router (path-tree), the same hyper and Tokio stack axum uses, so its throughput is set by hyper and by how the Tokio runtime is configured rather than by the framework.

## What it costs

- Much smaller ecosystem and user base than axum.
- With the repository no longer public, there is no public place for issues, fixes or security reports.

## Problems with the evidence

- TechEmpower implementations are written and tuned by each framework's community, so they show a ceiling, not what a default application gets.
- Round 23 JSON is not like for like: viz's entry runs Tokio's default multi-threaded runtime, axum's runs one current-thread runtime per core. Fortunes is like for like (both thread-per-core on tokio-postgres) and Round 22 plaintext and JSON are too (both #[tokio::main]); there viz is within 1-7% of axum.
- The plaintext test uses HTTP pipelining, which real clients rarely use. TechEmpower requests per second are derived from totalRequests over the 15-second duration; Round 23 (run 2025-01-30) is the latest official round.
- Round 23 tested viz 0.10 and Round 22 viz 0.4; the-benchmarker tested the current 0.11.
- the-benchmarker runs server and load generator on one laptop-class CPU, and its benchmark only routes three trivial endpoints.

## Evidence

<details>
<summary>35 quotes from the sources, checked 2026-12-08</summary>

> Fast, robust, flexible, lightweight web framework for Rust
>
> — [docs.rs/crate/viz/latest](https://docs.rs/crate/viz/latest)

> "viz": [ { "latencyAvg": "220.55us", "latencyStdev": "130.44us", "latencyMax": "3.39ms", "totalRequests": 144374096, "startTime": 1738289863, "endTime": 1738289878 }, { "latencyAvg": "819.70us", "latencyStdev": "526.81us", "latencyMax": "6.01ms", "totalRequests": 185323360
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "188.83us", "latencyStdev": "134.69us", "latencyMax": "19.43ms", "totalRequests": 170630176, "startTime": 1738792996, "endTime": 1738793011 }, { "latencyAvg": "756.90us", "latencyStdev": "487.97us", "latencyMax": "26.12ms", "totalRequests": 185884960
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "viz": [ { "latencyAvg": "541.50us", "latencyStdev": "149.22us", "latencyMax": "1.18ms", "totalRequests": 439577, "startTime": 1738289730, "endTime": 1738289745 }, { "latencyAvg": "512.31us", "latencyStdev": "167.28us", "latencyMax": "1.52ms", "totalRequests": 929393, "startTime": 1738289747, "endTime": 1738289762 }, { "latencyAvg": "502.28us", "latencyStdev": "178.36us", "latencyMax": "1.50ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "571.66us", "latencyStdev": "177.18us", "latencyMax": "1.15ms", "totalRequests": 417065, "startTime": 1738792863, "endTime": 1738792878 }, { "latencyAvg": "522.36us", "latencyStdev": "200.74us", "latencyMax": "1.29ms", "totalRequests": 911833, "startTime": 1738792880, "endTime": 1738792895 }, { "latencyAvg": "53.42us", "latencyStdev": "19.10us", "latencyMax": "1.61ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "viz-pg": [ { "latencyAvg": "1.30ms", "latencyStdev": "201.91us", "latencyMax": "2.07ms", "totalRequests": 183355, "startTime": 1738288807, "endTime": 1738288822 }, { "latencyAvg": "1.24ms", "latencyStdev": "237.70us", "latencyMax": "2.23ms", "totalRequests": 384287, "startTime": 1738288824, "endTime": 1738288839 }, { "latencyAvg": "1.18ms", "latencyStdev": "291.48us", "latencyMax": "2.52ms", "tot…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-pg": [ { "latencyAvg": "1.33ms", "latencyStdev": "180.99us", "latencyMax": "2.07ms", "totalRequests": 179234, "startTime": 1738790959, "endTime": 1738790974 }, { "latencyAvg": "1.31ms", "latencyStdev": "233.59us", "latencyMax": "2.35ms", "totalRequests": 365430, "startTime": 1738790976, "endTime": 1738790991 }, { "latencyAvg": "1.14ms", "latencyStdev": "293.02us", "latencyMax": "2.68ms", "to…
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

> viz = "0.10"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/viz/Cargo.toml)

> #[tokio::main] async fn main() -> Result<()> { let app = Router::new() .get("/plaintext", plaintext) .get("/json", json);
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/viz/src/main.rs)

> let rt = tokio::runtime::Builder::new_current_thread()
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/viz/src/main_pg.rs)

> Start a single-threaded tokio runtime on multiple threads.
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/axum/src/server.rs)

> "viz": [ { "latencyAvg": "598.93us", "latencyStdev": "342.09us", "latencyMax": "14.60ms", "totalRequests": 59496240, "startTime": 1697556546, "endTime": 1697556561 }, { "latencyAvg": "2.78ms", "latencyStdev": "2.01ms", "latencyMax": "31.63ms", "totalRequests": 61288256
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "637.44us", "latencyStdev": "364.39us", "latencyMax": "13.47ms", "totalRequests": 56247808, "startTime": 1697063215, "endTime": 1697063230 }, { "latencyAvg": "2.97ms", "latencyStdev": "2.17ms", "latencyMax": "27.48ms", "totalRequests": 57504288
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "viz": [ { "latencyAvg": "137.34us", "latencyStdev": "22.08us", "latencyMax": "402.00us", "totalRequests": 1683192, "startTime": 1697556413, "endTime": 1697556428 }, { "latencyAvg": "151.22us", "latencyStdev": "28.11us", "latencyMax": "1.06ms", "totalRequests": 2695982, "startTime": 1697556430, "endTime": 1697556445 }, { "latencyAvg": "250.37us", "latencyStdev": "65.78us", "latencyMax": "1.88ms", …
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "142.47us", "latencyStdev": "29.12us", "latencyMax": "3.07ms", "totalRequests": 1626056, "startTime": 1697063082, "endTime": 1697063097 }, { "latencyAvg": "156.53us", "latencyStdev": "29.25us", "latencyMax": "1.95ms", "totalRequests": 2605570, "startTime": 1697063099, "endTime": 1697063114 }, { "latencyAvg": "251.76us", "latencyStdev": "64.42us", "latencyMax": "1.91ms", "…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "viz-pg": [ { "latencyAvg": "372.78us", "latencyStdev": "25.24us", "latencyMax": "0.98ms", "totalRequests": 634953, "startTime": 1697557924, "endTime": 1697557940 }, { "latencyAvg": "343.89us", "latencyStdev": "50.85us", "latencyMax": "1.27ms", "totalRequests": 1199004, "startTime": 1697557942, "endTime": 1697557957 }, { "latencyAvg": "295.06us", "latencyStdev": "45.28us", "latencyMax": "4.41ms", …
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum-pg": [ { "latencyAvg": "376.88us", "latencyStdev": "33.82us", "latencyMax": "7.12ms", "totalRequests": 628321, "startTime": 1697066808, "endTime": 1697066823 }, { "latencyAvg": "387.59us", "latencyStdev": "46.55us", "latencyMax": "4.64ms", "totalRequests": 1067318, "startTime": 1697066825, "endTime": 1697066840 }, { "latencyAvg": "283.61us", "latencyStdev": "45.98us", "latencyMax": "8.30ms",…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "name": "Continuous Benchmarking Run 2023-10-11 08:00:48"
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> viz = "0.4"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/viz/Cargo.toml)

> axum = { version = "0.6.16"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/axum/Cargo.toml)

> { "id": 425, "version": 0.11, "label": "viz",
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 153119.76333333334, "framework_id": 425 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9746, "framework_id": 425 }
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

> viz = "0.11"
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/viz/Cargo.toml)

> axum::serve(listener, router.into_make_service())
>
> — [github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df…](https://github.com/the-benchmarker/web-frameworks/blob/d181375cda5b959c40df26bc4fc29da09a824b8b/rust/axum/src/main.rs)

</details>
