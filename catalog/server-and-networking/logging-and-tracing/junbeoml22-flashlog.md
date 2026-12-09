# FlashLog (async logger, against tracing, slog, fern, ftlog and fast_log)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Lazy async logger with 30-40 ns caller-side cost; its 100x lead over tracing is against a synchronous file writer.

| | |
|---|---|
| **Beats** | tracing with tracing-subscriber writing through a blocking tracing-appender RollingFileAppender, plus slog, fern, ftlog and fast_log file loggers |
| **Claimed result** | Ryzen 7 7700, caller-side ns/message: flashlog 30 ns (i32) / 40 ns (struct) vs ftlog 260/480 ns, slog 250/452 ns, tracing 4,003/4,258 ns |
| **Workload** | Logging 500,000 messages (an i32 or an 80-byte struct) in a tight loop, 5 repetitions with a 2 s sleep between them |
| **Metric** | average time per log call on the calling thread |
| **Hardware** | AMD Ryzen 7 7700; Intel Core i5-14400F |
| **Measured** | 2024-09 |
| **Last commit** | 2026-01-31 |
| **Platforms** | Any platform with std threads |
| **Install** | cargo add flashlog |
| **Links** | [repository](https://github.com/JunbeomL22/flashlog) · [documentation](https://docs.rs/flashlog) · [benchmark](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/README.md) |

## Verdict

The README table times only the calling thread: 30 ns per message for FlashLog vs 4,003 ns for tracing on a Ryzen 7 7700 (i32 payload), and 40 ns vs 452 ns (slog) or 480 ns (ftlog) for an 80-byte struct. FlashLog hands an unformatted value to a logger thread pinned to its own core and serialises it later, while the tracing harness formats each event and writes it to the file synchronously through RollingFileAppender, without the non_blocking writer tracing-appender provides for this use. So the 100x gap against tracing is synchronous-vs-asynchronous, not equivalent work; against the other asynchronous loggers (ftlog, fast_log and slog through slog-async) the caller-side gain is about 8-14x (derived from page data). End-to-end throughput, flush latency and output format are not compared, and the numbers are from August-September 2024.

**Why tier C:** First-party; per-logger example programs are public and the CPUs are named, but timing is caller-side only, versions are not pinned and the harnesses are configured differently.

## Use it when

- Latency-sensitive hot paths (e.g. trading) where only the caller-side cost of a log call matters and a spare core is available

## Skip it when

- You need tracing spans, the log ecosystem or human-readable formats
- No core can be dedicated to the logger thread

## How it is fast

The log macro clones the value into a lock-free queue and returns; a logger thread pinned to a dedicated core does timestamping, JSON serialisation and buffered file writes.

## What it costs

- Values must be Clone + Serialize; JSON output only

## Problems with the evidence

- tracing was measured with a blocking file writer, not tracing-appender::non_blocking
- Caller-side time only; no throughput or drop/flush behaviour measured
- Messages are cloned and serialised as JSON on the logger thread

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Print 500,000 logs. Perform the test 5 times. Before each test, sleep for 2 seconds, then print a warm-up message, and then continuously print 500,000 messages.
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/README.md)

> ### Test machine: Ryzen 7 7700, 3.8 Ghz | Logger    | i32           | 80 byte struct  | | --------- | ------------- | --------------- | | flashlog  | 30 ns         | 40 ns           | | ftlog     | 260 ns        | 480 ns          | | fast_log  | 410 ns        | 358 ns          | | slog      | 250 ns        | 452 ns          | | fern      | 3,813 ns      | 3,962 ns        | | tracing   | 4,003 ns  …
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/README.md)

> "date":"20240915"
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/README.md)

> let file_appender = RollingFileAppender::new(Rotation::DAILY, "logs", "i32.log");
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/examples/tracing/src/main.rs)

> .with(fmt::Layer::new().with_writer(file_appender).with_ansi(false));
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/examples/tracing/src/main.rs)

> .with_logger_core(0)
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/examples/flashlog/src/main.rs)

> Most evaluations are performed in the logger thread, resulting in exceptional performance.
>
> — [github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99e…](https://github.com/JunbeomL22/flashlog/blob/854ea52389a77cd3f78e08c68ddc99eb135fb430/README.md)

</details>
