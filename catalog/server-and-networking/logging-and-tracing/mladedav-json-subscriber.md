# json-subscriber (JSON layer for tracing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Drop-in JSON logging layer for tracing; in its own Criterion runs spans and events cost 48%-89% less time than tracing-subscriber's JSON formatter.

| | |
|---|---|
| **Beats** | tracing-subscriber's fmt subscriber with .json() (the same benchmark built with --cfg bench_tracing_baseline) |
| **Claimed result** | Criterion, json-subscriber v0.1.1 vs tracing-subscriber JSON baseline: new_span/single_thread/1 188.37 ns, change -52.213% (throughput +109.26%); new_span/multithreaded/1 5.1833 µs, -77.920%; event/root/single_threaded/1 498.85 ns, -58.270%; event/multi-parent/multithreaded/50 272.25 µs, -88.884%. That is 2.1x to 9.0x faster (derived from page data) |
| **Workload** | tracing benchmarks writing to a sink: creating spans and emitting events (root, with a unique or shared parent, with multiple parents) single-threaded and across threads, 1, 10 and 50 per iteration |
| **Metric** | time |
| **Toolchain** | cargo bench (Criterion), baseline built with RUSTFLAGS='--cfg bench_tracing_baseline'; rustc version not stated |
| **Measured** | 2024-06 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add json-subscriber |
| **Links** | [repository](https://github.com/mladedav/json-subscriber) · [documentation](https://docs.rs/json-subscriber) · [benchmark](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md) |

## Verdict

In Criterion runs against tracing-subscriber's JSON formatter, creating spans took 48% to 52% less time single-threaded and 73% to 78% less multithreaded, and emitting events 57% to 89% less, the largest gain with many parent spans across threads. The numbers are for v0.1.1 (June 2024) and have not been re-run for 0.3.

**Why tier C:** First-party; the benchmark and the switch to the baseline are in the repository, but no hardware, OS or rustc version is given.

## Use it when

- You emit structured JSON logs through tracing at high volume, especially with nested spans across many threads
- You want tracing-subscriber's JSON output shape plus OpenTelemetry trace and span IDs or custom data in each line

## Skip it when

- Logging is not on a hot path: the absolute savings are hundreds of nanoseconds to microseconds per event
- You need exact byte-for-byte compatibility with tracing-subscriber's JSON output in every configuration

## How it is fast

tracing-subscriber's JSON formatter re-serializes each span's fields into a JSON string stored in the span's extensions and parses that string back with serde_json when it writes an event inside the span. json-subscriber serializes each span's fields once into a shared Arc<str> and splices that pre-serialized JSON into every event line that includes the span, so events inside spans skip the parse and re-serialization.

## What it costs

- A separate, smaller crate than tracing-subscriber, maintained by one author

## Problems with the evidence

- Results are for v0.1.1 (June 2024); the crate is now 0.3.1 and the comparison has not been republished
- No hardware, OS or toolchain stated; output goes to a sink, so I/O and formatting of real writers are excluded

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> RUSTFLAGS='--cfg bench_tracing_baseline' cargo bench -- --save-baseline tracing-subscriber
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> #### v0.1.1
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> new_span/single_thread/1                         time:   [187.69 ns 188.37 ns 189.08 ns]                         thrpt:  [5.2888 Melem/s 5.3086 Melem/s 5.3279 Melem/s]                  change:                         time:   [-52.385% -52.213% -52.015%] (p = 0.00 < 0.05)                         thrpt:  [+108.40% +109.26% +110.02%]
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> new_span/multithreaded/1                         time:   [5.0995 µs 5.1833 µs 5.2690 µs]
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> time:   [-78.716% -77.920% -77.127%] (p = 0.00 < 0.05)
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> event/root/single_threaded/1                         time:   [497.48 ns 498.85 ns 500.33 ns]
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> time:   [-58.535% -58.270% -57.920%] (p = 0.00 < 0.05)
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> event/multi-parent/multithreaded/50                         time:   [268.57 µs 272.25 µs 275.93 µs]
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> time:   [-89.114% -88.884% -88.642%] (p = 0.00 < 0.05)
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/docs/benchmark.md)

> let collector = tracing_subscriber::fmt::Subscriber::builder()         .json()
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/benches/tracing_subscriber.rs)

> This crate strives to be faster than `tracing_subscriber`.
>
> — [github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f5…](https://github.com/mladedav/json-subscriber/blob/0f64b9016b0441ae4dc73f31f56330cb31f09c6a/README.md)

</details>
