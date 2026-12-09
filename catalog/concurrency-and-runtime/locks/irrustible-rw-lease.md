# rw_lease (single-atomic reader-writer lease)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> Reader-writer lease packed into one atomic word; its 2020 macOS numbers beat std's then-boxed locks on creation and uncontended reads but lost to std::Mutex under contention.

| | |
|---|---|
| **Beats** | std::sync::Mutex and std::sync::RwLock as of 2020 (pthread-backed and boxed on macOS) |
| **Claimed result** | Create: Mutex 110, RwLock 107, RWLease 1 ns; uncontended reads: 330731 (1.4) vs 417664 (1.77) vs 235656 (1) ns; contended reads: Mutex 1140321 (1) vs RwLock 2367186 (2.08) vs RWLease 1488557 (1.31) ns |
| **Workload** | Creating a lock; 1 thread doing 10,000 reads; 10 threads doing 1,000 reads each (thread spawn and join included in each iteration) |
| **Metric** | Nanoseconds per iteration (libtest #[bench]) |
| **Hardware** | 2015 MacBook Pro |
| **OS** | macOS (implied by the machine) |
| **Toolchain** | nightly (#![feature(test)]); version not stated |
| **Measured** | 2020 |
| **Last commit** | 2020-07-26 |
| **Platforms** | Any target with the needed atomics |
| **Install** | cargo add rw_lease |
| **Links** | [repository](https://github.com/irrustible/rw_lease) · [documentation](https://docs.rs/rw_lease) · [benchmark](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/README.md) |

## Verdict

The README's table from a 2015 MacBook Pro has RWLease creating in 1 ns against about 110 ns for std's Mutex and RwLock, and 10,000 uncontended reads in 235,656 ns against 330,731 ns (Mutex) and 417,664 ns (RwLock). Under contention std's Mutex was faster: 1,140,321 ns against 1,488,557 ns. The creation gap came from std boxing a pthread lock. Since Rust 1.62 std uses futex-based locks on Linux with no allocation, and since 1.63 Mutex::new and RwLock::new are const. The benchmarks also time thread spawn and join inside every iteration and need nightly, and RWLease's read returns an error the caller must spin on rather than blocking.

**Why tier C:** First-party numbers from nightly #[bench] code in the repository, with the machine named only as a 2015 MacBook Pro; no OS or rustc version.

## Use it when

- You want a non-blocking try-read/try-write primitive with reader draining and will handle the spin yourself

## Skip it when

- You need a blocking lock: std::sync::RwLock (futex-based on Linux since 1.62) or parking_lot
- Write-heavy or contended workloads, where std::Mutex was already faster in the README's own table

## How it is fast

All lock state (reader count, writer-waiting and writer-held flags) lives in a single atomic integer, so a read is one atomic update with no OS lock or allocation; readers that lose a race get an error back and spin instead of parking.

## What it costs

- Not a drop-in RwLock: read() and write() fail on contention and the caller must retry
- No fairness or parking; spinning burns CPU

## Problems with the evidence

- Measured against pre-1.62 std locks on macOS; std on Linux has used allocation-free futex locks since 1.62, and the lock constructors are const since 1.63, which removes the creation gap
- Every benchmark iteration includes spawning and joining threads, which dominates the timings
- Nightly-only #[bench] code using the since-deprecated spin_loop_hint

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> numbers from my 2015 macbook pro on an AtomicUsize (the default):
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/README.md)

> | Create            | 110          | 107            | 1              |
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/README.md)

> | Uncontended Reads | 330731 (1.4) | 417664 (1.77)  | 235656 (1)     |
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/README.md)

> | Contended Reads   | 1140321 (1)  | 2367186 (2.08) | 1488557 (1.31) |
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/README.md)

> b.iter(|| run(10, 1000));
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/benches/std_mutex.rs)

> Err(Blocked::LostRace) => {                             spin_loop_hint();
>
> — [github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d1…](https://github.com/irrustible/rw_lease/blob/30407b14b1ecb6b9145c0c56e05f9d10c04bc068/benches/rw_lease.rs)

> Rust's standard library now ships with a raw futex-based implementation of these locks on Linux, which is very lightweight and doesn't require extra allocation.
>
> — [blog.rust-lang.org/2022/06/30/Rust-1.62.0/](https://blog.rust-lang.org/2022/06/30/Rust-1.62.0/)

> The Condvar::new, Mutex::new, and RwLock::new functions are now callable in const contexts
>
> — [blog.rust-lang.org/2022/08/11/Rust-1.63.0/](https://blog.rust-lang.org/2022/08/11/Rust-1.63.0/)

</details>
