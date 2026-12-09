# xutex (hybrid sync/async locks, against tokio::sync)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Mutex, RwLock, Semaphore and friends usable from both sync and async code: 2-6x faster than tokio::sync under contention in its table, on par with std for blocking use.

| | |
|---|---|
| **Beats** | tokio::sync RwLock and Semaphore for async code; std::sync and parking_lot for blocking code |
| **Claimed result** | RwLock read uncontended 6.4 ns vs tokio 28.9 ns vs std 5.7 ns; RwLock contended on a Tokio runtime (64 tasks) 449 µs vs 872 µs; Semaphore uncontended 6.3 ns vs 28.3 ns; Semaphore contended (64 tasks, 4 permits) 277 µs vs 1.67 ms; Notify round-trip 9.3 ns vs 12.9 ns |
| **Workload** | Uncontended RwLock/Semaphore/Notify operations and 64 Tokio tasks contending for an RwLock (7:1 read/write) or a 4-permit Semaphore |
| **Metric** | time per operation or per contended batch (Criterion) |
| **Hardware** | Linux x86-64, 16 logical cores |
| **OS** | Linux |
| **Last commit** | 2026-09-03 |
| **Platforms** | Any Rust target; runtime-agnostic (Tokio, async-std, monoio) |
| **Install** | cargo add xutex |
| **Links** | [repository](https://github.com/fereidani/xutex) · [documentation](https://docs.rs/xutex) · [benchmark](https://github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3b1cba/README.md) |

## Verdict

The published table backs a 1.9-6x lead over tokio::sync under contention (RwLock 449 µs vs 872 µs, Semaphore 277 µs vs 1.67 ms) and about 4.5x uncontended, but for blocking use it matches std and parking_lot rather than beating them, and the headline 'up to 50x faster than standard sync mutexes in single-threaded async runtimes' has no published number behind it; the Mutex itself has no results in the README, only 'expected' figures.

**Why tier C:** First-party Criterion results with the bench file in the repository; the machine is described only as 'Linux x86-64, 16 logical cores', with no CPU model or rustc version.

## Use it when

- Async code contending on tokio::sync RwLock or Semaphore
- A lock shared between blocking threads and async tasks

## Skip it when

- Purely synchronous code: it measured on par with std and parking_lot
- Relying on the 50x headline, which has no published measurement

## How it is fast

The lock state is a single AtomicPtr acquired with one CAS on the fast path; waiters are stack-allocated intrusive nodes in a pooled queue, so contended waits allocate nothing per waiter, and the same object serves blocking threads and async tasks.

## What it costs

- A newer, less battle-tested primitive than tokio::sync or parking_lot

## Problems with the evidence

- CPU model and toolchain not stated
- No published Mutex numbers; the 50x claim is unsupported

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Up to 50× faster than standard sync mutexes in single-threaded async runtimes, and 2–6× faster than `tokio::sync` primitives under contention on multi-threaded runtimes.
>
> — [github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3…](https://github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3b1cba/README.md)

> Sample results for the newer primitives (Linux x86-64, 16 logical cores; `cargo bench`):
>
> — [github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3…](https://github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3b1cba/README.md)

> | `RwLock` read, uncontended                           |  6.4 ns |   28.9 ns | 5.7 ns |      6.3 ns | | `RwLock` write, uncontended                          |  6.6 ns |         — | 5.7 ns |      5.6 ns | | `RwLock` contended, tokio rt (64 tasks, 7:1 r/w)     |  449 µs |    872 µs |      — |           — | | `Semaphore` acquire/release, uncontended             |  6.3 ns |   28.3 ns |      — |       …
>
> — [github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3…](https://github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3b1cba/README.md)

> **Expected Performance** (varies by hardware):
>
> — [github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3…](https://github.com/fereidani/xutex/blob/d97a9ba4bb3ba1c555b5a0cc35f3e429cd3b1cba/README.md)

</details>
