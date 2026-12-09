# orx-concurrent-vec (ConcurrentVec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Lock-free growable vector with per-element concurrent access; four times the operations of Arc<Mutex<Vec<T>>> with 2 readers in its README chart.

| | |
|---|---|
| **Beats** | Arc<Mutex<Vec<T>>> from std |
| **Claimed result** | With 4 updater threads and 2 reader threads, ConcurrentVec performed four times as many operations as Arc<Mutex<Vec<T>>> in a fixed time; with more readers the mutex version's total fell while ConcurrentVec's rose roughly linearly (chart only). |
| **Workload** | updater_reader example: a filled vector shared by updater threads that overwrite random indices and reader threads that read random indices for a fixed duration, with 4 updaters and 2 to 16 readers |
| **Metric** | total read and update operations completed in the time allowed |
| **Last commit** | 2026-08-30 |
| **Platforms** | Any Rust target; no_std by default (enable std when needed) |
| **Install** | cargo add orx-concurrent-vec |
| **Links** | [repository](https://github.com/orxfun/orx-concurrent-vec) · [documentation](https://docs.rs/orx-concurrent-vec) · [benchmark](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/README.md) |

## Verdict

The README's only comparison with the default is one chart from the updater_reader example: with 4 updater threads and 2 reader threads, ConcurrentVec completed four times as many operations as Arc<Mutex<Vec<T>>>, and the gap widens as readers are added because the mutex version's total falls. The direction is credible for a whole-vector mutex under contention, but the numbers exist only as an image with no hardware, toolchain or date, and the comparison does not include an RwLock or a sharded design.

**Why tier D:** First-party, numbers only in a chart image; the example program is in the repository but no machine, toolchain or run date is given.

## Use it when

- Many threads read and update different elements of a shared vector while others append to it
- Results are collected from many threads into one vector, especially with extend in batches

## Skip it when

- You need slice-wide operations, sorting or removal under concurrency
- Contention is low; a Mutex or RwLock around a Vec is simpler and its cost may not matter

## How it is fast

Elements live in a pinned vector whose existing elements never move as it grows, so a push only reserves a slot with an atomic length counter and never blocks readers. Each element carries its own atomic state, so reads and updates of different indices do not serialize behind one lock the way every access to an Arc<Mutex<Vec<T>>> does.

## What it costs

- Safe accessors go through ConcurrentElement rather than &T or &mut T; raw references need unsafe methods
- Elements cannot be removed or reordered concurrently

## Problems with the evidence

- Numbers appear only in a chart image, from one unnamed machine
- The baseline locks the whole vector with a Mutex; an RwLock or a sharded vector was not compared
- Not measured against other concurrent vectors such as boxcar in this test

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> In the benchmark, we fix the number of updater threads to 4 and change the number of reader threads between 2 and 16. * With 2 reader threads, we observe that lock-free ConcurrentVec is able to perform four times more operations than arc-mutex-vec. * As the number of reader threads increases, total number of operations we manage to perform actually decreases with arc-mutex-vec. The heavier the loa…
>
> — [github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc…](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/README.md)

> With ConcurrentVec, on the other hand, number of operations increases as we add more readers. Further, the relation is close to linear.
>
> — [github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc…](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/README.md)

> We can replace `ConcurrentVec<T>` with `Arc<Mutex<Vec<T>>>` which would provide us with entire functionality of the standard vector. However, especially in performance critical scenarios, locking an entire vector for each access might not be a good strategy.
>
> — [github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc…](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/README.md)

> <img src="https://raw.githubusercontent.com/orxfun/orx-concurrent-vec/main/docs/img/bench_updater_reader.PNG"
>
> — [github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc…](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/README.md)

> /// Runs the reader & updater scenario using the locking Arc<Mutex<Vec<u64>>>.
>
> — [github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc…](https://github.com/orxfun/orx-concurrent-vec/blob/3896af97563542399b5f998cc090c9bb15bdafb6/examples/updater_reader.rs)

</details>
