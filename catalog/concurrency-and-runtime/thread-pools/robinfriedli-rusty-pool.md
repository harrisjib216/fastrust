# rusty_pool

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Thread pools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Self-sizing thread pool on crossbeam channels that took jobs about twice as fast as the threadpool crate in 2021 tests, before std::sync::mpsc adopted crossbeam's design.

| | |
|---|---|
| **Beats** | The threadpool crate (rust-threadpool 1.8.1), whose workers share a Mutex<std::sync::mpsc::Receiver>, as std::sync::mpsc was before Rust 1.67 |
| **Claimed result** | Time for the submitting thread(s), ms, rusty_pool 0.5.1 vs rust-threadpool 1.8.1 (Windows / macOS / Linux): one thread submitting 10000000 sleeping jobs to 10 workers 221.6 / 293.07 / 183.73 vs 476.4 / 743.4 / 354.3; the main thread and 10 other threads each submitting 10000000 jobs 7692.4 / 3656.2 / 7514.53 vs 10030.5 / 5810.5 / 9743.3; 10000000 empty jobs 1967.93 / 698.8 / 2150.0 vs 980.33 / 1224.6 / 677.0 (about 2.1x, 2.5x and 1.9x faster; 1.3x, 1.6x and 1.3x faster; 2.0x slower, 1.75x faster and 3.2x slower) (ratios derived from page data). |
| **Workload** | A pool of 10 workers: (1) one thread submits 10 million jobs that each sleep for a second; (2) the main thread and 10 other threads each submit 10 million such jobs; (3) one thread submits 10 million empty jobs. The time measured is the submission loop, not job completion. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3950X (Linux and Windows); MacBook Pro 15" 2019, Intel Core i9-9880H (macOS) |
| **OS** | Linux, Windows, macOS |
| **Measured** | 2021-02 |
| **Last commit** | 2026-09-11 |
| **Platforms** | All std targets with threads |
| **Install** | cargo add rusty_pool |
| **Links** | [repository](https://github.com/robinfriedli/rusty_pool) · [documentation](https://docs.rs/rusty_pool) · [benchmark](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md) |

## Verdict

In the author's early-2021 tests, submitting 10 million jobs took about half as long as with threadpool 1.8.1 when nothing contended, and 1.3x to 1.6x less with the main thread and 10 others submitting; with empty jobs it was 2x to 3.2x slower on Windows and Linux. The README credits crossbeam's channels for the win, but std::sync::mpsc has used crossbeam's implementation since Rust 1.67 (2023), and the comparison has not been rerun since.

**Why tier B:** Besides the author's early-2021 tables, an independent criterion benchmark by a competing pool's author, with the CPU and crate versions stated, timed rusty_pool against threadpool on spawning many small jobs.

## Use it when

- You want a pool that grows to a maximum size under load and lets idle non-core threads exit after a keep-alive time
- You need join handles for results or want to run futures on the same pool

## Skip it when

- Many tiny jobs from one thread: in the empty-job test it was 2x to 3.2x slower than threadpool on Windows and Linux
- CPU-bound data parallelism, which rayon's work-stealing pool handles better than any job-queue pool

## How it is fast

Jobs go through a crossbeam-channel MPMC channel that all workers receive from directly, instead of threadpool's std::sync::mpsc receiver shared behind a Mutex. Worker and idle counts live in one atomic, so execute() can decide whether to spawn a thread without taking a lock; locks are used only for join.

## What it costs

- Contention on the shared worker counter makes it slower than threadpool when the pool is flooded with very short jobs.
- Adds a crossbeam-channel dependency, and futures for the async feature.

## Problems with the evidence

- Numbers are from rusty_pool 0.5.1 and threadpool 1.8.1 in early 2021. Since Rust 1.67, std::sync::mpsc is a port of crossbeam-channel, which removes the reason the README gives for the advantage; threadpool still wraps its receiver in a Mutex, so some difference may remain, but nobody has rerun it.
- Only the submitting side is timed; jobs that sleep for a second mean almost none run during the measurement.
- The author notes the Windows results for 0.5.1 were affected by external load, and threadpool's Windows numbers were not fully remeasured.
- An independent criterion run by the author of the competing lagoon pool (Ryzen 7 3700X, rusty_pool 0.6 and threadpool 1.8 as dev-dependencies, undated) spawned 100,000 trivial tasks in 44.8 ms with rusty_pool against 59.5 ms with threadpool, 1.33x faster, while lagoon took 16.4 ms and uvth 12.6 ms (ratio derived from page data).

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> rusty_pool should offer better performance than any pool using std::sync::mpsc (such as rust-threadpool) in most scenarios thanks to the great work of the crossbeam team.
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> The following tests were executed on a PC with an AMD Ryzen 9 3950X for Linux and Windows and on a MacBook Pro 15" 2019 with an Intel i9-9880H for macOS.
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> let pool = rusty_pool::Builder::new().core_size(10).max_size(10).build(); //let pool = threadpool::ThreadPool::new(10); for _ in 0..10000000 {
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> rusty_pool 0.5.1:  | Windows | MacOS | Linux | |---------|-------|-------| | 221.6   | 293.07| 183.73|
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> rust-threadpool 1.8.1:  | Windows | MacOS | Linux | |---------|-------|-------| | 476.4   | 743.4 | 354.3 |
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> Next to the main thread there are 10 other threads submitting tasks to the pool.
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> | 7692.4   | 3656.2 | 7514.53|
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> | 10030.5  | 5810.5 | 9743.3 |
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> | 1967.93  | 698.8  | 2150.0 |
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> | 980.33   | 1224.6 | 677.0  |
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> Curiously, macOS heavily favours rusty_pool in this case while Windows and Linux favour rust-threadpool.
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> When testing 0.5.1 the performance for Windows appeared to be considerably worse, so the results for previous versions of rusty_pool were recalculated
>
> — [github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f054…](https://github.com/robinfriedli/rusty_pool/blob/da91ff92eafb97d6db29755f05465b4d91ff5929/README.md)

> job_receiver: Mutex<Receiver<Thunk<'static>>>,
>
> — [github.com/rust-threadpool/rust-threadpool/blob/a9dd15c278a8ab07d69…](https://github.com/rust-threadpool/rust-threadpool/blob/a9dd15c278a8ab07d694efb169348138823bb89d/src/lib.rs)

> Spawning 100000 trivial tasks/threadpool time:   [59.108 ms 59.549 ms 59.989 ms]
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> Spawning 100000 trivial tasks/rusty_pool time:   [40.203 ms 44.778 ms 49.612 ms]
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> Spawning 100000 trivial tasks/lagoon     time:   [15.124 ms 16.437 ms 17.871 ms]
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> Benchmarks were run on an AMD Ryzen 7 3700x with 16 threads.
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/README.md)

> rusty_pool = "0.6.0"
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/Cargo.toml)

> threadpool = "1.8"
>
> — [github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d4…](https://github.com/zesterer/lagoon/blob/85e47af0f84addc50a23a86e20bc3bf46d42b92f/Cargo.toml)

</details>
