# takeaway (work-stealing task queue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A batched, prioritized work-stealing task queue; its author shows it matching or beating crossbeam-deque in charts, with the only text numbers from one compiler's profile.

| | |
|---|---|
| **Beats** | crossbeam-deque, the default Rust work-stealing deque |
| **Claimed result** | In krabby, crossbeam-deque took roughly 20% of the compiler's runtime (about 6.5% per instance); with takeaway (batch size 64) that time dropped to 1.5% in total, '4 times faster than the individual queues, and ~13 times faster than the whole thing'. Micro-benchmark results are charts only |
| **Workload** | benches/manual.rs measures tasks per second for no-op and light tasks with 4096-task batches at 1 to 8 threads, fitting throughput and overhead from runs of different durations; the profiler numbers come from the krabby compiler. |
| **Metric** | throughput (tasks per second); share of runtime in a profiler |
| **Hardware** | AMD Ryzen 7 7840U, 16 threads, CPU boost disabled (only up to 8 threads recorded) |
| **Measured** | 2025-08 |
| **Last commit** | 2026-11-08 |
| **Platforms** | no_std-capable; any target with atomics |
| **Install** | cargo add takeaway |
| **Links** | [repository](https://codeberg.org/bal-e/takeaway) · [documentation](https://docs.rs/takeaway) · [benchmark](https://codeberg.org/bal-e/takeaway/raw/commit/be82c0cd2576a00ce9372427a4f9c29911e7de34/README.md) |

## Verdict

The README claims 'comparable (if not better)' throughput than crossbeam-deque, but the head-to-head results are only in SVG charts; the only numbers in text are from a profiler inside the author's experimental compiler, where queue overhead fell from about 20% of runtime with crossbeam-deque to 1.5% with takeaway at batch size 64. The author notes small batch sizes do very poorly.

**Why tier D:** First-party; the comparison is chart-only (SVGs in the README) and the textual numbers are profiler shares in one application, though the benchmark code (benches/manual.rs) and CPU are given.

## Use it when

- Thousands of small, CPU-bound, synchronous tasks ready at once, as in a parallel compiler
- You need task priorities, which crossbeam-deque does not provide
- You can tune the batch size for your task granularity

## Skip it when

- Tasks are tiny and you cannot use large batches: the author reports small batch sizes 'tend to do very poorly'
- You need a Send worker handle; takeaway's Worker type is not Send, unlike crossbeam-deque's

## How it is fast

Everything moves in batches: workers push and steal groups of tasks at once, which amortizes the atomic synchronization per task, and per-priority queues let higher-priority work run first without a separate scheduler; an async interface lets idle workers sleep instead of spinning.

## What it costs

- Higher-level, more opinionated API than a plain deque
- Performance is sensitive to batch size

## Problems with the evidence

- No numeric head-to-head table: the crossbeam-deque comparison is only in SVG charts
- The 20% to 1.5% figure is a profiler share inside the author's own compiler, where the post admits crossbeam-deque was used in a 'hacky' way
- Only up to 8 threads were recorded, on one laptop CPU

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> However, `takeaway` provides a higher-level API with more features and comparable (if not better) performance.
>
> — [codeberg.org/bal-e/takeaway/raw/commit/be82c0cd2576a00ce9372427a4f9…](https://codeberg.org/bal-e/takeaway/raw/commit/be82c0cd2576a00ce9372427a4f9c29911e7de34/README.md)

> These benchmarks were recorded on a 16-thread AMD Ryzen 7 7840U (Zen 4; CPU boost disabled), and can be reproduced by the `manual` benchmark. Only results up to 8 threads were recorded
>
> — [codeberg.org/bal-e/takeaway/raw/commit/be82c0cd2576a00ce9372427a4f9…](https://codeberg.org/bal-e/takeaway/raw/commit/be82c0cd2576a00ce9372427a4f9c29911e7de34/README.md)

> it was taking roughly 20% of the compiler's runtime, about 6.5% for each instance. With takeaway (batch size 64), that time has dropped to 1.5% in total. It was 4 times faster than the individual queues, and ~13 times faster than the whole thing.
>
> — [bal-e.org/speed/krabby/takeaway/](https://bal-e.org/speed/krabby/takeaway/)

> While it's hard to judge crossbeam-deque here, given my hacky use of it
>
> — [bal-e.org/speed/krabby/takeaway/](https://bal-e.org/speed/krabby/takeaway/)

> takeaway is also very sensitive to the choice of batch size; small batch sizes tend to do very poorly
>
> — [bal-e.org/speed/krabby/takeaway/](https://bal-e.org/speed/krabby/takeaway/)

> Users might sometimes find takeaway a bit hard to handle because the Worker type is not Send.
>
> — [bal-e.org/speed/krabby/takeaway/](https://bal-e.org/speed/krabby/takeaway/)

</details>
