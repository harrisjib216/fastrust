# ticklog (deferred binary logging)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Deferred binary logger for hot paths; 39-50x lower per-call latency than env_logger in its own benchmark, by moving formatting to a background thread.

| | |
|---|---|
| **Beats** | log with env_logger 0.11 formatting and writing synchronously, and tracing 0.1 with tracing-subscriber 0.3's fmt layer and a tracing-appender non-blocking writer, both discarding output (ticklog's own benchmark, July 2026); slog with slog-async in the same run |
| **Claimed result** | ticklog README: '5–7 ns per call, over 30x faster than general-purpose loggers'. Per-call latency p50, ticklog vs env_logger vs slog vs tracing. Apple M4: one_u64 5.2 vs 231 vs 274 vs 386 ns, one_str 5.9 vs 232 vs 269 vs 425 ns, mixed 7.0 vs 307 vs 454 vs 458 ns. Intel Xeon 6982P-C: one_u64 8.6 vs 370 vs 499 vs 837 ns, one_str 8.4 vs 371 vs 453 vs 854 ns, mixed 9.9 vs 491 vs 686 vs 937 ns. Cross-language run on the Xeon: ticklog 7.6, 7.8, 8.4 ns vs C++ NanoLog 7.6, 7.6, 7.7 ns. Ratios: 44x, 39x and 44x below env_logger on the M4 and 43x, 44x and 50x on the Xeon; 74x, 72x and 65x below tracing on the M4 and 97x, 102x and 95x on the Xeon (derived from page data) |
| **Workload** | Single-threaded criterion loop of one info-level log call with one u64, one string, or a u64, f64 and string. ticklog: default configuration (drop when the 1 MB per-thread ring is full) into a sink that discards lines. env_logger: synchronous formatting to an io::sink pipe target. tracing: tracing_subscriber::fmt() writing through tracing_appender::non_blocking to io::sink. slog: slog_async into slog::Discard. All loggers accept the call and discard the output. |
| **Metric** | latency |
| **Hardware** | Apple M4 at 4.4 GHz; Intel Xeon 6982P-C (Granite Rapids) at 3.9 GHz |
| **OS** | macOS 15 (M4); Ubuntu 24.04 (Xeon) |
| **Toolchain** | cargo bench (criterion 0.5, 200 samples) on the stable channel per rust-toolchain.toml; rustc version not stated; ticklog 0.1.0 to 0.1.1, env_logger 0.11, tracing-subscriber 0.3, tracing-appender 0.2.5+ resolved without a lockfile |
| **Measured** | 2026-07-15 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any std target; tuned for x86-64 Linux and Apple silicon; MSRV 1.85 |
| **Install** | cargo add ticklog |
| **Links** | [repository](https://github.com/tensorbinge/ticklog) · [documentation](https://docs.rs/ticklog) · [benchmark](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md) |

## Verdict

The 'over 30x' holds in ticklog's own numbers for the cost on the calling thread: 39x to 50x below env_logger and 65x to 102x below tracing on an Apple M4 and an Intel Xeon. But ticklog only copies arguments into a per-thread ring buffer and leaves formatting to a background thread, while env_logger formats and writes on the calling thread and tracing formats there before its hand-off, so much of the gap is work moved to another core, not removed. No other deferred-formatting Rust logger is in the comparison.

**Why tier A:** Public criterion benchmarks for all four loggers with the CPU, clock and OS stated for both machines and a stable-channel toolchain file; first-party, with no rustc version and no lockfile, so dependency versions are not pinned.

## Use it when

- Latency-critical threads (trading, real-time control, packet processing) where tens of nanoseconds per log call matter and a core can be spared for the drain thread
- You log many events whose arguments are plain numbers and short strings

## Skip it when

- You need every record: the default backpressure drops records silently when a thread's 1 MB buffer is full, and Block mode spins the caller instead
- You need structured fields, spans or the log/tracing ecosystem: ticklog is its own macro set, not a log or tracing backend
- Total CPU per record matters more than the calling thread's latency: the formatting still happens, on the drain thread

## How it is fast

A log call checks the level, takes a raw timestamp counter, and copies a reference to the static format string and the raw argument values into a compact binary record in the calling thread's own lock-free ring buffer, then returns. A background drain thread decodes each record, formats the text and timestamp, and writes it to the sink. Nothing is allocated, formatted or written on the calling thread; the same design as C++'s NanoLog, which it matched within 10% in the authors' cross-language run.

## What it costs

- Records can be lost under sustained bursts with the default Drop policy
- A dedicated drain thread, which should be pinned away from the hot threads for the quoted numbers
- Young crate (first release July 2026) with its own macros and sinks; rotation and compression come from wrapping other crates' writers

## Problems with the evidence

- First-party benchmark written to show ticklog ahead of all three Rust loggers; the same tables are the only numbers for slog in this catalog
- The loggers do different work on the calling thread: ticklog copies raw arguments, slog-async copies a record into a channel, tracing formats then hands bytes to a background writer, env_logger formats and writes synchronously; none writes to a real file or terminal
- The ticklog runs use the default Backpressure::Drop with a sink that discards lines, and the benchmark does not report how many records were dropped when the drain thread fell behind
- Measured on ticklog 0.1.0 to 0.1.1; 0.1.2 (September 2026) adds thread id and name to every record and the tables were not rerun
- Called p50 in the README, but criterion reports the median of per-sample averages over batches of calls, so single-call tail latency is not shown; multi-thread scaling and throughput benchmarks exist with no published results
- No other Rust logger that defers formatting (fast_log, ftlog, spdlog-rs's async sink) is in the comparison

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> 5–7 ns per call, over 30x faster than general-purpose loggers
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> Log calls run exclusively on the calling thread's hot path: check the level, encode a compact binary record into that thread's private lock-free buffer, and return. A background drain thread does the rest: decoding, formatting, timestamping, and writing each record, keeping all of that cost off the calling thread.
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> Per-call latency (p50). Lower is better.
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | one_u64 | `info!("x={}", 42u64)`                             | | one_str | `info!("{}", "hello world")`                       | | mixed   | `info!("{} {} {}", 42u64, 3.14159, "hello world")` |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> **Mac M4** (Apple M4, 4.4 GHz, macOS 15):
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | **ticklog** | **5.2 ns** | **5.9 ns** | **7.0 ns** | | env_logger  |     231 ns |     232 ns |     307 ns | | slog        |     274 ns |     269 ns |     454 ns | | tracing     |     386 ns |     425 ns |     458 ns |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> **Granite Rapids** (Intel Xeon 6982P-C, 3.9 GHz, Ubuntu 24.04):
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | **ticklog** | **8.6 ns** | **8.4 ns** | **9.9 ns** | | env_logger  |     370 ns |     371 ns |     491 ns | | slog        |     499 ns |     453 ns |     686 ns | | tracing     |     837 ns |     854 ns |     937 ns |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | nanolog     | C++      |     7.6 ns |     7.6 ns |     7.7 ns | | **ticklog** | **Rust** | **7.6 ns** | **7.8 ns** | **8.4 ns** |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> Granite Rapids bare metal, identical protocol (BATCH=1000, RDTSC). All numbers p50, single thread.
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | `backpressure`    | What a logging thread does when its buffer is full.                             | `Backpressure::Drop`    |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> `Backpressure::Drop` discards the record and returns immediately, never blocking the caller. `Backpressure::Block` spins until space frees up: it never drops records but burns CPU while the buffer stays full.
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> pub(crate) const RING_SIZE: usize = 1_048_576; // 1 MB
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/src/ring.rs)

> let guard = ticklog::configure! {         sink: NullSink,         max_level: Level::Trace,         drain_affinity: drain_affinity,     }
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_baseline.rs)

> .target(env_logger::Target::Pipe(sink))
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_env_logger.rs)

> let (non_blocking, _guard) = tracing_appender::non_blocking(io::sink());     let subscriber = tracing_subscriber::fmt()
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_tracing.rs)

> channel = "stable"
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/rust-toolchain.toml)

> env_logger = "0.11"
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/Cargo.toml)

> - Thread metadata in every record: the id and name of the thread that logged it.
>
> — [github.com/tensorbinge/ticklog/blob/87980d443f7ab1864fabcc8f57a45e0…](https://github.com/tensorbinge/ticklog/blob/87980d443f7ab1864fabcc8f57a45e095a2a1e20/CHANGELOG.md)

</details>
