# VelocityX (lock-free queues, maps and stacks, against std::sync and crossbeam)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Lock-free concurrent collections whose 2-7.6x-over-crossbeam tables have no benchmark code and contradict the README's own measured throughput.

| | |
|---|---|
| **Beats** | std::sync (Mutex-wrapped collections) and crossbeam |
| **Claimed result** | Table: bounded MPMC queue 52M ops/s vs std 15M vs crossbeam 28M (3.5x); lock-free stack 61M vs 8M vs 19M (7.6x). Measured example output: 4,127,701 ops/sec, 242 ns/op |
| **Workload** | Queue, map, deque and stack operations (unspecified thread counts) |
| **Metric** | operations per second, ns per operation |
| **Hardware** | Intel i7-9700K (stated for one table) |
| **Toolchain** | Rust 1.65 (stated) |
| **Last commit** | 2025-12-18 |
| **Platforms** | Any Rust target |
| **Install** | cargo add velocityx |
| **Links** | [repository](https://github.com/M1tsumi/VelocityX) · [documentation](https://docs.rs/velocityx) · [benchmark](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md) |

## Verdict

The tables claiming 2.1-7.6x over std and crossbeam have no code behind them: the repository has no benches directory, its only performance program (examples/performance_benchmark.rs) measures VelocityX alone, and the README's own measured figure for the MPMC queue, 4.1M ops/s at 242 ns/op, is a twelfth of the 52M ops/s the comparison table gives. The 'Intel i7-9700K, Rust 1.65' table is labelled approximate.

**Why tier D:** First-party tables with no harness that produces them and internally inconsistent figures.

## Skip it when

- Choosing on performance: use crossbeam, whose queues are widely benchmarked

## How it is fast

Claims lock-free algorithms with cache-line padding, prefetching and adaptive backoff; none of it is measured against the baselines.

## What it costs

- Young project in place of crossbeam's established implementations

## Problems with the evidence

- No benches in the repository; comparison numbers have no source
- Measured example throughput is about 12x below the table's figure

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Throughput: 4,127,701 ops/sec (v0.4.1 MPMC Queue) Latency: 242 ns/op average
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md)

> | Bounded MPMC Queue | 52M ops/s | 15M ops/s | 28M ops/s | **3.5x** |
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md)

> | Lock-Free Stack | 61M ops/s | 8M ops/s | 19M ops/s | **7.6x** |
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md)

> ### Benchmark Results (Intel i7-9700K, Rust 1.65)
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md)

> *Results are approximate and may vary by hardware and workload.*
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/README.md)

> println!("VelocityX Comprehensive Performance Benchmark");
>
> — [github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48af…](https://github.com/M1tsumi/VelocityX/blob/4e53f7c20384b18014022cbe3471c48afa2f1262/examples/performance_benchmark.rs)

</details>
