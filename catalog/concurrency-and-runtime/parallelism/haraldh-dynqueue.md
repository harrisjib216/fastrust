# DynQueue

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Rayon)` · `MIT` · 🟢 active

> Rayon add-on that drains a worklist in parallel while callbacks enqueue more items; about 4x faster than a static par_iter split on 4 threads.

| | |
|---|---|
| **Beats** | A static Rayon par_iter split over the initial items (and a sequential loop) |
| **Claimed result** | ~0.32 s vs 1.26 s for a static Rayon split and for sequential processing on 4 threads (≈ 4×) |
| **Workload** | Heavy dynamic workload where processing an item enqueues more items (worklist algorithms, tree walks) |
| **Metric** | Wall time |
| **Hardware** | 4 threads (CPU not stated) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-08-27 |
| **Platforms** | Anywhere Rayon runs |
| **Install** | cargo add dynqueue |
| **Links** | [repository](https://github.com/haraldh/dynqueue) · [documentation](https://docs.rs/dynqueue) · [benchmark](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md) |

## Verdict

On a dynamically growing workload with 4 threads the README shows about 0.32 s for for_each_dyn against 1.26 s for both a sequential loop and a static Rayon split. The baseline is the case Rayon's parallel iterators are not built for; the README itself points out that rayon::scope with spawned tasks handles dynamic work with work stealing, and that comparison is not measured. No benchmark code is in the repository.

**Why tier C:** First-party table with thread count but no hardware, toolchain or benchmark source.

## Use it when

- Your algorithm is one callback over a queue of homogeneous items that generates more items, and you want it parallel with little code

## Skip it when

- Each generated job is naturally its own closure: rayon::scope and spawn already balance dynamic work
- Items are tiny and very numerous, where a single mutex-guarded queue becomes the bottleneck

## How it is fast

All workers pull from one shared mutex-guarded queue, so items enqueued during processing are picked up by any idle thread; with a static split, items generated inside one partition stay on the thread that produced them.

## What it costs

- Does not compose with Rayon map/collect chains
- One shared lock for the queue

## Problems with the evidence

- Baseline is a static par_iter split, not rayon::scope
- No hardware or benchmark code published
- The crate dates from May 2020, but the comparison table only appeared with 0.4.0 in August 2026

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> A dynamic workload processed with a naive `par_iter` split runs at roughly the speed of one thread.
>
> — [github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1…](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md)

> | strictly sequential | 1.26 s |
>
> — [github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1…](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md)

> | static Rayon split | 1.26 s |
>
> — [github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1…](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md)

> | **DynQueue `for_each_dyn`** | ~0.32 s (≈ 4×) |
>
> — [github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1…](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md)

> This does not mean Rayon itself is limited to static work.
>
> — [github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1…](https://github.com/haraldh/dynqueue/blob/13769b73439fbdb6caec0ec728c61c7bd1d4c6f8/README.md)

</details>
