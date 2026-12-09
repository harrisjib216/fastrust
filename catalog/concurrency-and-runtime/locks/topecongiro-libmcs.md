# libmcs (MCS lock Mutex)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A std::sync::Mutex-compatible MCS queue lock; its one benchmark (1.23x over the 2017 std Mutex) uses a timer that drops whole seconds.

| | |
|---|---|
| **Beats** | std::sync::Mutex in March 2017 (a pthread mutex on Linux) |
| **Claimed result** | i5-5200U, 4 threads x 1000000 lock-and-increment loops: average elapsed 0.6711 s per thread for std::sync::Mutex vs 0.5476 s for libmcs::Mutex; about 1.23x (derived from page data) |
| **Workload** | 4 threads each taking the lock 1,000,000 times and incrementing a shared counter 100 times inside it |
| **Metric** | Average per-thread elapsed time (s) |
| **Hardware** | Intel Core i5-5200U @ 2.20GHz |
| **Toolchain** | cargo run --release (rustc version not stated) |
| **Measured** | 2017-03-09 |
| **Last commit** | 2018-02-04 |
| **Platforms** | Any with std |
| **Install** | cargo add libmcs |
| **Links** | [repository](https://github.com/topecongiro/libmcs) · [documentation](https://docs.rs/libmcs) · [benchmark](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md) |

## Verdict

The single result, 0.548 s against 0.671 s for std::sync::Mutex with 4 threads on a 2-core/4-thread laptop, comes from a harness that times each thread with Duration::subsec_nanos, which drops whole seconds, so any thread that ran 1 s or longer would be misreported. The author notes the result varies with thread count and critical-section length, the lock spins with no backoff, and std::sync::Mutex was replaced in Rust 1.62 by a futex lock that the catalog's std Mutex entry measures 2-4x faster than the old pthread one.

**Why tier C:** First-party run with the CPU named and the harness in the repository, but one configuration, no rustc version, and a timing bug in the harness.

## Skip it when

- General locking: std::sync::Mutex has been futex-based on Linux since Rust 1.62
- More threads than hardware threads, where spinning without backoff collapses (as the README warns)

## How it is fast

An MCS queue lock: each waiter spins on its own node's flag instead of a shared word, so handing the lock over touches one cache line and contention traffic stays local.

## What it costs

- Pure spinning burns CPU while waiting
- Unmaintained since 2018

## Problems with the evidence

- Per-thread time is start.elapsed().subsec_nanos(), which ignores whole seconds
- One configuration (4 threads on a 2-core/4-thread CPU)
- The baseline is the pre-1.62 pthread-based std Mutex

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> In my environment (`Intel(R) Core(TM) i5-5200U CPU @ 2.20GHz`), the result is as follows:
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md)

> The number of thread: 4, the number of loop: 1000000
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md)

> Elapsed time for std::sync::Mutex is 0.6711463212500001
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md)

> Elapsed time for libmcs::Mutex is 0.5476574297500001
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md)

> However, the result varies depening on parameters such as the number of threads or the length of critical section.
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/README.md)

> tx.send(start.elapsed().subsec_nanos()).unwrap();
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/src/main.rs)

> for _ in 0..100 {
>
> — [github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099…](https://github.com/topecongiro/libmcs/blob/9678601eb6e64eb0566293da6f350099d65126ae/src/main.rs)

</details>
