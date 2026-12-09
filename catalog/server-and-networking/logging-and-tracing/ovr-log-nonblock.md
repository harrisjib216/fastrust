# log_nonblock

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> log facade backend that hands records to a writer thread, so the caller returns 12x sooner than with simple_logger, though total output time is only about 1.5x better.

| | |
|---|---|
| **Beats** | simple_logger 5.0 (synchronous stdout logger for the log facade, from which log_nonblock's formatting is derived) |
| **Claimed result** | Ten thousand 1 KB messages: caller-side logging time 0.017s vs 0.217s total for simple_logger (563.30 MB/sec vs 45.00 MB/sec); end to end including flush 0.147s and 68102.96 messages/sec vs 46079.12 messages/sec. |
| **Workload** | examples/blocking_test.rs: log 10,000 info! messages of 1 KB each to stdout, then flush; time the logging loop and the flush separately. |
| **Metric** | time; messages per second |
| **Toolchain** | cargo run --example (debug profile); rustc version not stated |
| **Last commit** | 2026-01-26 |
| **Platforms** | Platforms with std threads; writes to stdout or stderr |
| **Install** | cargo add log_nonblock |
| **Links** | [repository](https://github.com/ovr/log_nonblock) · [documentation](https://docs.rs/log_nonblock) · [benchmark](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/BENCH_RESULTS.md) |

## Verdict

The 0.017 s vs 0.217 s headline times only how long the caller spends handing messages to a channel; once the background thread has flushed everything the run takes 0.147 s against 0.217 s, about 1.5x. It is one run of an example built in the default debug profile.

**Why tier D:** First-party single run of an example program with no hardware, OS or toolchain stated, run via cargo run without --release.

## Use it when

- Latency-sensitive request paths that log to stdout and must not block when the consumer (a pipe, a container log driver) is slow

## Skip it when

- You need every message on disk before a crash: messages still in the channel are lost unless the logger is flushed
- Sustained logging faster than the writer thread drains: the bounded channel fills and log calls block on send again
- You already use tracing with tracing-appender's non-blocking writer, which does the same

## How it is fast

Formatted records go into a bounded crossbeam channel and a dedicated thread writes them to stdout or stderr, so the logging call does not wait on the write syscall or a slow pipe; simple_logger writes synchronously on the calling thread.

## What it costs

- An extra thread and an in-memory queue of pending records
- Messages are lost on abort or crash unless flushed

## Problems with the evidence

- The 12x figure is caller-side time only; flush adds 0.129 s and end-to-end speedup is about 1.5x (derived from page data)
- Single run of an example, built in debug mode via cargo run, no hardware stated
- Only simple_logger compared; no comparison with env_logger, fern or tracing-appender's non-blocking writer

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> `cargo run --example blocking_test simple_logger`
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/BENCH_RESULTS.md)

> Total time: 0.217s Throughput: 46079.12 messages/sec Throughput: 45.00 MB/sec
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/BENCH_RESULTS.md)

> Logging time: 0.017s Flush time: 0.129s Total time: 0.147s Throughput (logging): 576817.70 messages/sec Throughput (logging): 563.30 MB/sec Throughput (total): 68102.96 messages/sec
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/BENCH_RESULTS.md)

> `0.017s` vs `0.217s`, at throughput of `563.30 MB/sec` vs `45.00 MB/sec`.
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/BENCH_RESULTS.md)

> const MESSAGE_COUNT: usize = 10_000;
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/examples/blocking_test.rs)

> const MESSAGE_SIZE: usize = 1024; // 1KB messages
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/examples/blocking_test.rs)

> simple_logger = "5.0"
>
> — [github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a…](https://github.com/ovr/log_nonblock/blob/bc277f6da63b51caf252c8cb8dd8c8a24a18e949/Cargo.toml)

</details>
