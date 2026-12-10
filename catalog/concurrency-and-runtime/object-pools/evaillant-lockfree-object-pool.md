# lockfree-object-pool (LinearObjectPool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSL-1.0` · 🟡 stale

> Lock-free object pool of 32-slot pages; beats plain allocation and Mutex<Vec<T>> on creation and one-at-a-time hand-off, but was 9x slower than plain allocation with thousands of objects out.

| | |
|---|---|
| **Beats** | Plain allocation through the crate's own NoneObjectPool (a new Vec<u8> with 16 KiB capacity per pull, freed on drop; global allocator not stated) and its MutexObjectPool, a std Mutex<Vec<T>>; object-pool 0.5 and sharded-slab 0.1's Pool are in the same runs |
| **Claimed result** | README tables (version 0.1.3), LinearObjectPool vs NoneObjectPool (plain allocation) vs MutexObjectPool: pull from a growing pool 0.23732 vs 1.2848 vs 1.3107 us on one thread, 0.38913 vs 0.62509 vs 1.5178 us on five threads (object-pool 0.26224); drop 7.5379 vs 111.81 vs 26.108 ns, five threads 41.707 vs 93.585 vs 101.86 ns; one writer to one reader 43.876 vs 529.75 vs 429.29 ns, five to five 326.92 vs 722.35 vs 409.99 ns. Criterion reports committed with the reuse benchmark (version 0.1.5), means: pull from a growing pool 218.61 vs 909.15 vs 930.07 ns (4.2x faster than allocation), five threads 246.41 vs 484.61 ns vs 1.0454 us; drop 5.5739 vs 14.723 vs 11.711 ns; one writer to one reader 36.512 vs 251.49 vs 58.496 ns (6.9x), five to five 418.52 vs 515.06 vs 499.78 ns (1.23x); reuse, 8192 pulls from a pool holding 16384 returned objects, 3.0542 ms vs 335.32 us vs 463.58 us (9.1x slower than allocation, 6.6x slower than the Mutex pool) (ratios derived from page data). |
| **Workload** | Criterion benchmarks on Vec<u8> objects created with 16 KiB capacity and a no-op reset: pulling objects that are kept, so the pool grows and creates new objects; dropping them; both from five threads; pulling in 1 or 5 writer threads and dropping in 1 or 5 reader threads after a queue; and, in 2024 only, pulling 8192 objects in a batch from a pool already holding 16384 returned ones. |
| **Metric** | time |
| **Toolchain** | Not stated; criterion 0.5.1 for the 2024 reports (0.7 in the current Cargo.toml), rustc version and allocator not stated |
| **Measured** | 2024-02-27 |
| **Last commit** | 2025-09-29 |
| **Platforms** | Any target with std and 32-bit atomics; no dependencies |
| **Install** | cargo add lockfree-object-pool |
| **Links** | [repository](https://github.com/EVaillant/lockfree-object-pool) · [documentation](https://docs.rs/lockfree-object-pool) · [benchmark](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md) |

## Verdict

In the README's January 2021 tables and the author's February 2024 rerun, LinearObjectPool beats plain allocation and the Mutex<Vec<T>> pool when objects are created for the first time, dropped, or handed to another thread one at a time (4.2x faster creation and 6.9x faster one-to-one hand-off than allocation in 2024). But in the 2024 reuse benchmark, the case a pool exists for, pulling 8192 objects back out of a pool holding 16384, it took 3.0542 ms against 335.32 us for plain allocation and 463.58 us for the Mutex pool, because every pull scans the pages from the first.

**Why tier B:** First-party criterion benchmarks with reports committed (no CPU, OS, allocator or rustc stated), plus a September 2026 run by the author of the competing par-buffer-pool crate that times pull-and-drop against fresh allocation and object-pool's Mutex pool with CPU, OS, allocator and rustc stated and the harness published.

## Use it when

- Few objects are out at a time and each is pulled and dropped quickly, often on different threads, such as buffers passed through a queue: the one-to-one hand-off was 36.512 ns against 251.49 ns for plain allocation in 2024
- Returning objects must be cheap on the hot path: a drop is one atomic fetch_or

## Skip it when

- Thousands of objects are held at once: with 16384 pooled and 8192 pulled, LinearObjectPool was 9.1x slower than allocating new Vecs and 6.6x slower than a Mutex<Vec<T>> pool
- The objects are plain buffers the global allocator already recycles quickly: in the same reuse run the Mutex pool and object-pool were both about 1.38x slower than not pooling
- The pool should give memory back: pages are freed only when the pool is dropped

## How it is fast

LinearObjectPool keeps objects in a linked list of pages of 32 slots, each page with an AtomicU32 bitmap of free slots. A pull walks the list from the first page and claims a slot by clearing the lowest set bit with a compare-and-swap loop; a drop runs the reset closure and sets the bit back with one fetch_or, so returning an object takes no lock and frees nothing. When every page is full, a new page of 32 freshly initialized objects is appended with a compare-and-swap. The cost of a pull grows with the number of full pages in front of the first free slot, which is what the reuse benchmark exposes. SpinLockObjectPool and MutexObjectPool are a Vec stack behind a spin lock or a std Mutex.

## What it costs

- Memory only grows: pages of 32 objects are added as needed and released when the pool is dropped
- Pull cost grows with the number of objects in use
- unsafe code around UnsafeCell slots, with no loom or Miri testing in the repository
- Boost Software License 1.0 rather than the usual MIT or Apache-2.0

## Problems with the evidence

- The README's tables date from January 2021 (version 0.1.3) and were not regenerated; the criterion reports committed in February 2024 differ by up to 2x (one-to-one hand-off with plain allocation 529.75 ns then, 251.49 ns in 2024) and are the only results for the reuse benchmark.
- No CPU, OS, global allocator or rustc version is stated, and only the author has run the benchmarks.
- The allocation benchmarks never return objects, so they measure creating new ones (32 at a time for LinearObjectPool), not reuse; object-pool is given 4 KiB Vecs there while the others get 16 KiB.
- The multi-threaded and hand-off harnesses divide elapsed time by five whatever the thread count, so the one-writer figures are a fifth of the time per message.
- The Vecs reserve capacity but are never written and reset is a no-op, so no benchmark includes touching the memory or resetting an object.
- In September 2026 the author of par-buffer-pool, a competing pool crate, timed LinearObjectPool from lockfree-object-pool 0.1.6 on an AMD Ryzen 9 9950X3D (Linux, glibc malloc, rustc 1.97.1, best of five, harness published): a lease and drop took 9.8 ns on one thread against 26.9 ns for a fresh 1 KiB vec![0u8; N] and 16.1 ns for object-pool 0.6, while with 32 rayon workers and near-zero work it cost 43.0 ns per task against 1.4 ns for a fresh buffer and 1,551.4 ns for object-pool; each thread held at most one object at a time, so the slow scan with thousands out was not exercised.

## Evidence

<details>
<summary>47 quotes from the sources, checked 2026-12-10</summary>

> Some implementations are lockfree : * LinearObjectPool * SpinLockObjectPool  Other use std::Mutex : * MutexObjectPool  And NoneObjectPool basic allocation without pool.
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

>  ObjectPool | Duration in Monothreading (us) | Duration Multithreading (us)
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> NoneObjectPool|1.2848|0.62509
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> MutexObjectPool|1.3107|1.5178
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> LinearObjectPool|0.23732|0.38913
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> [`crate 'object-pool'`]|0.77533|0.26224
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

>  ObjectPool | 1 Reader - 1 Writter (ns) | 5 Reader - 1 Writter (ns) | 1 Reader - 5 Writter (ns) | 5 Reader - 5 Writter (ns)
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> NoneObjectPool|529.75|290.47|926.05|722.35
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> MutexObjectPool|429.29|207.17|909.88|409.99
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> LinearObjectPool|43.876|163.18|365.56|326.92
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> ObjectPool | Duration in Monothreading (ns) | Duration Multithreading (ns)
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> NoneObjectPool|111.81|93.585
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> MutexObjectPool|26.108|101.86
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> LinearObjectPool|7.5379|41.707
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> Mean 198.61 ns 218.61 ns 238.80 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/linear%20object%20poll/report/index.html)

