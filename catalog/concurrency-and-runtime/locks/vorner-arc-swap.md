# arc-swap (ArcSwap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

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

**Why tier D:** First-party docs with absolute timings for arc-swap only; the comparison with Mutex and RwLock is in words. The repository's criterion benchmarks include Mutex, RwLock and parking_lot (benches/background.rs), but no results are published.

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

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-05</summary>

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

</details>
