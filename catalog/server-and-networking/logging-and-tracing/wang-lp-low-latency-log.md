# low-latency-log (async logger, against fast_log, ftlog, spdlog-rs and C++ Quill)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Async Rust logger with a 58 ns median call and 4.6M msgs/s, 4-6x lower latency than fast_log, ftlog and spdlog-rs; Quill is still faster.

| | |
|---|---|
| **Beats** | The asynchronous Rust file loggers fast_log, ftlog and spdlog-rs (async sink), with the C++ Quill logger as the latency reference; tracing is not measured |
| **Claimed result** | M3 Max, 1 thread median: 58 ns vs spdlog-rs 252, fast_log 275, ftlog 341, Quill 22; throughput 4.563 vs 1.741 (fast_log), 2.605 (spdlog-rs), 1.688 (ftlog), 2.88 (Quill) million msgs/sec |
| **Workload** | Logging 2,000,000 formatted messages from 1 thread (and 8,000,000 from 4 threads) to a file on /dev/shm |
| **Metric** | per-call latency percentiles in ns, and backend throughput in million messages/s |
| **Hardware** | MacBook Pro 16'' M3 Max 48 GB; Tencent Cloud Intel Xeon Gold 6231C 4C16G |
| **OS** | macOS Sonoma 14.5; Rocky Linux 9.3 (Linux 5.14.0) |
| **Toolchain** | Rust 1.78.0 / 1.79.0 |
| **Last commit** | 2024-08-22 |
| **Platforms** | Linux, macOS |
| **Install** | cargo add low_latency_log |
| **Links** | [repository](https://github.com/WANG-lp/low-latency-log) · [documentation](https://docs.rs/low_latency_log) · [benchmark](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md) |

## Verdict

On an M3 Max (Rust 1.78.0), single-thread caller latency was 58 ns at the median against 252 ns for spdlog-rs, 275 ns for fast_log and 341 ns for ftlog, and backend throughput 4.563 million msgs/s against 1.741 (fast_log), 2.605 (spdlog-rs) and 1.688 (ftlog); on a 4-core Xeon Gold 6231C the median was 112 ns vs 592 ns for spdlog-rs. All harnesses log to /dev/shm with tcmalloc, so the comparison among Rust loggers is like for like. The README's claim is honest about Quill: Quill's median is lower (22 ns vs 58 ns) and only p99.9 is 'comparable' (310 vs 206 ns on the Mac). Logging to tmpfs hides disk cost, the backend thread is pinned to a core, the default tracing stack is not compared, and the crate has not changed since August 2024.

**Why tier A:** First-party, but the bench crate is public, each machine, OS and Rust version is stated, and raw percentile tables are published for every logger.

## Use it when

- Hot paths that need a Rust logger with sub-100 ns median call cost and a spare core

## Skip it when

- You need tracing spans or the log ecosystem: integration with the log crate is listed as not yet optimised
- Custom output formats: time and log formats are fixed

## How it is fast

Keeps the per-call record small, enqueues it lock-free and leaves formatting, time conversion and file I/O to a backend thread pinned to a chosen core, with cached formatted strings and ufmt for integers.

## What it costs

- Fixed output format; limited formatting support (no floats in ufmt)

## Problems with the evidence

- All loggers wrote to /dev/shm
- Backend thread pinned to a core
- Not compared with tracing or tracing-appender non_blocking
- No commits since August 2024

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> `low-latency-log` offers comparable p999 latency to [`quill`](https://github.com/odygrd/quill) and leads in throughput among `quill`, `spdlog-rs`, `ftlog`, and `fast_log`.
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/README.md)

> | 112  | 123  | 135  | 145  | 188  |  615   | 2223  |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> | 592  | 635  | 681  | 726  | 942  |  1652  | 72767 |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> ## MacBook Pro 16' M3Max 48GB - MacOs Sonoma 14.5 - Rust 1.78.0
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Thread count 1 - Total Messages 2000000 - nanos/msg     | 50th | 75th | 90th | 95th | 99th | 99.9th | Worst |     |  58  |  66  |  77  |  83  | 216  |  310   | 2372  |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Throughput is 4.563 million msgs/sec average
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> |  22  |  25  |  31  |  35  |  50  |  206  |  970  |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Throughput is 2.88 million msgs/sec average
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> | 275  | 297  | 416  | 450  | 508  |  827   | 2075  |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Throughput is 1.741 million msgs/sec average
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> | 252  | 270  | 404  | 427  | 456  |  735   | 8097  |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Throughput is 2.605 million msgs/sec average
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> | 341  | 362  | 483  | 516  | 568  |  1089  | 13370 |
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> Throughput is 1.688 million msgs/sec average
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> ## Tencent Cloud - Intel(R) Xeon(R) Gold 6231C - 4C16G - Rockylinux 9.3 - Linux 5.14.0 - Rust 1.79.0
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/BENCHMARK.md)

> low_latency_log::Logger::new(rc, "/dev/shm/logbench".to_string(), "log.log".to_string())
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/bench/src/common/low_latency_log_bench.rs)

> .file("/dev/shm/logbench.test.log")
>
> — [github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef5100…](https://github.com/WANG-lp/low-latency-log/blob/6e24efba865188f71c72bef51001785f29540528/bench/src/common/fast_log_bench.rs)

</details>