> Mean 891.66 ns 909.15 ns 923.16 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/none%20object%20poll/report/index.html)

> Mean 912.68 ns 930.07 ns 944.26 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/mutex%20object%20poll/report/index.html)

> Mean 218.01 ns 246.41 ns 278.38 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/linear%20object%20poll/report/index.html)

> Mean 451.05 ns 484.61 ns 516.92 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/none%20object%20poll/report/index.html)

> Mean 943.75 ns 1.0454 µs 1.1443 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/mutex%20object%20poll/report/index.html)

> Mean 5.4855 ns 5.5739 ns 5.6856 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/linear%20object%20poll/report/index.html)

> Mean 14.437 ns 14.723 ns 15.087 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/none%20object%20poll/report/index.html)

> Mean 11.630 ns 11.711 ns 11.817 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/mutex%20object%20poll/report/index.html)

> Mean 36.125 ns 36.512 ns 36.974 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/linear%20object%20poll/report/index.html)

> Mean 238.64 ns 251.49 ns 263.93 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/none%20object%20poll/report/index.html)

> Mean 55.954 ns 58.496 ns 62.443 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/mutex%20object%20poll/report/index.html)

> Mean 413.27 ns 418.52 ns 423.91 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/linear%20object%20poll/report/index.html)

> Mean 500.75 ns 515.06 ns 529.45 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/none%20object%20poll/report/index.html)

