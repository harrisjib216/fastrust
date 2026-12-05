# spdlog-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> spdlog-style logger whose 12x lead over tracing for file logging is buffered vs unbuffered writes; async to async it is 2.9x, and slower with logging off.

| | |
|---|---|
| **Beats** | tracing 0.1.41 with tracing-subscriber 0.3.20's fmt subscriber writing through tracing-appender 0.2.3 (a plain rolling file appender, or its non_blocking writer for the async case), as of September 2025. env_logger was not measured. |
| **Claimed result** | README: 'Very fast'. File, synchronous: spdlog-rs 0.5.0 201.82 ns per message (170.79 ns with the flexible-string feature) vs tracing 2,479.67 ns; daily rotating file 200.50 vs 2,473.01 ns. File, async: 244.50 ns vs 699.95 ns for tracing-appender's non_blocking writer. Level off: 1.37 ns vs 0.39 ns for tracing. Ratios: 12.3x (14.5x with flexible-string) synchronous, 2.9x async, and 3.5x slower with the level off (derived from page data). |
| **Workload** | One info-level call per iteration with a fixed static message (no arguments), single thread, libtest #[bench]. Sync cases log to a file (single, size-rotating or daily-rotating); async cases hand the record to a background thread that writes the file; level-off cases filter the call out. |
| **Metric** | latency |
| **Hardware** | Intel Core i9-10900KF @ 3.70 GHz |
| **OS** | Windows 10 64-bit |
| **Toolchain** | cargo 1.92.0-nightly (2025-09-24), cargo +nightly bench with the default bench profile (no LTO stated) |
| **Measured** | 2025-09 |
| **Last commit** | 2026-08-30 |
| **Platforms** | Any std target; journald sink on Linux, OutputDebugStringW sink on Windows; MSRV 1.71 |
| **Install** | cargo add spdlog-rs (the log feature adds a proxy for the log crate's macros) |
| **Links** | [repository](https://github.com/SpriteOvO/spdlog-rs) · [documentation](https://docs.rs/spdlog-rs) · [benchmark](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md) |

## Verdict

The 12x lead over tracing for synchronous file logging compares a buffered writer with an unbuffered one: spdlog-rs's FileSink is a BufWriter that is not flushed per message by default, while tracing-appender's file appender writes every event straight to the File. The like-for-like async test, where both sides hand records to a background writer thread over a queue that drops when full, is 2.9x. With the level filtered off, spdlog-rs is the slower one (1.37 vs 0.39 ns), and env_logger, the log crate's default, is not in the comparison.

**Why tier A:** Public benchmark code for every crate (spdlog/benches, run with just bench on nightly cargo) and the raw libtest output in results/data.toml, with the CPU, OS and cargo version stated. First-party: the spdlog-rs author wrote the benchmarks for the other crates too.

## Use it when

- You want an spdlog-style logger (patterns, rotating file sinks, async pool) and are not tied to the tracing ecosystem
- You log a lot to files and want buffered writes without wiring a BufWriter into tracing yourself

## Skip it when

- You use tracing's spans, structured fields or subscriber layers (OpenTelemetry, tokio-console): spdlog-rs is a logger, not a tracing subscriber
- Most of your log calls are filtered out: spdlog-rs measured 1.37 ns for a disabled call against 0.39 ns for tracing and 0.20 ns for most log-crate backends
- Losing the last few KB of logs on a crash or abort is unacceptable and you would have to flush every message anyway

## How it is fast

File sinks write through a BufWriter and flush only when the buffer fills or a flush level is set, so most log calls are a format into memory and no system call. Patterns can be compiled at build time, the optional flexible-string feature formats into the flexible-string crate's buffer instead of a String (with unsafe code), and AsyncPoolSink moves the write to a thread pool.

## What it costs

- Buffered file sinks lose unflushed lines if the process aborts unless you set a flush level or period
- A separate API from log and tracing; the log feature bridges log's macros, but tracing spans are not supported
- The faster flexible-string feature contains unsafe code

## Problems with the evidence

- First-party: the author wrote the benchmark code for tracing, slog and the other crates and says they are 'not entirely familiar' with them
- The synchronous gap mixes in buffering: spdlog-rs's FileSink wraps a BufWriter and the default flush level is off, while tracing-appender's RollingFileAppender holds a plain File, so each tracing event is a write system call; tracing behind a BufWriter was not measured
- Measured on Windows, where a write system call per message costs more than on Linux; no Linux numbers are published
- env_logger, the default for the log crate, is not in the comparison; fern, log4rs and flexi_logger (log backends) are, at 1,172.30 to 2,931.94 ns for synchronous file logging
- spdlog-rs's async test uses the DropIncoming overflow policy, and tracing-appender's non_blocking writer is lossy by default, so both can drop messages under load and dropped calls still count as iterations
- tracing-subscriber's fmt subscriber is used with its defaults (timestamp, level, target, ANSI colours on); the formats are not identical
- Results are for spdlog-rs 0.5.0 and are only published as raw libtest output and SVG charts; the crate is now at 0.5.3

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-05</summary>

> Very fast (see [Benchmarks]).
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/README.md)

> The following results are generated on `Windows 10 64 bit` and `Intel i9-10900KF CPU @ 3.70GHz` with `cargo 1.92.0-nightly (f2932725b 2025-09-24)`.
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md)

