# tokio_rcu (RcuBox)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Linux-kernel-style RCU for Tokio: a read is one pointer load, much faster than arc-swap in the author's asymmetric benchmark; writes have long tails.

| | |
|---|---|
| **Beats** | arc-swap's ArcSwap for read-mostly shared data, run inside the same RCU-enabled Tokio runtime |
| **Claimed result** | Read-only, median run of 256 iterations × 8,192 reads per task: 1 task 20.5 ms (arc_swap) vs 655.1 µs (tokio_rcu); 64 tasks 130.9 ms vs 3.189 ms. Write while reading, 64 readers and 64 writers: median 11.65 ms vs 3.375 ms, but mean 11.73 ms vs 14.71 ms with a slowest run of 136.3 ms; 32 readers and 32 writers: mean 5.58 ms vs 11.97 ms. The README sums up reads as about 20x-40x and writes as about 2x faster on average. Read ratios of about 31x and 41x (derived from page data) |
| **Workload** | divan benchmarks: tasks on a shared multi-thread Tokio runtime with RCU enabled read an RcuBox<i32> or ArcSwap<i32> 8,192 times per iteration for 256 iterations, yielding between iterations; write benchmarks swap the value 8 times per iteration for 8 iterations while readers run |
| **Metric** | wall time per benchmark run (divan fastest, slowest, median and mean over 100 samples) |
| **Hardware** | 12th Gen Intel Core i7-12700 (described as 20-core in the README) |
| **Last commit** | 2026-10-23 |
| **Platforms** | Every platform Tokio supports; needs the tokio_unstable cfg and a runtime built with rcu_block_on or enable_rcu |
| **Install** | cargo add tokio_rcu, and build with RUSTFLAGS="--cfg tokio_unstable" |
| **Links** | [repository](https://github.com/roeeshoshani/tokio_rcu) · [documentation](https://docs.rs/tokio_rcu) · [benchmark](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md) |

## Verdict

The read gap is large in the author's runs: 20.5 ms vs 655.1 µs for one task, 130.9 ms vs 3.189 ms for 64. But the benchmark is not symmetric. The RCU readers take one read guard for each batch of 8,192 reads, while every arc_swap load creates and drops its own guard. The 'about 2x faster' writes hold for medians, but under heavy contention tokio_rcu's mean is worse (11.97 ms vs 5.58 ms with 32 readers and 32 writers; 14.71 ms vs 11.73 ms with 64 and 64), with outliers up to 136 ms. It also needs tokio_unstable and an RCU-enabled runtime.

**Why tier C:** First-party divan benchmarks in the repository with the CPU named; no toolchain, OS or flags stated.

## Use it when

- Read-mostly shared state in a Tokio application where read latency under many concurrent readers matters
- You can batch many reads under one read guard and accept slower, occasionally very slow, writes

## Skip it when

- You cannot build with tokio_unstable or control how the runtime is created
- Write-heavy or write-latency-sensitive use: mean write times under contention were worse than arc_swap's, with 127-136 ms outliers
- Code outside Tokio

## How it is fast

Readers enter a read-side critical section and dereference an atomic pointer with no writes to shared memory, so the cache line stays shared across cores. Writers swap the pointer and wait for a grace period, detected through Tokio's on_after_task_poll hook (each worker passing a quiescent state), before freeing the old value.

## What it costs

- Creating a read guard is unsafe in the benchmark code (RcuReadLockGuard::new)
- Depends on unstable Tokio hooks that can change between Tokio releases
- Writers wait for a grace period

## Problems with the evidence

- The RCU read benchmark holds one guard over 8,192 reads while the arc_swap benchmark builds a guard per load, which favours tokio_rcu
- Both sides ran on the RCU-enabled runtime, whose task-poll hook adds a small cost to every task
- Single machine, author-run; no toolchain or OS stated

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> here are the results of running the benchmarks on my 20-core `12th Gen Intel(R) Core(TM) i7-12700` cpu:
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ├─ 1 20.31 ms │ 36.78 ms │ 20.5 ms │ 20.84 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ╰─ 64 129.5 ms │ 136.8 ms │ 130.9 ms │ 131.3 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ├─ 1 630.6 µs │ 920.6 µs │ 655.1 µs │ 668.9 µs │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ╰─ 64 2.908 ms │ 3.997 ms │ 3.189 ms │ 3.3 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ├─ 32 reader tasks, 32 writer tasks 4.036 ms │ 7.58 ms │ 5.371 ms │ 5.58 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ╰─ 64 reader tasks, 64 writer tasks 9.776 ms │ 14.55 ms │ 11.65 ms │ 11.73 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ├─ 32 reader tasks, 32 writer tasks 1.089 ms │ 127.5 ms │ 3.071 ms │ 11.97 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> ╰─ 64 reader tasks, 64 writer tasks 2.04 ms │ 136.3 ms │ 3.375 ms │ 14.71 ms │ 100 │ 100
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> as you can see, `tokio_rcu`'s reads are faster than `arc_swap`'s reads (about 20x-40x faster on average).
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> furthermore, `tokio_rcu`'s writes are faster than `arc_swap`'s writes, by a small margin (about 2x faster on average).
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> this crate currently requires using the `tokio_unstable` configuration of tokio.
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/README.md)

> const NUM_READS_PER_ITERATION: usize = 8192;
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/benches/comparison.rs)

> const NUM_READ_ITERATIONS: usize = 256;
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/benches/comparison.rs)

> let guard = unsafe { RcuReadLockGuard::new() };
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/benches/comparison.rs)

> black_box(data.load());
>
> — [github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e1…](https://github.com/roeeshoshani/tokio_rcu/blob/78b3e266aaac5135f89b0af055e115cfbb974991/benches/comparison.rs)

</details>
