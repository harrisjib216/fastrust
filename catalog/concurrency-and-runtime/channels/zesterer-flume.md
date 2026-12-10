# flume

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/MIT` · 🟢 active

> MPMC channel with sync and async APIs and no unsafe code; its 'always faster than std mpsc' chart predates std adopting crossbeam's design.

| | |
|---|---|
| **Beats** | std::sync::mpsc (the claim was charted against the pre-1.67 implementation) |
| **Claimed result** | README: 'Always faster than `std::sync::mpsc` and sometimes `crossbeam-channel`'; the only numbers are in a chart from crossbeam's benchmark suite (AMD Ryzen 7 3700x, Linux kernel 5.11.2). |
| **Workload** | crossbeam-channel benchmark suite (seq, spsc, mpsc, mpmc over bounded and unbounded channels). |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 3700X, 8 cores / 16 threads |
| **OS** | Linux 5.11.2, bfq scheduler |
| **Measured** | 2021 |
| **Adoption** | 3.1k stars |
| **Last commit** | 2026-10-15 |
| **Platforms** | All std targets |
| **Install** | cargo add flume |
| **Links** | [repository](https://github.com/zesterer/flume) · [documentation](https://docs.rs/flume) · [benchmark](https://github.com/zesterer/flume) |

## Verdict

The README's 'always faster than std::sync::mpsc' was charted against the pre-1.67 std channel. Since Rust 1.67 std::sync::mpsc is crossbeam-channel's algorithm, and a January 2026 run by the competing crossfire project found flume 0.11.1 slower than crossbeam-channel in every blocking configuration it tried, from 2.3x with one sender to 64x with sixteen. std itself was not measured and the run comes from a competitor, so this is a strong downgrade rather than a reject: expect flume to trail today's std channel in blocking code.

**Why tier B:** Beyond the author's pre-1.67 chart, an independent benchmark (crossfire-rs wiki, January 2026, machine, OS, rustc and crate versions stated, numbers in text) measures flume 0.11.1 against crossbeam-channel and tokio::sync::mpsc.

## Use it when

- You want one channel type usable from both sync and async code
- A no-unsafe dependency policy
- MPMC or select-style waiting with timeouts on stable Rust

## Skip it when

- Single-consumer sync channels on Rust 1.67+, where std::sync::mpsc needs no dependency and no current numbers show flume ahead

## How it is fast

A single mutex-protected queue with a carefully kept short critical section, plus a signal depot for waking blocked senders and receivers. Avoiding unsafe code keeps the design simple; speed comes from minimal work under the lock rather than lock-free structures.

## What it costs

- Lock-based queue: under heavy contention throughput depends on the mutex.
- Optional spin feature trades CPU for latency on some platforms.

## Problems with the evidence

- Chart image only; no numbers in text.
- The chart predates Rust 1.67 (Linux 5.11.2 era), so its std mpsc is the old implementation.
- A 2025 chart in kanal's README (rustc 1.85.1) includes both flume and std::sync::mpsc and does not show flume ahead of std in the bounded SPSC tests (chart reading, not a quotable number).
- The README carries a 'casual maintenance' badge.
- An independent run by crossfire's author (January 2026, Intel i7-8550U 4 cores / 8 threads, Ubuntu 24.04, rust 1.92, flume 0.11.1 against crossbeam 0.8.4, million messages/s) found flume slower than crossbeam-channel, whose algorithm std::sync::mpsc has used since Rust 1.67, in every blocking configuration: 2.3x slower at bounded(100) 1x1 (13.132 vs 30.81), 64x at 16x1 (0.51756 vs 33.278), 9x to 19x at bounded(1) and 2.3x to 9.1x on the MPMC tests; under Tokio it beat tokio::sync::mpsc only with few senders (7.9363 vs 6.4089 bounded(100) at 1x1, 2.0159 vs 2.6008 at 16x1) (ratios derived from page data).

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-09</summary>

> Always faster than `std::sync::mpsc` and sometimes `crossbeam-channel`
>
> — [github.com/zesterer/flume](https://github.com/zesterer/flume)

> Tests were performed on an AMD Ryzen 7 3700x with 8/16 cores running Linux kernel 5.11.2 with the bfq scheduler.
>
> — [github.com/zesterer/flume](https://github.com/zesterer/flume)

> No `unsafe` code anywhere in the codebase!
>
> — [github.com/zesterer/flume](https://github.com/zesterer/flume)

> in this release the implementation is switched out to be based on crossbeam-channel
>
> — [blog.rust-lang.org/2023/01/26/Rust-1.67.0/](https://blog.rust-lang.org/2023/01/26/Rust-1.67.0/)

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

> flume | 13.132 | 8.0159 | 3.3441 | 1.0544 | 0.51756
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpmc bounded size 100 blocking |   | 2x2 | 4x4 | 8x8 | 16x16
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam |   | 33.082 | 26.475 | 19.569 | 13.245
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume |   | 6.8004 | 3.775 | 2.5744 | 2.0051
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 1 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 4.8877 | 4.7712 | 5.5047 | 5.5022 | 5.8586
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume | 0.4225 | 0.50063 | 0.55053 | 0.39121 | 0.30535
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 28.095 | 41.119 | 38.08 | 39.705 | 39.771
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume | 12.445 | 10.086 | 9.1263 | 7.3567 | 7.2426
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpmc unbounded blocking |   | 2x2 | 4x4 | 8x8 | 16x16
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam |   | 40.445 | 37.37 | 39.01 | 38.949
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume |   | 8.1359 | 4.8267 | 4.1219 | 4.2847
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 100 tokio | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume | 7.9363 | 5.925 | 4.2317 | 2.6682 | 2.0159
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 6.4089 | 5.9596 | 4.847 | 3.4356 | 2.6008
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded_async | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> flume | 12.279 | 11.153 | 9.1671 | 7.5639 | 7.4911
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 5.1505 | 5.8724 | 8.1421 | 8.1421 | 7.9821
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

</details>
