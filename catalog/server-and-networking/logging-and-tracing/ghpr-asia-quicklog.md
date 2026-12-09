# quicklog (deferred-formatting logger)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Single-threaded logger that defers formatting and I/O to flush!(), cutting call-site latency to about 100 ns where formatting tracing takes about 22 µs.

| | |
|---|---|
| **Beats** | tracing with tracing-subscriber fmt and a tracing-appender non-blocking writer, and delog |
| **Claimed result** | "almost 200x faster than tracing and delog for large structs": vector of 10 large structs quicklog 104.14 ns vs tracing 22.423 µs and delog 21.589 µs; single struct with 100 array elements 62.436 ns vs 2.6572 µs and 2.7683 µs; small struct 28.619 ns vs 629.91 µs and 721.19 µs |
| **Workload** | One info! call logging a Debug-formatted struct (10 large structs, one 100-element struct, or a small struct of primitives), writers and flushers are no-ops |
| **Metric** | call-site latency per log call (criterion estimate) |
| **Hardware** | 2020 M1 MacBook Air, 16 GB RAM (the README says "16 core") |
| **OS** | macOS |
| **Toolchain** | Rust 1.72 (rust-toolchain.toml) |
| **Last commit** | 2024-03-08 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add quicklog |
| **Links** | [repository](https://github.com/ghpr-asia/quicklog) · [documentation](https://docs.rs/quicklog) · [benchmark](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md) |

## Verdict

The numbers measure call-site latency only: quicklog copies the arguments and defers formatting and I/O to an explicit flush, while the tracing setup formats each event on the calling thread, so "almost 200x faster" (104.14 ns vs 22.423 µs for a vector of 10 large structs) is not end-to-end logging cost. The small-struct row (28.619 ns vs 629.91 µs for tracing) is about 22,000x (derived from page data) and out of line with the other rows, which suggests a units or setup error.

**Why tier C:** First-party criterion results with the benchmark code in the repository and the machine named; no build flags or date in the README (the repository pins Rust 1.72 in rust-toolchain.toml).

## Use it when

- Hot-path latency matters more than total logging cost (trading, low-latency services)
- You can call flush! regularly off the critical path

## Skip it when

- You need tracing spans, structured fields, or its ecosystem of subscribers
- Logs must be written promptly even if the process crashes before a flush

## How it is fast

Log macros copy the arguments into a preallocated buffer and record a timestamp; formatting and writing happen later when flush!() runs, ideally on another thread.

## What it costs

- Arguments must be cloned or serialized into the buffer at the call site
- Single-threaded design: flushing is manual

## Problems with the evidence

- Compares deferred logging with tracing formatting inline; total CPU per log line is not measured
- The tracing small-struct row in microseconds looks like a units or setup error
- The benchmarks install the global tracing subscriber with try_init in each function, so only the first call installs it
- Numbers from 2023; the crate has been quiet since March 2024

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Fast single-threaded logging framework, almost 200x faster than `tracing` and `delog` for large structs.
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> Flushing is deferred until `flush!()` macro is called.
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> Measurements are made on a 2020 16 core M1 Macbook Air with 16 GB RAM.
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | quicklog | **103.76 ns** | **104.14 ns** | **104.53 ns** |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | tracing  | 22.336 µs     | 22.423 µs     | 22.506 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | delog    | 21.528 µs     | 21.589 µs     | 21.646 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> ### Logging a single struct with 100 array elements
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> ### Logging a struct with a vector of 10 large structs
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | quicklog | **61.399 ns** | **62.436 ns** | **63.507 ns** |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | tracing  | 2.6501 µs     | 2.6572 µs     | 2.6646 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | delog    | 2.7610 µs     | 2.7683 µs     | 2.7761 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | quicklog | **28.561 ns** | **28.619 ns** | **28.680 ns** |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | tracing  | 627.79 µs     | 629.91 µs     | 632.06 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> | delog    | 719.54 µs     | 721.19 µs     | 722.96 µs     |
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/README.md)

> // error can just be due to the subscriber already being init in prev bench run, so we ignore it
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/quicklog/benches/quicklog_benchmark.rs)

> let (non_blocking, guard) = tracing_appender::non_blocking(NoopWriter {});
>
> — [github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf…](https://github.com/ghpr-asia/quicklog/blob/914cb6d402d722e8f2ffa3d3fc68a4cf4323cabc/quicklog/benches/quicklog_benchmark.rs)

</details>
