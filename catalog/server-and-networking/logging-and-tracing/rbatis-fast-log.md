# fast_log (asynchronous log backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Channel-based log-crate backend; its 'extreme speed' has no baseline, and an independent run puts it 2.8x ahead of tracing's non_blocking writer on average with large stalls.

| | |
|---|---|
| **Beats** | None in fast_log's own README. In spdlog-rs's independent September 2025 run: tracing 0.1.41 with tracing-subscriber 0.3.20's fmt subscriber and tracing-appender 0.2.3's non_blocking file writer. env_logger was not measured. |
| **Claimed result** | README: 'A log implementation for extreme speed'. Apple M1 Max: 85 ns/iter (+/- 1,800) with chan_len 1000000 and no flush, 323 ns/iter with all logs flushed to a file; no other logger measured. spdlog-rs benchmark: fast_log 1.7.7 246.59 ns per call (+/- 3,179.82) to an async file vs 699.95 ns (+/- 47.68) for tracing's non_blocking writer; level off 0.20 ns vs 0.39 ns. Ratio 2.8x against tracing (derived from page data). |
| **Workload** | One info-level call per iteration with a fixed static message, single thread, libtest #[bench] timing only the calling thread. fast_log sends to a file through a channel bounded at 1,000,000 records; tracing-subscriber's fmt subscriber formats on the calling thread and hands the line to tracing-appender's non_blocking writer. |
| **Metric** | latency |
| **Hardware** | Intel Core i9-10900KF @ 3.70 GHz (spdlog-rs run); Apple M1 Max, 32 GB (fast_log README) |
| **OS** | Windows 10 64-bit (spdlog-rs run); macOS (fast_log README) |
| **Toolchain** | cargo 1.92.0-nightly (2025-09-24), cargo +nightly bench with the default bench profile (spdlog-rs run); not stated in fast_log's README |
| **Measured** | 2025-09 |
| **Last commit** | 2026-10-05 |
| **Platforms** | Any std target |
| **Install** | cargo add fast_log log (it implements the log crate's Log trait) |
| **Links** | [repository](https://github.com/rbatis/fast_log) · [documentation](https://docs.rs/fast_log) · [benchmark](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml) |

## Verdict

fast_log's README claims 'extreme speed' but compares itself with nothing: its 85 ns figure discards every record in a no-op appender and carries a spread of +/- 1,800 ns. The only head-to-head with a default, spdlog-rs's run, has fast_log averaging 246.59 ns per call against 699.95 ns for tracing's non_blocking writer, about 2.8x, but with a spread of +/- 3,179.82 ns, so individual calls can stall for microseconds, and it is no faster than ftlog or spdlog-rs's async sink in the same run.

**Why tier A:** The comparison with a default comes from spdlog-rs's public benchmark (benches/fast_log and benches/tracing.rs, raw libtest output in results/data.toml) with CPU, OS and cargo version stated. It is independent of fast_log's authors but written and run by the author of a competing logger. fast_log's own numbers have no baseline.

## Use it when

- You use the log crate's macros and want file writes, rotation and compression off the calling thread in 100% safe Rust

## Skip it when

- Tail latency of the logging call matters: the libtest spread was +/- 3,179.82 ns on a 246.59 ns mean in spdlog-rs's run and +/- 1,800 ns on 85 ns in fast_log's own
- You want a measured speed edge over other asynchronous loggers: ftlog (233.98 ns) and spdlog-rs (244.50 ns) were as fast in the same run
- You are on tracing: fast_log is a log backend and does not record spans

## How it is fast

The log call pushes a record onto a crossbeam channel; a dispatcher thread drains it in batches and broadcasts each batch to one background thread per appender, which formats and appends it to the file in one write. The calling thread does no I/O.

## What it costs

- Lines are written later by background threads; you must call log::logger().flush() before exit or lose what is queued
- An unbounded queue by default, or a bounded one that blocks the caller when full
- A dispatcher thread plus one thread per appender

## Problems with the evidence

- fast_log's README numbers compare with no other logger; the 85 ns run uses a custom appender whose do_logs does nothing
- The comparison with tracing was written and run by the author of spdlog-rs, a competing logger, who says they are 'not entirely familiar' with the other crates
- Measured on Windows only, for fast_log 1.7.7; the crate is now at 1.7.10 and switched internals to ArcSwap in August 2026
- The default channel is unbounded, so memory grows without limit if logging outpaces the writer; the benchmarks set chan_len to 1,000,000
- env_logger, the default for the log crate, is not in either comparison

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-05</summary>

> A log implementation for extreme speed, using Crossbeam/channel ,once Batch write logs,fast log date, Appender
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/README.md)

> * no flush(chan_len=1000000) benches/log.rs  ``` //MACOS(Apple M1MAX-32GB) test bench_log ... bench:          85 ns/iter (+/- 1,800)
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/README.md)

> * all log flush into file(chan_len=1000000) example/bench_test_file.rs  ``` //MACOS(Apple M1MAX-32GB) test bench_log ... bench:          323 ns/iter (+/- 0)
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/README.md)

> fn do_logs(&mut self, _records: &[FastLogRecord]) {             //nothing
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/benches/log.rs)

> /// the channel length,default None(Unbounded channel)
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/src/config.rs)

> uses `#![forbid(unsafe_code)]` 100% Safe Rust.
>
> — [github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a…](https://github.com/rbatis/fast_log/blob/8248ed002b0aa5c75c8550ab84dfd781d3a69ffe/README.md)

> The following results are generated on `Windows 10 64 bit` and `Intel i9-10900KF CPU @ 3.70GHz` with `cargo 1.92.0-nightly (f2932725b 2025-09-24)`.
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md)

> Disclaimer: I'm not entirely familiar with using the other Rust crates below
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md)

> name = "fast_log" version = "1.7.7" raw = """ test bench_1_file                     ...                   unavailable test bench_2_file_async               ... bench:         246.59 ns/iter (+/- 3,179.82)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_4_rotating_daily_async     ... bench:         206.69 ns/iter (+/- 653.65) test bench_5_level_off                ... bench:           0.20 ns/iter (+/- 0.02)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> name = "tracing" version = "0.1.41" raw = """ test bench_1_file               ... bench:       2,479.67 ns/iter (+/- 224.87) test bench_2_file_async         ... bench:         699.95 ns/iter (+/- 47.68)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_5_level_off          ... bench:           0.39 ns/iter (+/- 0.03)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_2_file_async         ... bench:         233.98 ns/iter (+/- 22.20)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_2_file_async         ... bench:         244.50 ns/iter (+/- 11.37)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> .chan_len(Some(1000000)),
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/fast_log/1-file-async.rs)

> fast_log = "=1.7.7"
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/Cargo.toml)

</details>
