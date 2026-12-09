# whisk (lockless async channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR BSL-1.0 OR MIT` · 🟢 active

> Small zero-dependency no_std async channel that roughly matches flume: a quarter less time per round trip on one thread, 9% more across two.

| | |
|---|---|
| **Beats** | flume (async send/recv) on the pasts executor |
| **Claimed result** | Rust 1.78.0, v0.13.0 actor on pasts: whisk 1.102µs vs flume 1.013µs per round trip across 2 threads; whisk 1.151µs vs flume 1.532µs on 1 thread. |
| **Workload** | Request-reply loop: send a command and a reply channel to a worker task, await the cosine result, 262,144 iterations after 1,024 warmup iterations |
| **Metric** | time per round trip |
| **Toolchain** | Rust 1.78.0 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Any Rust target, including no_std |
| **Install** | cargo add whisk |
| **Links** | [repository](https://github.com/ardaku/whisk) · [documentation](https://docs.rs/whisk) · [benchmark](https://github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df53/README.md) |

## Verdict

Whisk describes itself as simple and fast, but its own current README shows flume slightly faster across threads (1.013 µs vs 1.102 µs per round trip) and whisk faster only on one thread (1.151 µs vs 1.532 µs). The figures are labelled 'naïve', come from Rust 1.78.0 while the crate now requires 1.95, give no hardware, and come from one request-reply loop.

**Why tier C:** First-party numbers from an example program in the repository with the Rust version stated, but no hardware and no repeated-run statistics.

## Use it when

- no_std or minimal-dependency async code that needs one-shot or request-reply channels
- Single-threaded executors, where it measured faster than flume

## Skip it when

- Cross-thread message throughput matters: flume or tokio::sync::mpsc are as fast or faster and better tested

## How it is fast

A Channel is one Arc-shared handle holding a single-value slot behind a small atomic lock and a lock-free list of wakers, with no queue and no dependencies, so a send/recv pair is a few atomic operations.

## What it costs

- Bounded to one in-flight message per channel

## Problems with the evidence

- Single naïve timing per configuration, no hardware stated
- Measured on Rust 1.78.0; the crate's MSRV is now 1.95

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> #### Simple and fast lockless async channels
>
> — [github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df…](https://github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df53/README.md)

> Naïve benchmarks for v0.13.0 actor on pasts runtime (compared with dynamic library) with Rust 1.78.0:
>
> — [github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df…](https://github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df53/README.md)

> > Whisk (2-thread): 1.102µs > Flume (2-thread): 1.013µs > Whisk (1-thread): 1.151µs > Flume (1-thread): 1.532µs
>
> — [github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df…](https://github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df53/README.md)

> rust-version = "1.95"
>
> — [github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df…](https://github.com/ardaku/whisk/blob/2badf54dfdc451aa1bd947e902ff42c4d439df53/Cargo.toml)

</details>
