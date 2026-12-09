# rlg (near-lock-free structured logging)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Structured logger that enqueues records into a 65,536-slot ring buffer for a flusher thread; costs the caller about what tracing::info! does.

| | |
|---|---|
| **Beats** | tracing::info! through a tracing_subscriber::fmt subscriber writing to std::io::sink |
| **Claimed result** | Calling-thread time per record, rlg fire() vs tracing::info!: simple emission 598 ns vs 591 ns (ratio 1.01); three attributes 947 ns vs 1,117 ns (0.85); burst of 10,000 records 6.86 ms vs 6.97 ms (0.98); latency distribution 649 ns vs 587 ns (1.11). Before the 0.0.13 hot-path fix rlg took 848 ns against tracing's 353 ns (2.40). |
| **Workload** | competitive_bench: emitting one record with a string message, one with three key-value attributes, a burst of 10,000 records, and repeated single records sampled for latency; rlg only enqueues while tracing formats and writes to a discarding sink |
| **Metric** | time per emission on the calling thread |
| **Hardware** | GitHub-hosted ubuntu-latest runner |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest) |
| **Toolchain** | stable Rust, release profile |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS and Windows; native os_log (through syslog) and journald sinks |
| **Install** | cargo add rlg |
| **Links** | [repository](https://github.com/sebastienrousseau/rlg) · [documentation](https://docs.rs/rlg) · [benchmark](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md) |

## Verdict

rlg pitches a lock-free ring-buffer hot path, but its own published benchmark shows the calling-thread cost of fire() matching tracing::info!: 598 ns against 591 ns for one record, 6.86 ms against 6.97 ms for 10,000 records, and 649 ns against 587 ns in the latency run, even though tracing formats the event on the calling thread and rlg does not. Only the three-attribute case is ahead, at 0.85 of tracing's time, and the project's own write-up says the remaining benefit is that callers never wait on sink I/O, which the benchmark does not exercise.

**Why tier C:** First-party Criterion suite in the repository, run on GitHub-hosted ubuntu-latest runners with confidence intervals and links to the runs, but no rustc version beyond "stable" and shared, variable CI hardware.

## Skip it when

- You want lower per-call overhead than tracing: the published runs show parity
- You cannot lose records: on overflow the ring buffer evicts the oldest event

## How it is fast

fire() captures the call site and pushes a built event into a crossbeam ArrayQueue; a background flusher thread formats it and does the sink's syscalls, so the calling thread never waits on I/O. Timestamps are written digit by digit into a fixed buffer rather than through format!.

## What it costs

- Records can be dropped when the 65,536-slot buffer fills
- A dedicated flusher thread per process

## Problems with the evidence

- The tracing baseline formats synchronously; tracing with a non-blocking writer (tracing-appender), the like-for-like comparison, was not measured
- GitHub-hosted runners vary: tracing itself measured 353 ns in one run and 591 ns in the other
- Numbers are for 0.0.13; the crate is now at 0.0.23 and the README still cites them

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Two runs on GitHub-hosted `ubuntu-latest`, stable Rust, release profile, before and after the hot-path fix below.
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> | Simple Emission | 598 ns (582–615) | 591 ns (589–593) | 2.7 ns | 1.01 | | Structured Emission, 3 attributes | 947 ns (923–969) | 1,117 ns (1,115–1,120) | 3.0 ns | 0.85 | | Burst of 10,000 records | 6.86 ms (6.57–7.20) | 6.97 ms (6.95–7.00) | 0.03 ms | 0.98 | | Latency Distribution | 649 ns (639–659) | 587 ns (585–590) | 2.7 ns | 1.11 |
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> | Simple Emission | 848 ns (833–864) | 353 ns (351–355) | 1.7 ns | 2.40 |
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> - **`tracing::info!`** runs through a `tracing_subscriber::fmt`   subscriber that formats the event on the calling thread and writes it   to `std::io::sink`.
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> **Reading these honestly.** After the fix, `fire()` costs about what `tracing::info!` costs on the calling thread, and less with attributes, while `tracing` formats the event there and rlg does not. rlg's advantage remains that the caller never waits on a sink's I/O, which this suite's discarding writer does not exercise.
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> Runners differ in speed between runs: `tracing`, whose code did not change, measured 353 ns in one and 591 ns in the other.
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> ### 0.0.13 (release branch)
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/docs/BENCHMARKS.md)

> **65k-slot ring buffer.** `crossbeam_queue::ArrayQueue<LogEvent>`
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/crates/rlg/README.md)

> overflow   evicts the oldest event
>
> — [github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633b…](https://github.com/sebastienrousseau/rlg/blob/5423a7f4f0e64c429af357112633be9569ac300a/crates/rlg/README.md)

</details>
