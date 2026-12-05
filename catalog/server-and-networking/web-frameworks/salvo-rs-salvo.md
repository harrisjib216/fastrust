# Salvo

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Feature-rich Rust web framework on hyper whose README claims top-tier speed, but it trails axum in three public benchmarks, from 13% to 4.6x behind.

| | |
|---|---|
| **Beats** | axum on hyper and Tokio: TechEmpower Round 23 entry (axum 0.7.9, one current-thread runtime per core), the-benchmarker/web-frameworks November 2026 run (axum 0.8, default multi-threaded runtime) and HttpArena 2026 standard-mode entry (axum 0.8, default multi-threaded runtime) |
| **Claimed result** | TechEmpower Round 23 peak total requests per 15 s, salvo vs axum: plaintext 40382928 vs 185884960, JSON 31337298 vs 40646919, fortunes (salvo-pg vs axum-pg) 14546210 vs 16713989 (0.22x, 0.77x, 0.87x) (ratios derived from page data). the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, salvo vs axum: 125843.90666666666 vs 147567.44666666666 (0.85x) (ratios derived from page data). HttpArena, req/s salvo vs axum: baseline-4096 282378 vs 1080638, json-tls-4096 260856 vs 967831, limited-conn-4096 250435 vs 685038, async-32000 133927 vs 248322 (0.26x, 0.27x, 0.37x, 0.54x) (ratios derived from page data) |
| **Workload** | TechEmpower Framework Benchmarks: plaintext ("Hello, World!" with HTTP/1.1 pipelining at 256 to 16,384 connections), JSON (one small object per request at 16 to 512 connections) and fortunes (12 Postgres rows, add one, sort, render an escaped HTML template); peak requests per second across concurrency levels, 15-second runs. the-benchmarker: GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator, 15 seconds per route, averaged over the three routes. HttpArena: mixed GET/POST with query parsing, JSON over TLS, connections closed after 10 requests, all at 4,096 connections, and a 10 ms delay endpoint over 32,000 held connections. |
| **Metric** | throughput |
| **Hardware** | TechEmpower Round 23: ProLiant DL360 Gen10 Plus servers, Intel Xeon Gold 6330 @ 2.00GHz (56 cores), 64 GB, 40 Gbps Ethernet (separate server, database and load-generator machines). the-benchmarker: one AMD Ryzen 7 5700U (16 threads) running server and load generator, the server using about 4 cores. HttpArena: one AMD Threadripper PRO 3995WX workstation (64 cores). |
| **OS** | Linux, in Docker |
| **Toolchain** | TechEmpower: salvo 0.74 on rust:1.83 with target-cpu=native, lto, codegen-units 1, one current-thread Tokio runtime per core and pipeline_flush; axum 0.7.9 on rust:1.83, target-cpu=native, thread-per-core. the-benchmarker: salvo 1.x (http1 feature only) and axum 0.8, both #[tokio::main], rust:1.100, lto, panic=abort, codegen-units 1. HttpArena: salvo 0.96 and axum 0.8 on rust:1.94, opt-level 3, codegen-units 1, lto thin. |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any platform Tokio supports |
| **Install** | cargo add salvo |
| **Links** | [repository](https://github.com/salvo-rs/salvo) · [documentation](https://docs.rs/salvo) · [benchmark](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json) |

## Verdict

Salvo's README says it consistently ranks among the fastest Rust web frameworks and cites TechEmpower Round 23 and the Web Frameworks Benchmark. In both of those benchmarks, and in HttpArena, Salvo is slower than axum on the plaintext, JSON, fortunes and routing tests: 15% slower on the-benchmarker's routing test, 13% to 78% slower in Round 23 with both entries tuned thread-per-core, and 1.9x to 3.8x slower in HttpArena. It draws level only on Round 23's database-bound query and update tests.

**Why tier A:** Three public benchmarks with published implementation code, toolchain and hardware: TechEmpower Round 23, the-benchmarker/web-frameworks (data.json pinned to a commit) and HttpArena. The-benchmarker's Salvo implementation is reviewed by Salvo's author.

## Skip it when

- You are choosing it over axum for throughput: every published comparison has it slower.
- You depend on tower middleware or crates written against axum's extractors.

## How it is fast

Salvo runs on hyper and Tokio like axum, with its own router tree and handler/hoop (middleware) model instead of tower. Nothing in its design removes work relative to axum; its TechEmpower entry gets its numbers from the same tuning axum's uses (a current-thread runtime per core with SO_REUSEPORT, target-cpu=native, LTO) plus pipeline flushing.

## What it costs

- Not compatible with tower middleware or axum extractors; Salvo has its own hoop and extractor system.
- MSRV 1.95 for the current 1.2 release, and the API moved quickly through 0.x (0.74 in TechEmpower, 0.96 in HttpArena, 1.x on the-benchmarker).

## Problems with the evidence

- TechEmpower implementations are written and tuned by each framework's community, so they show a ceiling, not what a default application gets. In Round 23 both the salvo and axum entries run one current-thread runtime per core, so the comparison is like for like.
- The plaintext test uses HTTP pipelining, which almost no real client does; fortunes, the most realistic test, is where the gap is smallest (13%), and both entries use tokio-postgres there.
- Requests per second are derived from totalRequests divided by the 15-second duration in TechEmpower's raw results file. Round 23 (run 2025-01-30, published 2025-03-17) is the most recent official round; there is no Round 24.
- In Round 22 (October 2023, older hardware, axum 0.6 on hyper 0.14) salvo was level with axum on JSON (11825890 vs 11657647 total requests) and 6% behind on fortunes (6207192 vs 6584951), so the claim may date from older rounds. It still had about half axum's plaintext rate (30642704 vs 57504288).
- the-benchmarker runs server and load generator on one 16-thread laptop-class CPU over loopback, with trivial handlers and no pipelining. The server stayed at 97-99% of its CPU allotment for both frameworks, so the numbers describe the frameworks rather than the load generator.
- HttpArena's salvo numbers are much further behind axum than the other two benchmarks show, and its baseline run used 1752.3% CPU against axum's 3483.1%, so something other than CPU limited it. Treat the HttpArena gap as an outlier until reproduced. Its json-comp result (117978 vs 268142 req/s) compresses at level 1 in salvo and at tower-http's default level in axum, so it is not like for like.
- Round 23's database-bound single-query, multiple-query and update tests are level within 5% in either direction; on updates salvo-pg was ahead (6601129 vs 6321863 total requests), on single queries axum-pg was ahead (19052271 vs 18588917). The database dominates those tests.
- Salvo's README makes no numeric claim; it links to the two leaderboards without quoting numbers.

## Evidence

<details>
<summary>58 quotes from the sources, checked 2026-12-05</summary>

> Salvo consistently ranks among the fastest Rust web frameworks
>
> — [github.com/salvo-rs/salvo/blob/b72bdd92201a5fd0d0ef146688f124084278…](https://github.com/salvo-rs/salvo/blob/b72bdd92201a5fd0d0ef146688f124084278aab2/README.md)

> [TechEmpower Benchmarks](https://www.techempower.com/benchmarks/#section=data-r23)
>
> — [github.com/salvo-rs/salvo/blob/b72bdd92201a5fd0d0ef146688f124084278…](https://github.com/salvo-rs/salvo/blob/b72bdd92201a5fd0d0ef146688f124084278aab2/README.md)

> "salvo": [ { "latencyAvg": "0.92ms", "latencyStdev": "654.13us", "latencyMax": "6.02ms", "totalRequests": 40109136, "startTime": 1738386599, "endTime": 1738386614 }, { "latencyAvg": "3.53ms", "latencyStdev": "2.09ms", "latencyMax": "32.54ms", "totalRequests": 40382928
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "188.83us", "latencyStdev": "134.69us", "latencyMax": "19.43ms", "totalRequests": 170630176, "startTime": 1738792996, "endTime": 1738793011 }, { "latencyAvg": "756.90us", "latencyStdev": "487.97us", "latencyMax": "26.12ms", "totalRequests": 185884960
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "salvo": [ { "latencyAvg": "585.64us", "latencyStdev": "173.38us", "latencyMax": "1.17ms", "totalRequests": 407396, "startTime": 1738386465, "endTime": 1738386481 }, { "latencyAvg": "535.93us", "latencyStdev": "195.79us", "latencyMax": "1.31ms", "totalRequests": 889303, "startTime": 1738386483, "endTime": 1738386498 }, { "latencyAvg": "55.10us", "latencyStdev": "20.47us", "latencyMax": "2.20ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum": [ { "latencyAvg": "571.66us", "latencyStdev": "177.18us", "latencyMax": "1.15ms", "totalRequests": 417065, "startTime": 1738792863, "endTime": 1738792878 }, { "latencyAvg": "522.36us", "latencyStdev": "200.74us", "latencyMax": "1.29ms", "totalRequests": 911833, "startTime": 1738792880, "endTime": 1738792895 }, { "latencyAvg": "53.42us", "latencyStdev": "19.10us", "latencyMax": "1.61ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "salvo-pg": [ { "latencyAvg": "1.34ms", "latencyStdev": "210.93us", "latencyMax": "2.12ms", "totalRequests": 178002, "startTime": 1738383440, "endTime": 1738383455 }, { "latencyAvg": "1.29ms", "latencyStdev": "239.40us", "latencyMax": "2.31ms", "totalRequests": 370043, "startTime": 1738383457, "endTime": 1738383472 }, { "latencyAvg": "1.15ms", "latencyStdev": "285.91us", "latencyMax": "2.54ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-pg": [ { "latencyAvg": "1.33ms", "latencyStdev": "180.99us", "latencyMax": "2.07ms", "totalRequests": 179234, "startTime": 1738790959, "endTime": 1738790974 }, { "latencyAvg": "1.31ms", "latencyStdev": "233.59us", "latencyMax": "2.35ms", "totalRequests": 365430, "startTime": 1738790976, "endTime": 1738790991 }, { "latencyAvg": "1.14ms", "latencyStdev": "293.02us", "latencyMax": "2.68ms", "to…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "salvo-pg": [ { "latencyAvg": "1.15ms", "latencyStdev": "446.18us", "latencyMax": "10.65ms", "totalRequests": 6601129
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-pg": [ { "latencyAvg": "1.28ms", "latencyStdev": "1.56ms", "latencyMax": "52.36ms", "totalRequests": 6321863
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "salvo-pg": [ { "latencyAvg": "1.34ms", "latencyStdev": "183.84us", "latencyMax": "2.08ms", "totalRequests": 177963, "startTime": 1738383074, "endTime": 1738383089 }, { "latencyAvg": "1.25ms", "latencyStdev": "241.45us", "latencyMax": "2.22ms", "totalRequests": 383361, "startTime": 1738383091, "endTime": 1738383106 }, { "latencyAvg": "1.10ms", "latencyStdev": "283.53us", "latencyMax": "2.43ms", "t…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "axum-pg": [ { "latencyAvg": "1.34ms", "latencyStdev": "171.92us", "latencyMax": "2.05ms", "totalRequests": 178337, "startTime": 1738790593, "endTime": 1738790608 }, { "latencyAvg": "1.30ms", "latencyStdev": "235.37us", "latencyMax": "2.38ms", "totalRequests": 368549, "startTime": 1738790610, "endTime": 1738790625 }, { "latencyAvg": "1.08ms", "latencyStdev": "288.05us", "latencyMax": "2.45ms", "to…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> salvo = { version = "0.74", default-features = false, features = ["anyhow", "server", "http1", "affix-state"] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/salvo/Cargo.toml)

> http1.pipeline_flush(true);
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/salvo/src/main.rs)

> ENV RUSTFLAGS "-C target-cpu=native"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Rust/salvo/salvo.dockerfile)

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

> { "id": 413, "version": 1.0, "label": "salvo",
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 125843.90666666666, "framework_id": 413 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9797, "framework_id": 413 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9759, "framework_id": 392 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> salvo = { version = "1.0", default-features = false, features = ["server", "http1"]}
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/salvo/Cargo.toml)

> reviewers: - chrislearn
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/salvo/config.yaml)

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

> "baseline-4096": { "framework": "salvo", "language": "Rust", "rps": 282378, "avg_latency": "4.98ms", "p99_latency": "23.90ms", "cpu": "1752.3%",
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/salvo.json)

> "baseline-4096": { "framework": "axum", "language": "Rust", "rps": 1080638, "avg_latency": "3.80ms", "p99_latency": "6.68ms", "cpu": "3483.1%",
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "json-tls-4096": { "framework": "salvo", "language": "Rust", "rps": 260856,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/salvo.json)

> "json-tls-4096": { "framework": "axum", "language": "Rust", "rps": 967831,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "limited-conn-4096": { "framework": "salvo", "language": "Rust", "rps": 250435,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/salvo.json)

> "limited-conn-4096": { "framework": "axum", "language": "Rust", "rps": 685038,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "async-32000": { "framework": "salvo", "language": "Rust", "rps": 133927,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/salvo.json)

> "async-32000": { "framework": "axum", "language": "Rust", "rps": 248322,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> "json-comp-4096": { "framework": "salvo", "language": "Rust", "rps": 117978,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/salvo.json)

> "json-comp-4096": { "framework": "axum", "language": "Rust", "rps": 268142,
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/site/data/results/axum.json)

> Salvo 0.96 on tokio and hyper, default configuration.
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/salvo/meta.json)

> salvo = { version = "0.96", features = ["rustls", "compression"] }
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/salvo/Cargo.toml)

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

> "name": "Continuous Benchmarking Run 2023-10-11 08:00:48"
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "salvo": [ { "latencyAvg": "1.24ms", "latencyStdev": "764.83us", "latencyMax": "18.77ms", "totalRequests": 30200336, "startTime": 1697460769, "endTime": 1697460785 }, { "latencyAvg": "5.70ms", "latencyStdev": "4.20ms", "latencyMax": "39.71ms", "totalRequests": 30642704
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "637.44us", "latencyStdev": "364.39us", "latencyMax": "13.47ms", "totalRequests": 56247808, "startTime": 1697063215, "endTime": 1697063230 }, { "latencyAvg": "2.97ms", "latencyStdev": "2.17ms", "latencyMax": "27.48ms", "totalRequests": 57504288
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "salvo": [ { "latencyAvg": "135.90us", "latencyStdev": "21.47us", "latencyMax": "1.26ms", "totalRequests": 1703581, "startTime": 1697460636, "endTime": 1697460651 }, { "latencyAvg": "152.19us", "latencyStdev": "32.15us", "latencyMax": "3.77ms", "totalRequests": 2679845, "startTime": 1697460653, "endTime": 1697460668 }, { "latencyAvg": "251.30us", "latencyStdev": "68.16us", "latencyMax": "1.83ms", …
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "142.47us", "latencyStdev": "29.12us", "latencyMax": "3.07ms", "totalRequests": 1626056, "startTime": 1697063082, "endTime": 1697063097 }, { "latencyAvg": "156.53us", "latencyStdev": "29.25us", "latencyMax": "1.95ms", "totalRequests": 2605570, "startTime": 1697063099, "endTime": 1697063114 }, { "latencyAvg": "251.76us", "latencyStdev": "64.42us", "latencyMax": "1.91ms", "…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "salvo-pg": [ { "latencyAvg": "369.92us", "latencyStdev": "38.27us", "latencyMax": "4.56ms", "totalRequests": 639882, "startTime": 1697465000, "endTime": 1697465016 }, { "latencyAvg": "360.80us", "latencyStdev": "48.94us", "latencyMax": "1.05ms", "totalRequests": 1144203, "startTime": 1697465018, "endTime": 1697465033 }, { "latencyAvg": "300.63us", "latencyStdev": "49.41us", "latencyMax": "5.70ms"…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum-pg": [ { "latencyAvg": "376.88us", "latencyStdev": "33.82us", "latencyMax": "7.12ms", "totalRequests": 628321, "startTime": 1697066808, "endTime": 1697066823 }, { "latencyAvg": "387.59us", "latencyStdev": "46.55us", "latencyMax": "4.64ms", "totalRequests": 1067318, "startTime": 1697066825, "endTime": 1697066840 }, { "latencyAvg": "283.61us", "latencyStdev": "45.98us", "latencyMax": "8.30ms",…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

</details>
