# trc (Trc, a thread-reference-counted smart pointer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Atomics and concurrent counters](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Biased reference counting instead of Arc: up to 8.92x faster on clone-heavy loops, but threads in its benchmark never run concurrently.

| | |
|---|---|
| **Beats** | std::sync::Arc (and std::rc::Rc for single-threaded code) |
| **Claimed result** | 100 clones: 423.020 ns vs 1273.200 ns (Arc); 500000 clones x 100 threads run one after another: 71.490 ms vs 638.180 ms (8.92x faster); single clone 26.913 ns vs 33.803 ns |
| **Workload** | Criterion loops cloning and dereferencing a Trc<i32> or Arc<i32>, on one thread or in 100 threads spawned and joined one at a time (1,000 to 500,000 clones each). |
| **Metric** | time (Criterion mean) |
| **Hardware** | Intel Xeon E3-1535M, Intel Xeon Platinum 8358, ARM Neoverse-N1, Apple M1 Max |
| **OS** | WSL2 Ubuntu 22.04, Ubuntu 20.04, Debian, macOS 13.4.1 |
| **Measured** | 2023 |
| **Last commit** | 2024-02-08 |
| **Platforms** | Any |
| **Install** | cargo add trc |
| **Links** | [repository](https://github.com/EricLBuehler/trc) · [documentation](https://docs.rs/trc) · [benchmark](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md) |

## Verdict

Trc keeps a non-atomic per-thread count plus an atomic count of threads, so repeated clones on one thread skip atomic read-modify-writes. Its Criterion tables show 100 clones in 423.020 ns against 1273.200 ns for Arc, and 500,000 clones in each of 100 threads in 71.490 ms against 638.180 ms (8.92x). But the 'multiple threads' benchmarks spawn and join each thread before starting the next, so there is never any contention and the gain is non-atomic versus uncontended atomic increments; a single clone is 26.913 vs 33.803 ns with construction included, deref is identical, and plain Rc beats both on one thread. Trc is !Send, so crossing threads needs an extra SharedTrc conversion. The numbers date from 2023.

**Why tier C:** First-party; Criterion benches are public and four test machines are named, but the toolchain is not stated and the multi-thread benchmark never runs threads concurrently.

## Use it when

- A shared object is cloned and dropped many times within each thread, but rarely moved between threads

## Skip it when

- Single-threaded code (use Rc) or code that clones a handful of times (allocation cost dominates)
- You need Send/Sync handles that coerce to trait objects on stable Rust

## How it is fast

Each thread owns a plain, non-atomic local reference count; only the count of threads holding the object is atomic, so clones and drops within a thread are ordinary increments rather than locked atomic operations.

## What it costs

- Trc is !Send and !Sync; sending to another thread goes through SharedTrc, and Trc::new makes an extra allocation per thread

## Problems with the evidence

- The multi-thread benchmarks join each thread before spawning the next, so contention is never measured
- Results from 2023; the intro's '3.81x Arc's time for Clones' does not match the table, which shows about 3x

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Trc | 423.020ns | | Arc | 1273.200ns |
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md)

> | Trc | 26.913ns | | Arc | 33.803ns | | Rc | 11.228ns |
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md)

> ### Multiple Threads Drop and Clone (500000 times) | Type | Mean time | | --- | ----------- | | Trc | 71.490ms | | Arc | 638.180ms |  8.92x faster
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md)

> However, after the initial allocations, `Trc` performs very well - 3.81x `Arc`'s time for Clones.
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md)

> - WSL2 5.15.90 + Intel Xeon E3-1535M (x86_64)
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/BENCHMARKS.md)

> for _ in 0..100 {         let shared = SharedTrc::from_trc(&trc);         thread::spawn(|| {
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/benches/benchmark.rs)

> To soundly implement thread safety  `Trc`  is  `!Send`  and  `!Sync`
>
> — [github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50…](https://github.com/EricLBuehler/trc/blob/22721dae23b95c220684653e90ec90df50c97d4e/README.md)

</details>
