# arc-swap (ArcSwap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Atomic Arc swap with wait-free reads for read-mostly shared state; its edge over RwLock<Arc<T>> is stated in words, never measured in public.

| | |
|---|---|
| **Beats** | std RwLock<Arc<T>> and Mutex<Arc<T>> for read-mostly shared configuration; the docs' comparison dates from January 2021, before std's futex-based locks (Rust 1.62) |
| **Claimed result** | No numbers for the baseline. DefaultStrategy ballpark figures on the author's 'older computer': load ~30ns, uncontended or contended by other loads; load_full ~50ns uncontended and ~80-100ns with load_full on the same Arc in other threads; ~250ns per load with a heavy concurrent writer; stores 'generally low microseconds'. Read speed is described as similar to an uncontended Mutex. |
| **Workload** | Per-operation cost of ArcSwap::load, load_full and store with the default (hybrid debt-list) strategy; no benchmark or thread count is given for the figures. |
| **Metric** | latency |
| **Measured** | 2021-01 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Any target with std and atomic pointers; no_std only with the nightly experimental-thread-local feature |
| **Install** | cargo add arc-swap |
| **Links** | [repository](https://github.com/vorner/arc-swap) · [documentation](https://docs.rs/arc-swap) · [benchmark](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs) |

## Verdict

The docs claim 'several performance advantages' over RwLock but publish no numbers for RwLock or Mutex, only ballpark costs for arc-swap itself (~30ns per load, ~250ns with a heavy concurrent writer) on the author's 'older computer'. By the docs' own account an uncontended load costs about as much as an uncontended Mutex and a write can be slower than an uncontended RwLock, so the advantage is narrower than 'faster than RwLock': stable read cost when many threads read at once, which is plausible but unmeasured in public.

**Why tier B:** Independent numbers from the author of the competing hazarc crate, whose public divan benchmark times ArcSwap::load against RwLock::read on an Apple M3 and a Ryzen 7 5800X; arc-swap's own docs give only ballpark figures, and nobody has timed ArcSwap loads with many concurrent readers.

## Use it when

- Read-mostly shared state (configuration, routing tables) loaded on every request by many threads, updated rarely
- You need consistent read latency under contention more than the lowest uncontended cost

## Skip it when

- Uncontended or lightly shared access: the docs put a load at about the cost of an uncontended Mutex
- Write-heavy use: the docs call writes expensive and slower than an uncontended RwLock on some architectures
- You hold many guards per thread or keep them for a long time: loads past the few fast slots fall back to reference counting

## How it is fast

A load reads the pointer and records a 'debt' in one of a few per-thread slots instead of incrementing the Arc's reference count, so concurrent readers never write to a shared cache line. A writer swaps the pointer and pays any outstanding debts by bumping the count for those readers. Readers are wait-free and writers lock-free; nothing parks a thread.

## What it costs

- Substantial unsafe code: 1.9.4 and 1.9.5 (November 2026) fixed a use-after-free and a type confusion in the default strategy
- Writes cost more than with a lock
- Guards can keep old values alive longer than a RwLock read would

## Problems with the evidence

- The ballpark figures were added to the docs on 2021-01-02, before std's futex-based Mutex and RwLock in Rust 1.62 and before arc-swap 1.9.0 strengthened atomic orderings with an expected 'performance degradation'
- No published comparison with any lock: the repository's benchmarks against Mutex, RwLock and parking_lot have no published results
- Machine, toolchain and thread counts are not stated for the figures
- An independent run by wyfo, author of the competing hazarc crate (benchmark README updated December 2026, divan, Apple M3 and AMD Ryzen 7 5800X), put a single-threaded ArcSwap::load at a 1.93 ns median on the M3 and 3.779 ns on the Ryzen, against 4.391 ns and 4.228 ns for an uncontended RwLock::read; RwLock::read rose to a 744.8 ns median with 16 reader threads on the Ryzen, but ArcSwap loads were not run with multiple reader threads.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> There are several performance advantages of [`ArcSwap`] over [`RwLock`].
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/docs/performance.rs)

> The base line speed of read operations is similar to using an *uncontended* [`Mutex`].
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/docs/performance.rs)

> [`RwLock`] is slow to start with, [`ArcSwap`] mostly keeps its performance even when read by
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/docs/performance.rs)

> an *uncontended* [`Mutex`] and on some architectures even slower than uncontended
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/docs/performance.rs)

> There are some (very unscientific) [benchmarks] within the source code of the library
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/docs/performance.rs)

> The ballpark benchmark figures (my older computer) are around these
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> * Load (both uncontented and contented by other loads): ~30ns
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> * `load_full`: ~50ns uncontented, goes up a bit with other `load_full` in other threads on the
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> same `Arc` value (~80-100ns).
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> * Stores: Dependent on number of threads, but generally low microseconds.
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> * Loads with heavy concurrent writer (to the same `ArcSwap`): ~250ns.
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/src/strategy/mod.rs)

> static L: Lazy<RwLock<Arc<usize>>> = Lazy::new(|| RwLock::new(Arc::new(0)));
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/benches/background.rs)

> standard :-(. Expect some performance degradation (#198, #200).
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/CHANGELOG.md)

> * Fix use-after-free when strong and weak pointers to the same allocation are
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/CHANGELOG.md)

> * Fix `load` returning a value stored into a different instance (type confusion)
>
> — [github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975…](https://github.com/vorner/arc-swap/blob/c88f8bfad9e013fad3fd6e2bba26ac6b975edb55/CHANGELOG.md)

> The following benchmark compares `hazarc` with `arc-swap`, but also with standard `RwLock<Arc<T>>`.
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> ├─ arcswap_load                  1.91 ns       │ 5.531 ns      │ 1.93 ns       │ 1.95 ns
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> │  ├─ t=1                        4.31 ns       │ 34.09 ns      │ 4.391 ns      │ 4.407 ns
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> ├─ arcswap_load                  3.699 ns      │ 13.21 ns      │ 3.779 ns      │ 3.795 ns
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> │  ├─ t=1                        4.169 ns      │ 16.1 ns       │ 4.228 ns      │ 4.233 ns
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> │  ╰─ t=16                       4.451 ns      │ 1.107 µs      │ 744.8 ns      │ 663.4 ns
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

> Comparing it is thus somewhat biased, nevertheless, it gives a sort of baseline
>
> — [github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f51…](https://github.com/wyfo/hazarc/blob/972976c000349024822ec1f0b1b635f9b4c5f510/benches/README.md)

</details>
