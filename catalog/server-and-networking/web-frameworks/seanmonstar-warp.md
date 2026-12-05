# warp

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Filter-based Rust web framework on hyper that promises warp speeds but benchmarks level with axum on the same stack (+3%, +2%) and 2.7x behind on pipelined plaintext.

| | |
|---|---|
| **Beats** | axum on hyper and Tokio's default multi-threaded runtime: the-benchmarker/web-frameworks November 2026 run (axum 0.8) and TechEmpower Round 22 entry (axum 0.6.16, hyper 0.14) |
| **Claimed result** | the-benchmarker/web-frameworks, mean req/s over three routes at 256 connections, warp vs axum: 152468.49 vs 147567.44666666666 (1.03x) (ratios derived from page data). TechEmpower Round 22 peak total requests per 15 s, warp vs axum: plaintext 21587120 vs 57504288, JSON 11916783 vs 11657647 (0.38x, 1.02x) (ratios derived from page data) |
| **Workload** | the-benchmarker: GET /, GET /user/:id and POST /user over keep-alive with a closed-loop load generator, 15 seconds per route, averaged over the three routes. TechEmpower Framework Benchmarks: plaintext ("Hello, World!" with HTTP/1.1 pipelining at 256 to 16,384 connections) and JSON (one small object per request at 16 to 512 connections); peak requests per second, 15-second runs. |
| **Metric** | throughput |
| **Hardware** | the-benchmarker: one AMD Ryzen 7 5700U (16 threads) running server and load generator, the server using about 4 cores. TechEmpower Round 22 (Citrine): three machines with 28 HT cores Intel Xeon Gold 5120 @ 2.20GHz, switched 10-gigabit Ethernet. |
| **OS** | Linux, in Docker |
| **Toolchain** | the-benchmarker: warp 0.4 and axum 0.8, both #[tokio::main], rust:1.100, lto, panic=abort, codegen-units 1. TechEmpower Round 22: warp 0.3.3 on rust:1.70 and axum 0.6.16 on rust:1.67, both target-cpu=native, lto, codegen-units 1, default multi-threaded runtime. |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any platform Tokio supports |
| **Install** | cargo add warp --features server |
| **Links** | [repository](https://github.com/seanmonstar/warp) · [documentation](https://docs.rs/warp) · [benchmark](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json) |

## Verdict

warp promises 'warp speeds' on the strength of hyper, but axum runs on the same hyper and Tokio and the two are level: warp was 3% ahead on the-benchmarker's routing test and 2% ahead on TechEmpower Round 22 JSON, both within noise, and 2.7x behind on pipelined plaintext. warp's TechEmpower entry failed to start in Round 23, so there is no newer TechEmpower comparison.

**Why tier A:** Two public benchmarks with published implementation code, toolchain and hardware: the-benchmarker/web-frameworks (data.json pinned to a commit) and TechEmpower Round 22. Neither is run by warp's or axum's authors.

## Skip it when

- You are choosing it over axum for speed: the measured difference is within noise on ordinary requests.
- You want short compile times or readable type errors; deeply nested Filter types are slow to compile and hard to debug.

## How it is fast

warp composes requests through Filter combinators that compile into nested futures on top of hyper and Tokio. Its speed is hyper's; axum sits on the same hyper and Tokio, so neither has a structural advantage.

## What it costs

- Filter-heavy code produces very long types, slower builds and opaque compiler errors.
- warp 0.4 moved the server behind a feature flag and has a smaller ecosystem than axum and tower.

## Problems with the evidence

- The TechEmpower comparison is Round 22 (October 2023, older hardware, warp 0.3 vs axum 0.6 on hyper 0.14). In Round 23 warp's entry reported "ERROR: Problem starting warp-rust", and Round 23 is the latest round.
- TechEmpower fortunes is not a usable comparison: warp's entry runs sqlx 0.5 and reached 201501 total requests, against 644178 for axum's sqlx entry and far more for axum's tokio-postgres entry, which reflects driver and pool setup more than the framework.
- The plaintext test uses HTTP pipelining, which real clients rarely use. TechEmpower requests per second are derived from totalRequests over the 15-second duration.
- the-benchmarker runs server and load generator on one 16-thread laptop-class CPU over loopback, with trivial handlers; both servers stayed at 97-99% of their CPU allotment, so a 3% gap is within run-to-run noise.
- HttpArena's 'warp' entry is Haskell's Warp server, not this crate, so HttpArena has no comparison.
- warp's 'one of the fastest HTTP implementations' bullet describes hyper, which axum shares.

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-05</summary>

> A super-easy, composable, web server framework for warp speeds.
>
> — [github.com/seanmonstar/warp/blob/677eec047cf52144cdc010ddc0e56abb54…](https://github.com/seanmonstar/warp/blob/677eec047cf52144cdc010ddc0e56abb54dd7c00/README.md)

> One of the fastest HTTP implementations
>
> — [github.com/seanmonstar/warp/blob/677eec047cf52144cdc010ddc0e56abb54…](https://github.com/seanmonstar/warp/blob/677eec047cf52144cdc010ddc0e56abb54dd7c00/README.md)

> { "id": 421, "version": 0.4, "label": "warp",
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "total_requests_per_s", "value": 152468.49, "framework_id": 421 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9738, "framework_id": 421 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> { "level": 256, "label": "server_cpu_saturation", "value": 0.9759, "framework_id": 392 }
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/data.json)

> warp = {version = "0.4", features = ["server"]}
>
> — [github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48…](https://github.com/the-benchmarker/web-frameworks/blob/b45db44f08cf726c9c48ffcf9178273080264bca/rust/warp/Cargo.toml)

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

> "name": "Continuous Benchmarking Run 2023-10-11 08:00:48"
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "warp-rust": [ { "latencyAvg": "1.74ms", "latencyStdev": "1.10ms", "latencyMax": "22.82ms", "totalRequests": 21587120
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "637.44us", "latencyStdev": "364.39us", "latencyMax": "13.47ms", "totalRequests": 56247808, "startTime": 1697063215, "endTime": 1697063230 }, { "latencyAvg": "2.97ms", "latencyStdev": "2.17ms", "latencyMax": "27.48ms", "totalRequests": 57504288
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "warp-rust": [ { "latencyAvg": "136.01us", "latencyStdev": "21.07us", "latencyMax": "414.00us", "totalRequests": 1700058, "startTime": 1697559869, "endTime": 1697559884 }, { "latencyAvg": "153.39us", "latencyStdev": "28.89us", "latencyMax": "1.71ms", "totalRequests": 2658482, "startTime": 1697559886, "endTime": 1697559901 }, { "latencyAvg": "254.72us", "latencyStdev": "67.60us", "latencyMax": "2.7…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum": [ { "latencyAvg": "142.47us", "latencyStdev": "29.12us", "latencyMax": "3.07ms", "totalRequests": 1626056, "startTime": 1697063082, "endTime": 1697063097 }, { "latencyAvg": "156.53us", "latencyStdev": "29.25us", "latencyMax": "1.95ms", "totalRequests": 2605570, "startTime": 1697063099, "endTime": 1697063114 }, { "latencyAvg": "251.76us", "latencyStdev": "64.42us", "latencyMax": "1.91ms", "…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "warp-rust": [ { "latencyAvg": "1.20ms", "latencyStdev": "124.11us", "latencyMax": "1.95ms", "totalRequests": 198526, "startTime": 1697560119, "endTime": 1697560134 }, { "latencyAvg": "2.11ms", "latencyStdev": "154.50us", "latencyMax": "3.11ms", "totalRequests": 198034, "startTime": 1697560136, "endTime": 1697560151 }, { "latencyAvg": "4.29ms", "latencyStdev": "199.79us", "latencyMax": "5.09ms", "…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "axum-sqlx": [ { "latencyAvg": "843.81us", "latencyStdev": "82.99us", "latencyMax": "2.58ms", "totalRequests": 283093, "startTime": 1697068978, "endTime": 1697068993 }, { "latencyAvg": "0.90ms", "latencyStdev": "127.76us", "latencyMax": "13.73ms", "totalRequests": 465621, "startTime": 1697068995, "endTime": 1697069010 }, { "latencyAvg": "1.35ms", "latencyStdev": "213.67us", "latencyMax": "4.49ms",…
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "warp-rust": "ERROR: Problem starting warp-rust"
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> warp = "0.3.3"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/warp-rust/Cargo.toml)

> sqlx = { version = "0.5.1", features = ["runtime-tokio-rustls", "postgres"] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/warp-rust/Cargo.toml)

> FROM rust:1.70
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/warp-rust/warp-rust.dockerfile)

> RUN RUSTFLAGS="-C target-cpu=native" cargo build --release
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/warp-rust/warp-rust.dockerfile)

> axum = { version = "0.6.16", default-features = false, features = ["json", "query", "headers", "http1", "tokio"] }
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/axum/Cargo.toml)

> FROM rust:1.67-slim-buster
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Rust/axum/axum.dockerfile)

> 28 HT Cores Intel(R) Xeon(R) Gold 5120 CPU @ 2.20GHz
>
> — [github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information…](https://github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information-Environment)

> Requests will be sent using HTTP pipelining.
>
> — [github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information…](https://github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information-Framework-Tests-Overview)

> Warp 3.3 serving a plain WAI Application on the threaded GHC runtime
>
> — [github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6f…](https://github.com/MDA2AV/HttpArena/blob/d2df064173444ef3ca9e234bddf2263b6fc6f938/frameworks/warp/meta.json)

</details>