> Disclaimer: I'm not entirely familiar with using the other Rust crates below
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md)

> test bench_1_file               ... bench:         201.82 ns/iter (+/- 10.63) test bench_2_file_async         ... bench:         244.50 ns/iter (+/- 11.37)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_4_rotating_daily     ... bench:         200.50 ns/iter (+/- 9.47) test bench_5_level_off          ... bench:           1.37 ns/iter (+/- 0.13)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> features = ["flexible-string"] raw = """ test bench_1_file               ... bench:         170.79 ns/iter (+/- 10.30)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> name = "tracing" version = "0.1.41" raw = """ test bench_1_file               ... bench:       2,479.67 ns/iter (+/- 224.87) test bench_2_file_async         ... bench:         699.95 ns/iter (+/- 47.68)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_4_rotating_daily     ... bench:       2,473.01 ns/iter (+/- 244.29) test bench_5_level_off          ... bench:           0.39 ns/iter (+/- 0.03)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_1_file               ... bench:       1,172.30 ns/iter (+/- 73.46)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_1_file               ... bench:       2,931.94 ns/iter (+/- 201.13)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> tracing-subscriber = "=0.3.20" tracing-appender = "=0.2.3"
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/Cargo.toml)

> tracing_appender::rolling::never(&*common::BENCH_LOGS_PATH, "file.log"),
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/tracing.rs)

> let (non_blocking, _guard) = tracing_appender::non_blocking(file_appender);
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/tracing.rs)

> .overflow_policy(OverflowPolicy::DropIncoming)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/spdlog-rs/spdlog-rs.rs)

> file: Mutex<BufWriter<File>>,
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/src/sink/file_sink.rs)

> | [flush_level_filter] | [`LevelFilter::Off`]        |
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/src/logger.rs)

> `flexible-string` improves the performance of formatting records, however //!    it contains unsafe code.
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/src/lib.rs)

> cargo +nightly bench --features 'multi-thread runtime-pattern serde_json log' {{ ARGS }}
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/justfile)

> writer: RwLock<File>,
>
> — [docs.rs/tracing-appender/0.2.3/src/tracing_appender/rolling.rs.html](https://docs.rs/tracing-appender/0.2.3/src/tracing_appender/rolling.rs.html)

> If [`NonBlocking`][non-blocking] is lossy, it will drop spans/events at capacity.
>
> — [docs.rs/tracing-appender/0.2.3/src/tracing_appender/non_blocking.rs…](https://docs.rs/tracing-appender/0.2.3/src/tracing_appender/non_blocking.rs.html)

> is_lossy: true,
>
> — [docs.rs/tracing-appender/0.2.3/src/tracing_appender/non_blocking.rs…](https://docs.rs/tracing-appender/0.2.3/src/tracing_appender/non_blocking.rs.html)

</details>
