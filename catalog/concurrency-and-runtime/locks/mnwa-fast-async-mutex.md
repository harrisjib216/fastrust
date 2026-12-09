# fast-async-mutex (spinning async Mutex/RwLock)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🔴 abandoned

> Atomic-flag async mutex that busy-wakes waiting tasks instead of queueing them; its 1.2-1.5x wins come from an uncontended, spawn-dominated benchmark.

| | |
|---|---|
| **Beats** | tokio::sync::Mutex/RwLock (tokio 0.3), futures::lock::Mutex and smol's async Mutex |
| **Claimed result** | Mutex, 100 concurrent tasks: 49,844 ns vs tokio 60,833 ns (1.2x, derived from page data) vs futures 76,535 ns (1.5x, derived from page data); sequential: 22,685 ns vs tokio 31,924 ns vs futures 23,109 ns |
| **Workload** | Spawn 100 tasks on a multi-thread tokio runtime that each lock a counter and increment it (or 100 sequential block_on lock-and-increment calls); the lock is never held across an await |
| **Metric** | time per batch of 100 lock/increment operations (libtest bench) |
| **Hardware** | MacBook Pro (16-inch, 2019), 2.3 GHz 8-core Intel Core i9, 16 GB RAM |
| **OS** | macOS |
| **Measured** | 2020 |
| **Last commit** | 2020-12-06 |
| **Platforms** | Any async runtime |
| **Install** | cargo add fast-async-mutex |
| **Links** | [repository](https://github.com/Mnwa/fast-async-mutex) · [documentation](https://docs.rs/fast-async-mutex) · [benchmark](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md) |

## Verdict

The lock never registers a waiter: when try_acquire fails, poll calls waker.wake_by_ref() and returns Pending, so a blocked task is rescheduled immediately and busy-polls the executor until the lock frees. The benchmarks only cover 'without waiting' cases (100 tasks that each take the lock and add 1), so a contended holder that awaits I/O, where the spinning would burn CPU and starve other tasks, never appears. Those cases also spend most of their time spawning and joining 100 tasks per iteration, so the 49.8 vs 60.8 microseconds (tokio) gap says little about the lock itself. The baselines are tokio 0.3 and futures from 2020, and the crate has had no commit since December 2020.

**Why tier C:** First-party libtest benchmarks in the repository with the laptop CPU stated; no toolchain; the source shows the busy-wake design.

## Skip it when

- Choosing an async mutex on these numbers: waiting tasks spin through the executor
- Any lock held across an await point

## How it is fast

An AtomicBool compare-exchange with no waiter queue: an uncontended lock is one CAS, and a failed lock just wakes its own task so the executor polls it again.

## What it costs

- No fairness except in the Ordered variants, which also spin
- CPU burn under contention

## Problems with the evidence

- poll() wakes the task immediately when the lock is taken, so contention becomes executor busy-polling
- Benchmarks are dominated by spawning 100 tasks per iteration
- Baselines are tokio 0.3 and 2020 futures

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> It is a lib which provide asynchronous locking mechanisms, which used spinlock algorithm.
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> There is result of benchmarks which runs on `MacBook Pro (16-inch, 2019) 2,3 GHz 8-Core Intel Core i9 16GB RAM`
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::fast_async_mutex::tests::concurrency_without_waiting          ... bench:      49,844 ns/iter (+/- 3,223)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::fast_async_mutex::tests::step_by_step_without_waiting         ... bench:      22,685 ns/iter (+/- 18,466)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::futures::tests::concurrency_without_waiting                   ... bench:      76,535 ns/iter (+/- 12,181)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::futures::tests::step_by_step_without_waiting                  ... bench:      23,109 ns/iter (+/- 7,627)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::tokio::tests::concurrency_without_waiting                     ... bench:      60,833 ns/iter (+/- 11,640)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> test mutex::tokio::tests::step_by_step_without_waiting                    ... bench:      31,924 ns/iter (+/- 9,327)
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/README.md)

> pub(crate) fn store_waker(&self, waker: &Waker) {         waker.wake_by_ref();     }
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/src/inner.rs)

> let ths: Vec<_> = (0..num)                 .map(|_| {                     let mutex = mutex.clone();                     runtime.spawn(async move {                         let mut lock = mutex.lock().await;                         *lock += 1;
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/benchmarks/src/mutex/tokio.rs)

> tokio = { version = "0.3", features = ["full"] }
>
> — [github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f…](https://github.com/Mnwa/fast-async-mutex/blob/8ce212f214bc54362922f5e6fe47f96b2055d69c/benchmarks/Cargo.toml)

</details>
