# slog (structured logging, with the slog-async drain)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0 OR MIT OR Apache-2.0` · 🟢 active

> Structured logging built from composable drains; 1.4-1.9x faster per call than tracing's fmt subscriber on a Xeon, but slower than env_logger.

| | |
|---|---|
| **Beats** | tracing 0.1 with tracing-subscriber 0.3's fmt layer and a tracing-appender non-blocking writer; log with env_logger 0.11 writing synchronously; both discarding output (ticklog's benchmark, July 2026) |
| **Claimed result** | slog README: 'great performance (I have NOT done any comparison'. slog wiki: one optimisation took a microbenchmark 'from 6ns to 2ns'. ticklog README, per-call latency p50: Intel Xeon 6982P-C, slog vs tracing vs env_logger: one_u64 499 vs 837 vs 370 ns, one_str 453 vs 854 vs 371 ns, mixed 686 vs 937 vs 491 ns. Apple M4: one_u64 274 vs 386 vs 231 ns, one_str 269 vs 425 vs 232 ns, mixed 454 vs 458 vs 307 ns. Ratios: slog 1.68x, 1.89x and 1.37x faster than tracing on the Xeon and 1.41x, 1.58x and 1.01x on the M4; 1.35x, 1.22x and 1.40x slower than env_logger on the Xeon and 1.19x, 1.16x and 1.48x on the M4 (derived from page data) |
| **Workload** | Single-threaded criterion loop of one info-level log call with one u64, one string, or a u64, f64 and string. slog: a Logger over slog_async::Async with a 1,048,576-entry channel into slog::Discard. tracing: tracing_subscriber::fmt() writing through tracing_appender::non_blocking to io::sink. env_logger: synchronous formatting to an io::sink pipe target. All loggers set to accept the call; output is discarded. |
| **Metric** | latency |
| **Hardware** | Intel Xeon 6982P-C (Granite Rapids) at 3.9 GHz; Apple M4 at 4.4 GHz |
| **OS** | Ubuntu 24.04 (Xeon); macOS 15 (M4) |
| **Toolchain** | cargo bench (criterion 0.5) on stable Rust; rustc version not stated; slog 2.7+, slog-async 2.8+, tracing-subscriber 0.3, tracing-appender 0.2.5+ and env_logger 0.11 resolved without a lockfile |
| **Measured** | 2026-07-15 |
| **Last commit** | 2026-05-31 |
| **Platforms** | Any std target; MSRV 1.61 |
| **Install** | cargo add slog slog-async (plus a drain such as slog-term or slog-json) |
| **Links** | [repository](https://github.com/slog-rs/slog) · [documentation](https://docs.rs/slog) · [benchmark](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md) |

## Verdict

slog's README cites 'great performance' while saying its author has not compared it with anything. The one recent third-party run has slog behind slog-async 1.4x to 1.9x faster per call than tracing on an Intel Xeon (1.0x to 1.6x on an Apple M4), but 1.2x to 1.5x slower than env_logger on both machines. It is faster than one default, not the other, and the README itself now points new users to tracing.

**Why tier B:** Measured by the author of ticklog, an unrelated logging crate, with public criterion benchmarks and the CPU, clock and OS stated; rustc version not stated and dependency versions not locked. slog's own performance notes are first-party and unmeasured against other crates.

## Use it when

- You already use slog's structured key-value model and contextual child loggers, and want lower per-call cost than tracing's fmt subscriber
- Hot paths log many events and you can hand output to slog-async's background thread

## Skip it when

- You are on log with env_logger: it was 1.2-1.5x faster per call in the same run
- You need spans, async-aware context or the tracing ecosystem (OpenTelemetry, tokio-console): slog's own README recommends checking tracing first
- Per-call latency in nanoseconds matters: dedicated binary loggers such as ticklog, fast_log or ftlog measured far lower

## How it is fast

Drains are composed through generics, so filters and formatters are statically dispatched. Each call builds a Record on the stack that points to per-call-site static data and keeps the message as unformatted fmt::Arguments until a drain needs it, and trace and debug statements are compiled out of release builds by default. With slog-async the calling thread serializes the record into a channel message and a background thread does the output.

## What it costs

- A separate ecosystem from log and tracing; bridging to them goes through slog-stdlog or slog-scope
- slog-async drops or blocks when its channel fills, depending on the overflow strategy you choose
- The project describes itself as mature and stable rather than evolving; new integrations target tracing first

## Problems with the evidence

- The only numbers come from ticklog's README, a competitor's benchmark whose purpose is to show ticklog ahead of all three
- The three baselines do different work on the calling thread: env_logger formats and writes synchronously, tracing formats then hands bytes to a background writer, slog-async copies the record into a channel; none of them writes to a real file or terminal
- Without a lockfile the exact slog, tracing and env_logger versions are not recorded; rustc version not stated
- Single-threaded p50 latency; ticklog also has multi-thread scaling and throughput benchmarks for these loggers but publishes no results for them
- slog's own '6ns to 2ns' figure in its wiki is a slog v1 microbenchmark of one optimisation, not a comparison with another logger

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> * great performance (I have NOT done any comparison, but `slog`'s performance   is very good).
>
> — [github.com/slog-rs/slog/blob/7d5ce8b556cdad9bc931a45748e4f1e0d5d52f…](https://github.com/slog-rs/slog/blob/7d5ce8b556cdad9bc931a45748e4f1e0d5d52fca/README.md)

> Please check [tracing](https://github.com/tokio-rs/tracing) and see if it is more suitable for your use-case. It seems that it is already a go-to logging/tracing solution for Rust.
>
> — [github.com/slog-rs/slog/blob/7d5ce8b556cdad9bc931a45748e4f1e0d5d52f…](https://github.com/slog-rs/slog/blob/7d5ce8b556cdad9bc931a45748e4f1e0d5d52fca/README.md)

> It's a big improvement, taking microbenchmark from 6ns to 2ns.
>
> — [raw.githubusercontent.com/wiki/slog-rs/slog/What-makes-slog-fast.md](https://raw.githubusercontent.com/wiki/slog-rs/slog/What-makes-slog-fast.md)

> **This has been written for slog v1. Some slog v2 details are slightly different but attention to performance is the same.
>
> — [raw.githubusercontent.com/wiki/slog-rs/slog/What-makes-slog-fast.md](https://raw.githubusercontent.com/wiki/slog-rs/slog/What-makes-slog-fast.md)

> Per-call latency (p50). Lower is better.
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | one_u64 | `info!("x={}", 42u64)`                             | | one_str | `info!("{}", "hello world")`                       | | mixed   | `info!("{} {} {}", 42u64, 3.14159, "hello world")` |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> **Mac M4** (Apple M4, 4.4 GHz, macOS 15):
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | env_logger  |     231 ns |     232 ns |     307 ns | | slog        |     274 ns |     269 ns |     454 ns | | tracing     |     386 ns |     425 ns |     458 ns |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> **Granite Rapids** (Intel Xeon 6982P-C, 3.9 GHz, Ubuntu 24.04):
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> | env_logger  |     370 ns |     371 ns |     491 ns | | slog        |     499 ns |     453 ns |     686 ns | | tracing     |     837 ns |     854 ns |     937 ns |
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> Run with `cargo bench --bench latency_vs_baseline` (ticklog) and `cargo bench --bench latency_vs_<logger>` (others).
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/README.md)

> let drain = slog_async::Async::new(slog::Discard)         .chan_size(1_048_576)         .build()         .fuse();
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_slog.rs)

> let (non_blocking, _guard) = tracing_appender::non_blocking(io::sink());     let subscriber = tracing_subscriber::fmt()
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_tracing.rs)

> .target(env_logger::Target::Pipe(sink))
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/benches/cmp/latency/latency_vs_env_logger.rs)

> env_logger = "0.11"
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/Cargo.toml)

> slog-async = "2.8"
>
> — [github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd…](https://github.com/tensorbinge/ticklog/blob/7a814826c5fd4ff55aba9d7e7fd26bd996b3399f/Cargo.toml)

</details>