> Mean 492.47 ns 499.78 ns 508.16 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/mutex%20object%20poll/report/index.html)

> Mean 3.0440 ms 3.0542 ms 3.0673 ms
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/linear%20object%20poll/report/index.html)

> Mean 333.44 µs 335.32 µs 338.36 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/none%20object%20poll/report/index.html)

> Mean 461.72 µs 463.58 µs 466.55 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/mutex%20object%20poll/report/index.html)

> Mean 461.18 µs 463.06 µs 465.40 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/crate%20%27object-pool%27/report/index.html)

> const VEC_SIZE: usize = 16384;     const BATCH_SIZE: usize = 8192;
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

> lockfree_object_pool::NoneObjectPool::new(|| Vec::<u8>::with_capacity(16 * 1024)),
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

> object_pool::Pool::<Vec<u8>>::new(32, || Vec::with_capacity(4096)),
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

> let duration = start.elapsed() / 5;
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench_generic.rs)

> data: [UnsafeCell<T>; 32],
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/src/page.rs)

> let (page, page_id) = self.head.alloc(&self.init);
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/src/linear_object_pool.rs)

> criterion = "0.5.1"
>
> — [github.com/EVaillant/lockfree-object-pool/blob/3e85eb7bd4f44160bdf6…](https://github.com/EVaillant/lockfree-object-pool/blob/3e85eb7bd4f44160bdf666c424a230df67467296/Cargo.toml)

> | CPU | AMD Ryzen 9 9950X3D — 16 cores / 32 hardware threads, 1 socket / 1 NUMA node, max boost ≈ 5.7 GHz, `performance` governor |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | Rust | rustc 1.97.1, release profile, `stats` feature off |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | Competitors | object-pool 0.6.0, opool 0.2.0, swimmer 0.3.0, lockfree-object-pool 0.1.6, rayon 1.12.0 (all latest as of the date above) |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | fresh `vec![0u8; N]` | 26.9 | 153 | **241.2** | **1 375** |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | fresh `vec![0u8; N]` | 1.4 | +1.2 | 46.2 | +15.2 | 3 134 | +942 |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | lockfree-object-pool 0.1 | 9.8 | 56 | 10.4 | 59 |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | lockfree-object-pool 0.1 | 43.0 | +42.8 | 80.7 | +49.7 | 1 893 | −300 |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

</details>
