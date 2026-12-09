# rust-loguru

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Loguru-style logging API for Rust; its speed lead over log and tracing comes from benchmarking a handler that discards records unformatted.

| | |
|---|---|
| **Beats** | log with env_logger, and tracing with tracing-subscriber's fmt layer, both writing to io::sink |
| **Claimed result** | Per call at DEBUG with a 10-element payload: rust-loguru 161.89 ns, log (env_logger) 416.89 ns, tracing 597.46 ns, slog 3.11 ns; README summary: loguru 160-180 ns vs log and tracing 400-650 ns. File rotation: rust-loguru 48.05 ms, log4rs 32.73 ms, tracing 16.65 ms, slog 7.08 ms |
| **Workload** | Emit one log record per iteration at DEBUG, INFO or ERROR with payloads of 5 to 10,000 elements, single and multi-threaded; plus writing and rotating log files |
| **Metric** | time per call (ns), throughput (elements/s) |
| **Last commit** | 2025-05-12 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add rust-loguru |
| **Links** | [repository](https://github.com/j-raghavan/rust-loguru) · [documentation](https://docs.rs/rust-loguru) · [benchmark](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md) |

## Verdict

The 160-180 ns per call that puts rust-loguru 'significantly faster than log and tracing' (400-650 ns) is measured with a NullHandler whose handle() returns Ok(()) without formatting the record, while env_logger and tracing-subscriber each format every message before writing it to io::sink. The comparison times formatting against no formatting. Where all libraries do real output, file rotation, rust-loguru is the slowest at 48.05 ms against 16.65 ms for tracing. The results table also mixes units (for example 1.02 ns for log at DEBUG_1000 next to 984.46 Kelem/s).

**Why tier C:** First-party criterion benches and a results report in the repository; no hardware or rustc version, and the bench setup is not like-for-like.

## Use it when

- You want Python Loguru-style ergonomics (levels such as SUCCESS, context helpers, panic hook) in Rust

## Skip it when

- You chose it for speed: the published comparison is not like-for-like
- Heavy file logging with rotation: it was the slowest library tested

## How it is fast

In the benchmark it is not doing the same work: records go to a NullHandler that drops them, while the log and tracing setups format each record before discarding the bytes.

## What it costs

- Small single-author crate compared with log and tracing ecosystems

## Problems with the evidence

- NullHandler skips formatting; baselines format
- Unit labels in the results table are inconsistent
- No hardware or toolchain stated

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> loguru consistently performs well (160-180 ns), significantly faster than log and tracing
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/README.md)

> log and tracing show higher execution times (400-650 ns)
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/README.md)

> loguru is slowest at 48.05ms
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/README.md)

> | Library | DEBUG_10 (Mean) | DEBUG_10 (Throughput) |
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> | slog    | 3.11 ns         | 321.75 Melem/s
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> | loguru  | 161.89 ns       | 6.18 Melem/s
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> | log     | 416.89 ns       | 2.40 Melem/s           | 489.20 ns        | 2.04 Melem/s            | 1.02 ns           | 984.46 Kelem/s           |
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> | tracing | 597.46 ns       | 1.67 Melem/s
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> | slog    | 7.08 ms             | 1.41 Melem/s               | | tracing | 16.65 ms            | 600.60 Kelem/s             | | log4rs  | 32.73 ms            | 305.49 Kelem/s             | | loguru  | 48.05 ms            | 208.13 Kelem/s             |
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benchmark_result.md)

> logger.add_handler(new_handler_ref(NullHandler::new(level.into())));
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benches/basic_logging_benchmark.rs)

> .target(env_logger::Target::Pipe(Box::new(sink())))
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benches/basic_logging_benchmark.rs)

> let _ = tracing_subscriber::fmt()         .with_max_level(level)         .with_writer(sink)
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/benches/basic_logging_benchmark.rs)

> fn handle(&self, _record: &Record) -> Result<(), HandlerError> {         Ok(())     }
>
> — [github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef8…](https://github.com/j-raghavan/rust-loguru/blob/13c153b97d09b833024702f39ef816e2937d0d31/src/handler/mod.rs)

</details>
