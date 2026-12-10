# kanal

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> MPMC channel with sync and async APIs that leads most of its own 2025 charts against std mpsc and crossbeam, though not bounded SPSC.

| | |
|---|---|
| **Beats** | std::sync::mpsc (Rust 1.85.1, crossbeam-based) and crossbeam-channel |
| **Claimed result** | Chart only: messages per second in seq, SPSC, MPSC and MPMC tests (AMD Ryzen 9 9950X, rustc 1.85.1, Mar 19, 2025); no numbers in text. |
| **Workload** | fereidani/rust-channel-benchmarks: seq, SPSC, MPSC and MPMC over bounded (size 0, 1, N) and unbounded channels with empty, usize and 8-pointer-sized messages; sync and async variants; compared with crossbeam-channel, std::mpsc, flume, async-channel, futures-channel and Go. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 9 9950X, 16 cores |
| **OS** | Ubuntu 24.04, Linux 6.11.0-19-generic |
| **Toolchain** | rustc 1.85.1; Go 1.24.1 |
| **Measured** | 2025-03-19 |
| **Adoption** | 1.8k stars |
| **Last commit** | 2026-07-19 |
| **Platforms** | All std targets |
| **Install** | cargo add kanal |
| **Links** | [repository](https://github.com/fereidani/kanal) · [documentation](https://docs.rs/kanal) · [benchmark](https://github.com/fereidani/kanal) |

## Verdict

In its own 2025 chart kanal leads most sequential, MPSC and MPMC tests, including against std::sync::mpsc. An independent January 2026 run supports that only for async code, where it beat tokio::sync::mpsc by 1.6x to 7.0x; in blocking code crossbeam-channel, the algorithm std::sync::mpsc now uses, was ahead in 22 of 23 configurations, by up to 4.1x.

**Why tier B:** Beyond the author's chart, an independent benchmark (crossfire-rs wiki, January 2026, machine, OS, rustc and crate versions stated, numbers in text) measures kanal against crossbeam-channel, flume and tokio::sync::mpsc in blocking and async modes.

## Use it when

- MPSC or MPMC traffic where its chart shows the largest lead
- Mixing sync and async endpoints on one channel

## Skip it when

- Bounded single-producer single-consumer pipelines, where crossbeam-channel and std::sync::mpsc lead parts of its own chart
- Code that cannot accept unsafe stack-to-stack copying in a dependency

## How it is fast

Messages no larger than a pointer are encoded into the pointer itself; larger ones are copied directly from the sender's stack to the receiver's, as Go does, so bounded(0) channels need no heap allocation. Channel state sits behind a short, specially tuned mutex whose hold time is predictable.

## What it costs

- Relies on unsafe direct memory copies between stacks.
- Still a 0.1.x crate.

## Problems with the evidence

- Chart image only; no numbers in text.
- First-party benchmark on one machine.
- Async results run inside Tokio and are not directly comparable with the thread-based sync tests, as the README itself notes.
- An independent run by crossfire's author (January 2026, Intel i7-8550U 4 cores / 8 threads, Ubuntu 24.04, rust 1.92, kanal 0.1.1 against crossbeam 0.8.4, flume 0.11.1 and tokio 1.49.0, million messages/s) found kanal behind crossbeam-channel, whose algorithm std::sync::mpsc has used since Rust 1.67, in 22 of 23 blocking cells, by up to 4.1x (bounded(1) at 16x1: 1.4414 vs 5.8586), level only on unbounded 1x1 (28.146 vs 28.095); in async code under Tokio it led tokio::sync::mpsc by 1.6x to 4.0x bounded(100) and 3.9x to 7.0x unbounded, and flume everywhere (ratios derived from page data).

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-09</summary>

> The fast sync and async channel that Rust deserves!
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> Results are based on how many messages can be passed in each scenario per second.
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> AMD Ryzen 9 9950X 16-Core Processor
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> rustc 1.85.1 (4eb161250 2025-03-15)
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> Date: Mar 19, 2025
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> utilizing direct memory access to copy objects from the sender's stack or write directly to the receiver's stack
>
> — [github.com/fereidani/kanal](https://github.com/fereidani/kanal)

> - Intel(R) Core(TM) i7-8550U 4 cores with 8 hyper-threads, turbo boost on
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> - Ubuntu 24.04 - rust 1.92 - tokio 1.49.0 - crossbeam v0.8.4 - flume 0.11.1 - kanal 0.1.1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 100 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 30.81 | 31.817 | 28.523 | 33.881 | 33.278
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 24.679 | 30.299 | 23.54 | 18.938 | 17.71
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpmc bounded size 100 blocking |   | 2x2 | 4x4 | 8x8 | 16x16
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam |   | 33.082 | 26.475 | 19.569 | 13.245
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal |   | 16.104 | 20.459 | 7.9588 | 9.6356
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 1 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 4.8877 | 4.7712 | 5.5047 | 5.5022 | 5.8586
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 2.7992 | 2.9495 | 2.4648 | 1.6127 | 1.4414
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 28.095 | 41.119 | 38.08 | 39.705 | 39.771
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 28.146 | 39.225 | 37.825 | 23.933 | 24.65
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 100 tokio | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 10.549 | 10.767 | 10.381 | 10.186 | 10.462
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 6.4089 | 5.9596 | 4.847 | 3.4356 | 2.6008
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded_async | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 36.054 | 38.284 | 32.155 | 28.497 | 31.057
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 5.1505 | 5.8724 | 8.1421 | 8.1421 | 7.9821
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpmc unbounded blocking |   | 2x2 | 4x4 | 8x8 | 16x16
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam |   | 40.445 | 37.37 | 39.01 | 38.949
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal |   | 17.218 | 21.637 | 22.024 | 14.515
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

</details>
