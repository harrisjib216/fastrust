# lagoon (thread pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Thread pools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Thread pool with scoped and awaitable jobs that ran 100,000 trivial jobs 3.6x sooner than the threadpool crate, in a benchmark where its one apparent rival did not wait for its jobs.

| | |
|---|---|
| **Beats** | threadpool 1.8 (also rusty_pool 0.6 and uvth 4.0) |
| **Claimed result** | Spawn a pool, run 100000 trivial jobs, join: lagoon 16.437 ms vs threadpool 59.549 ms, rusty_pool 44.778 ms, uvth 12.598 ms (uvth does not wait for its jobs). lagoon is about 3.6x faster than threadpool and 2.7x faster than rusty_pool (derived from page data). |
| **Workload** | Build a pool with one thread per logical CPU (16), submit 100,000 closures that compute black_box(8 + 9), then join or shut down |
| **Metric** | time per iteration (criterion) |
| **Hardware** | AMD Ryzen 7 3700X, 16 threads |
| **Measured** | 2021-07 |
| **Last commit** | 2021-07-14 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add lagoon |
| **Links** | [repository](https://github.com/zesterer/lagoon) · [documentation](https://docs.rs/lagoon) · [benchmark](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md) |

## Verdict

Creating a pool, running 100,000 trivial jobs and joining took 16.4 ms with lagoon against 59.5 ms with threadpool (3.6x) and 44.8 ms with rusty_pool. The chart's one faster entry, uvth at 12.6 ms, is not a fair result: uvth's terminate() zeroes its worker count before waiting on it, so it returns without waiting for the queued jobs. The workload is dominated by thread start-up and queue contention with jobs that do nothing, rayon was not measured, and lagoon has not changed since July 2021.

**Why tier C:** Criterion code in the repository and the CPU stated; no rustc version or OS, first-party.

## Use it when

- You want scoped jobs, job handles or async waiting on a plain thread pool and many short jobs

## Skip it when

- Data-parallel work, where rayon's work stealing is the usual choice
- You need a maintained crate

## How it is fast

Jobs go through a crossbeam MPMC channel that workers pull from directly, instead of threadpool's Mutex-guarded std mpsc receiver, so workers contend less when dequeuing many tiny jobs.

## What it costs

- Fewer users and no updates since 2021

## Problems with the evidence

- Pool creation and thread spawning are inside the timed loop, so start-up costs are mixed into the result
- The uvth row is invalid: its terminate() does not wait for queued jobs
- Jobs do no work, so this measures dispatch overhead only
- Unmaintained since 2021

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Spawning 100000 trivial tasks/lagoon     time:   [15.124 ms 16.437 ms 17.871 ms] Spawning 100000 trivial tasks/threadpool time:   [59.108 ms 59.549 ms 59.989 ms] Spawning 100000 trivial tasks/uvth       time:   [11.494 ms 12.598 ms 13.750 ms] Spawning 100000 trivial tasks/rusty_pool time:   [40.203 ms 44.778 ms 49.612 ms]
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> Benchmarks were run on an AMD Ryzen 7 3700x with 16 threads.
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> fn uvth_threadpool(threads: usize) { let pool = uvth::ThreadPoolBuilder::new() .num_threads(threads) .build(); for _ in 0..JOBC { pool.execute(|| { let _ = black_box(8 + 9); }); } pool.terminate(); }
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/benches/threadpool.rs)

> pub fn terminate(&self) { let worker_count = self.worker_count.load(Ordering::SeqCst); self.worker_count.store(0, Ordering::SeqCst);
>
> — [docs.rs/crate/uvth/4.0.1/source/src/lib.rs](https://docs.rs/crate/uvth/4.0.1/source/src/lib.rs)

> fn join(&self) { let worker_count = self.worker_count.load(Ordering::SeqCst); for _ in 0..worker_count {
>
> — [docs.rs/crate/uvth/4.0.1/source/src/lib.rs](https://docs.rs/crate/uvth/4.0.1/source/src/lib.rs)

</details>
