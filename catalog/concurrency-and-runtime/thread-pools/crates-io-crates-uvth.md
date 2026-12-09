# uvth (thread pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Thread pools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Thread-pool alternative to the threadpool crate claiming 9x lower overhead in an unpublished 2019 benchmark; since 3.0.2 its shutdown no longer waits for queued jobs.

| | |
|---|---|
| **Beats** | The threadpool crate |
| **Claimed result** | i7-7700HQ, 100k no-op jobs: threadpool_crate 42.373 ms vs threadpool_uvth 4.5123 ms (about 9.4x, derived from page data); in lagoon's benchmark of the current release, uvth 12.598 ms vs threadpool 59.549 ms |
| **Workload** | Submit 100,000 empty jobs to a pool and shut it down |
| **Metric** | Time per batch (Criterion) |
| **Hardware** | Intel Core i7-7700HQ (4 cores, 8 threads) |
| **OS** | Clear Linux |
| **Measured** | 2019-06 |
| **Last commit** | 2020-04-23 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add uvth |
| **Links** | [documentation](https://docs.rs/uvth) · [benchmark](https://docs.rs/crate/uvth/4.0.1/source/README.md) |

## Verdict

The README's 4.5123 ms against 42.373 ms for threadpool (about 9.4x, derived from page data) for 100k empty jobs first appeared in uvth 2.0.0 (June 2019), whose Drop waited for the workers; the benchmark code was never published, so how each pool was shut down is unknown. Since 3.0.2 (July 2019) terminate(), which Drop calls, stores 0 into worker_count before join() reads it, so shutdown no longer waits for queued jobs, and any benchmark of the current crate that ends by dropping the pool stops the clock early. lagoon's independent benchmark of uvth 4.0 hits exactly that (uvth 12.598 ms vs threadpool 59.549 ms). The jobs do no work, and the repository has since been deleted.

**Why tier D:** First-party Criterion output with the CPU and OS named, but no benchmark code was ever published; the only independent run is invalidated by the shutdown bug.

## Use it when

- Rarely: only if you never rely on drop or terminate to wait for submitted jobs

## Skip it when

- You need shutdown to wait for queued work; use threadpool's join, rayon or a maintained pool

## How it is fast

Workers pull boxed closures from one crossbeam channel instead of threadpool's Mutex-guarded mpsc receiver, which cuts contention when many tiny jobs are queued.

## What it costs

- Unmaintained since 2020 on crossbeam-channel 0.3

## Problems with the evidence

- Benchmark code was never published and the GitHub repository is gone
- Since 3.0.2, terminate() zeroes worker_count before join() reads it, so shutdown does not wait for workers or queued jobs
- Jobs do nothing, so the result measures dispatch overhead only
- The numbers were never updated after 2.0.0

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> i7-7700HQ 4C/8T Clear Linux
>
> — [docs.rs/crate/uvth/4.0.1/source/README.md](https://docs.rs/crate/uvth/4.0.1/source/README.md)

> Time taken to run 100k no-op (empty) jobs. Averages from 5050 iterations.
>
> — [docs.rs/crate/uvth/4.0.1/source/README.md](https://docs.rs/crate/uvth/4.0.1/source/README.md)

> threadpool_crate        time:   [42.201 ms 42.373 ms 42.560 ms]
>
> — [docs.rs/crate/uvth/4.0.1/source/README.md](https://docs.rs/crate/uvth/4.0.1/source/README.md)

> threadpool_uvth         time:   [4.4844 ms 4.5123 ms 4.5412 ms]
>
> — [docs.rs/crate/uvth/4.0.1/source/README.md](https://docs.rs/crate/uvth/4.0.1/source/README.md)

> threadpool_uvth         time:   [4.4844 ms 4.5123 ms 4.5412 ms]
>
> — [docs.rs/crate/uvth/2.0.0/source/README.md](https://docs.rs/crate/uvth/2.0.0/source/README.md)

> self.terminate(); debug!("Waiting for threads to exit."); self.join();
>
> — [docs.rs/crate/uvth/2.0.0/source/src/lib.rs](https://docs.rs/crate/uvth/2.0.0/source/src/lib.rs)

> pub fn terminate(&self) { let worker_count = self.worker_count.load(Ordering::SeqCst); self.worker_count.store(0, Ordering::SeqCst);
>
> — [docs.rs/crate/uvth/4.0.1/source/src/lib.rs](https://docs.rs/crate/uvth/4.0.1/source/src/lib.rs)

> fn join(&self) { let worker_count = self.worker_count.load(Ordering::SeqCst); for _ in 0..worker_count {
>
> — [docs.rs/crate/uvth/4.0.1/source/src/lib.rs](https://docs.rs/crate/uvth/4.0.1/source/src/lib.rs)

> Spawning 100000 trivial tasks/threadpool time:   [59.108 ms 59.549 ms 59.989 ms] Spawning 100000 trivial tasks/uvth       time:   [11.494 ms 12.598 ms 13.750 ms]
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

</details>
