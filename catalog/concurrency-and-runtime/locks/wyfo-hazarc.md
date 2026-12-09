# hazarc (wait-free AtomicArc with hazard-pointer-style slots)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Wait-free atomically swappable Arc that loaded 2.5x and stored 8.2x faster than arc-swap on an Apple M3, but loaded slightly slower than arc-swap on a Ryzen 5800X.

| | |
|---|---|
| **Beats** | arc-swap 1.8.0 (ArcSwap), the usual crate for read-mostly shared Arc values, and std RwLock<Arc<T>> |
| **Claimed result** | Median per operation, hazarc vs ArcSwap. Apple M3: load 0.77 ns vs 1.93 ns; contended load 4.046 ns vs 5.694 ns; load with spin 9.396 ns vs 11.1 ns; store 7.24 ns vs 59.61 ns. AMD Ryzen 7 5800X: load 4.15 ns vs 3.779 ns; contended load 26.99 ns vs 17.98 ns; load with spin 18.21 ns vs 19.16 ns; load with no free slot 9.845 ns vs 13.75 ns; store 10.47 ns vs 59.85 ns. That is 2.5x faster loads and 8.2x faster stores on the M3, and 0.91x loads, 0.67x contended loads and 5.7x faster stores on the 5800X (derived from page data). std RwLock read, one thread: 4.391 ns (M3) and 4.228 ns (5800X). |
| **Workload** | Single-threaded and contended microbenchmarks of load (with the guard dropped), load followed by a spin-loop hint, load when no slot is free, and store with 0 to 16 outstanding guards; RwLock<Arc<T>> read and read-then-clone at 1 to 16 threads |
| **Metric** | time per operation (median ns) |
| **Hardware** | Apple M3 (aarch64); AMD Ryzen 7 5800X (x86_64) |
| **Toolchain** | divan 0.1.21 (rustc version not stated) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target with atomics; MSRV 1.65; optional process-wide membarrier on Linux, Apple and FreeBSD |
| **Install** | cargo add hazarc |
| **Links** | [repository](https://github.com/wyfo/hazarc) · [documentation](https://docs.rs/hazarc) · [benchmark](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md) |

## Verdict

On an Apple M3, a hazarc load took 0.77 ns against 1.93 ns for ArcSwap (2.5x) and a store 7.24 ns against 59.61 ns (8.2x). On a Ryzen 7 5800X the uncontended load was slightly slower than ArcSwap (4.15 vs 3.779 ns), which the author calls surprising and cannot explain; stores were still 5.7x faster there. For the read-heavy use it targets, the win depends on the CPU.

**Why tier C:** First-party divan benchmark with public code and both CPUs named, but no OS, rustc version or flags.

## Use it when

- Read-mostly shared configuration or snapshots on ARM servers or Apple silicon, where loads were 2.5x faster than ArcSwap
- Workloads with frequent stores, which were 5.7x to 8.2x faster than ArcSwap on both CPUs

## Skip it when

- x86_64 read-heavy code already on arc-swap: the plain load was slightly slower there
- You want a mature, widely used crate: hazarc is at 0.2 and its reclamation scheme was still changing in late 2026

## How it is fast

Readers publish the pointer they are using in a per-thread hazard slot with a plain store, rather than the swap ArcSwap uses, and the critical path is fully inlined with cheaper thread-local storage; writers use load plus compare_exchange, so a store does not spin on failing compare-exchanges. On ARM the cheaper store matters; on x86 a SeqCst store compiles to a swap anyway, so the load advantage disappears.

## What it costs

- A fixed number of hazard slots per domain; when they run out, loads fall back to a slower path (6.019 ns on the M3, 9.845 ns on the 5800X)
- Lock-free reads still pay an atomic store per load, unlike a plain Arc clone held across many reads

## Problems with the evidence

- First-party results with no rustc version or OS
- The author says contended results are hard to compare because the store algorithms differ, and cannot explain the x86_64 load result
- Timer precision was 41 ns (M3) and 20 ns (5800X), far above the sub-nanosecond to few-nanosecond operations measured; divan batches iterations to compensate

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> The following benchmark compares `hazarc` with `arc-swap`, but also with standard `RwLock<Arc<T>>`.
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ### Apple M3 (aarch64)
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ arcswap_load                  1.91 ns       │ 5.531 ns      │ 1.93 ns       │ 1.95 ns       │ 9883    │ 20240384 ├─ arcswap_load_contended        1.991 ns      │ 12.24 ns      │ 5.694 ns      │ 5.784 ns      │ 13659   │ 13986816
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ arcswap_load_spin             10.94 ns      │ 36.65 ns      │ 11.1 ns       │ 11.23 ns      │ 15483   │ 7927296 ├─ arcswap_store                               │               │               │               │         │ │  ├─ 0                          58.95 ns      │ 149.1 ns      │ 59.61 ns      │ 59.87 ns      │ 12716   │ 1627648
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ hazarc_load                   0.689 ns      │ 2.805 ns      │ 0.77 ns       │ 0.761 ns      │ 11620   │ 47595520 ├─ hazarc_load_contended         0.71 ns       │ 20.36 ns      │ 4.046 ns      │ 4.493 ns      │ 8375    │ 17152000 ├─ hazarc_load_no_slot           5.816 ns      │ 58.5 ns       │ 6.019 ns      │ 6.132 ns      │ 13001   │ 13313024
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ hazarc_load_spin              9.234 ns      │ 26.32 ns      │ 9.396 ns      │ 9.454 ns      │ 18032   │ 9232384 ├─ hazarc_store                                │               │               │               │         │ │  ├─ 0                          6.671 ns      │ 17.57 ns      │ 7.24 ns       │ 7.099 ns      │ 11500   │ 11776000
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> │  ├─ t=1                        4.31 ns       │ 34.09 ns      │ 4.391 ns      │ 4.407 ns      │ 16992   │ 17399808
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ### AMD Ryzen 7 5800X (x86_64)
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ arcswap_load                  3.699 ns      │ 13.21 ns      │ 3.779 ns      │ 3.795 ns      │ 33597   │ 17201664 ├─ arcswap_load_contended        3.74 ns       │ 35.71 ns      │ 17.98 ns      │ 18.09 ns      │ 19576   │ 5011456 ├─ arcswap_load_no_slot          13.56 ns      │ 31.49 ns      │ 13.75 ns      │ 13.77 ns      │ 24999   │ 6399744
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ arcswap_load_spin             19.15 ns      │ 49.29 ns      │ 19.16 ns      │ 19.2 ns       │ 36505   │ 4672640 ├─ arcswap_store                               │               │               │               │         │ │  ├─ 0                          58.91 ns      │ 109 ns        │ 59.85 ns      │ 59.88 ns      │ 24695   │ 1580480
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ hazarc_load                   3.896 ns      │ 18.12 ns      │ 4.15 ns       │ 4.157 ns      │ 33447   │ 17124864 ├─ hazarc_load_contended         4.13 ns       │ 62.13 ns      │ 26.99 ns      │ 26.86 ns      │ 26874   │ 3439872
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ hazarc_load_no_slot           9.646 ns      │ 27.76 ns      │ 9.845 ns      │ 9.852 ns      │ 33411   │ 8553216
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> ├─ hazarc_load_spin              18.13 ns      │ 44.67 ns      │ 18.21 ns      │ 18.21 ns      │ 38727   │ 4957056 ├─ hazarc_store                                │               │               │               │         │ │  ├─ 0                          9.884 ns      │ 22.52 ns      │ 10.47 ns      │ 10.48 ns      │ 31624   │ 8095744
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> │  ├─ t=1                        4.169 ns      │ 16.1 ns       │ 4.228 ns      │ 4.233 ns      │ 32940   │ 16865280
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> Results on x86_64 are a bit surprising, as despite all the reasons given in the previous section, `AtomicArc::load` seems slightly slower than `ArcSwap::load`.
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> On ARM, `AtomicArc::load` is notably faster than `ArcSwap::load`. A few reasons explain this difference: `AtomicArc` uses a `store` instead of a `swap` in critical path, its thread-local storage is more efficient, and its critical path code is fully inlined.
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/benches/README.md)

> arc-swap = "1.8.0"
>
> — [github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382…](https://github.com/wyfo/hazarc/blob/88a091d6c61b9eeef50e52ddd7da18559f30382c/Cargo.toml)

</details>
