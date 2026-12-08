# sharded-slab (lock-free concurrent slab and pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Lock-free sharded slab and object pool; beats a locked Slab under contention in charts only, and lost to plain allocation and Mutex<Vec<T>> when objects cross threads in a competitor's runs.

| | |
|---|---|
| **Beats** | RwLock<slab::Slab> (std RwLock, 2019) in its own charts; in lockfree-object-pool's benchmarks of sharded_slab::Pool, plain allocation (a new Vec with 16 KiB capacity per object) and a std Mutex<Vec<T>> pool |
| **Claimed result** | sharded-slab README (October 2019): 'significantly better performance' than slab behind a lock when shared across threads, charts only; at 5000 items per thread the RwLock<Slab> line reaches about 135 ms against well under 1 ms for sharded-slab, and on one thread sharded-slab takes about 247 us against about 30 us for an unlocked Slab and about 296 us for an uncontended RwLock<Slab> (read from the chart images, derived from page data). lockfree-object-pool's runs, sharded_slab::Pool vs NoneObjectPool (plain allocation) vs MutexObjectPool. README (lockfree-object-pool 0.1.3): create 1.6264 vs 1.2848 vs 1.3107 us on one thread, 0.82607 vs 0.62509 vs 1.5178 us on five threads; drop 7.0394 vs 111.81 vs 26.108 ns, five threads 10.283 vs 93.585 vs 101.86 ns; one writer to one reader 525.82 vs 529.75 vs 429.29 ns, five to five 1289.2 vs 722.35 vs 409.99 ns. Criterion reports committed with lockfree-object-pool 0.1.5, means: create 94.141 vs 909.15 vs 930.07 ns (9.7x faster than allocation), five threads 650.43 vs 484.61 ns vs 1.0454 us; drop 4.8864 vs 14.723 vs 11.711 ns, five threads 3.9711 vs 84.197 vs 155.14 ns; one writer to one reader 414.52 vs 251.49 vs 58.496 ns (1.65x slower than allocation, 7.1x slower than the Mutex pool), five to five 1.1214 us vs 515.06 vs 499.78 ns (2.18x slower) (ratios derived from page data). |
| **Workload** | sharded-slab's charts: four threads each inserting and then removing 100 to 5000 usize values in a shared slab, and the same on one thread. lockfree-object-pool's benchmarks: Pool entries holding a Vec with 16 KiB capacity and a no-op clear, created and kept (so the pool grows), dropped, both on one and five threads, and created in writer threads and dropped in reader threads after a queue. |
| **Metric** | time |
| **Toolchain** | Not stated; criterion 0.3 for sharded-slab's charts, criterion 0.5.1 for lockfree-object-pool's 2024 reports |
| **Measured** | 2024-02-27 |
| **Last commit** | 2026-01-20 |
| **Platforms** | All targets with std and thread-local storage; MSRV 1.42; loom-tested |
| **Install** | cargo add sharded-slab |
| **Links** | [repository](https://github.com/hawkw/sharded-slab) · [documentation](https://docs.rs/sharded-slab) · [benchmark](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md) |

## Verdict

Its own claim, far faster than RwLock<slab::Slab> when four threads insert and remove at once, is shown only in two 2019 chart images, where it was also about 8x slower than an unlocked Slab on one thread, more than the 'small constant-factor overhead' the README describes. The only text numbers, from lockfree-object-pool's runs of its Pool, show cheap drops (4.8864 vs 14.723 ns for plain allocation in 2024), but objects pulled on one thread and dropped on another were 1.65x to 2.18x slower than plain allocation and 7x slower than a Mutex<Vec<T>> pool one-to-one in 2024, and level with or slower than both in 2021.

**Why tier B:** The text numbers come from lockfree-object-pool's public criterion benchmarks, run by the author of a competing crate with no CPU, OS or rustc stated; sharded-slab's own comparison with RwLock<Slab> exists only as chart images.

## Use it when

- Many threads insert, look up and remove entries in a shared slab, where a Mutex or RwLock around slab::Slab serializes every operation
- Values are created and dropped mostly on the same thread, where drops were 4.8864 ns against 14.723 ns for freeing a Vec in the 2024 run

## Skip it when

- One thread owns the slab: the README says plain slab is better, and its chart shows it several times faster
- Objects are created on one thread and dropped on another, where the Pool was 1.65x to 2.18x slower than plain allocation in the 2024 run
- A simple object pool is enough: a Mutex<Vec<T>> pool was 7.1x faster in the one-to-one hand-off

## How it is fast

The slab is split into one shard per thread, each a set of pages that double in size from 32 slots. A thread inserts only into its own shard, taking a slot from a local free list without contention; a slot freed by its owning thread goes back on that list, and a slot freed by another thread is pushed onto the page's lock-free remote stack, which the owner takes in one swap when its local list runs dry. Keys pack the thread id, page, slot and a generation counter, so lookups need no lock and stale keys miss. Pool clears entries in place through the Clear trait, keeping their heap allocations for reuse.

## What it costs

- Constant-factor overhead against an unlocked slab::Slab on a single thread
- Capacity is fixed by the Config: maximum threads, pages and generation bits are compile-time limits, and insert returns None when a shard is full
- Pool needs T: Default + Clear, and entries are cleared rather than dropped
- Substantial unsafe code, checked with loom

## Problems with the evidence

- sharded-slab's own results are two chart images from October 2019 (the screenshot names suggest macOS) with no axis values in text, no CPU and no rustc version; the RwLock they used predates std's 2022 lock rewrite.
- The README says five threads; the benchmark spawns four worker threads plus the timing thread.
- The text numbers come from a competing crate's benchmarks, which measure the Pool API with 16 KiB Vecs, not the Slab API the README charts; no CPU, OS or rustc stated.
- The README of lockfree-object-pool (2021) and its committed 2024 reports disagree sharply on creation (1.6264 us vs 94.141 ns), so neither run is a stable reference.
- The hand-off harness divides elapsed time by five whatever the thread count.
- No Mutex<Slab> or RwLock<Slab> numbers in text, and none from a current Rust toolchain.

## Evidence

<details>
<summary>41 quotes from the sources, checked 2026-12-08</summary>

> when the slab is shared across multiple threads, this crate offers significantly better performance than `slab`.
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> However, the lock free slab introduces some additional constant-factor overhead. This means that in use-cases where a slab is _not_ shared by multiple threads and locking is not required, `sharded-slab` will likely offer slightly worse performance.
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> The first shows the results of a benchmark where an increasing number of items are inserted and then removed into a slab concurrently by five threads. It compares the performance of the sharded slab implementation with a `RwLock<slab::Slab>`:
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> These benchmarks demonstrate that, while the sharded approach introduces a small constant-factor overhead, it offers significantly better performance across concurrent accesses.
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> <img width="1124" alt="Screen Shot 2019-10-01 at 5 09 49 PM" src="https://user-images.githubusercontent.com/2796466/66078398-cd6c9f80-e516-11e9-9923-0ed6292e8498.png">
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> **Note**: This crate is currently experimental.
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/README.md)

> const N_INSERTIONS: &[usize] = &[100, 300, 500, 700, 1000, 3000, 5000];
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/benches/bench.rs)

> let bench = MultithreadedBench::new(Arc::new(RwLock::new(slab::Slab::new())));
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/benches/bench.rs)

> (0..i).map(|i| slab.write().unwrap().insert(i)).collect();
>
> — [github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1…](https://github.com/hawkw/sharded-slab/blob/168eae462779e2faac2e49012c2bf4e1dfb34997/benches/bench.rs)

>  ObjectPool | Duration in Monothreading (us) | Duration Multithreading (us)
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> NoneObjectPool|1.2848|0.62509
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> MutexObjectPool|1.3107|1.5178
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> [`crate 'sharded-slab'`]|1.6264|0.82607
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

> [`crate 'sharded-slab'`]|525.82|775.79|966.87|1289.2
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

> [`crate 'sharded-slab'`]|7.0394|10.283
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> * [`crate 'sharded-slab'`]: I like pull interface but i dislike
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/README.md)

> Mean 89.568 ns 94.141 ns 98.808 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/crate%20%27sharded-slab%27/report/index.html)

> Mean 891.66 ns 909.15 ns 923.16 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/none%20object%20poll/report/index.html)

> Mean 912.68 ns 930.07 ns 944.26 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/allocation/mutex%20object%20poll/report/index.html)

> Mean 578.00 ns 650.43 ns 723.02 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/crate%20%27sharded-slab%27/report/index.html)

> Mean 451.05 ns 484.61 ns 516.92 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/none%20object%20poll/report/index.html)

> Mean 943.75 ns 1.0454 µs 1.1443 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20allocation/mutex%20object%20poll/report/index.html)

> Mean 4.8211 ns 4.8864 ns 4.9714 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/crate%20%27sharded-slab%27/report/index.html)

> Mean 14.437 ns 14.723 ns 15.087 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/none%20object%20poll/report/index.html)

> Mean 11.630 ns 11.711 ns 11.817 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/free/mutex%20object%20poll/report/index.html)

> Mean 3.0073 ns 3.9711 ns 5.6429 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20free/crate%20%27sharded-slab%27/report/index.html)

> Mean 76.296 ns 84.197 ns 92.009 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20free/none%20object%20poll/report/index.html)

> Mean 150.33 ns 155.14 ns 160.20 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/multi%20thread%20free/mutex%20object%20poll/report/index.html)

> Mean 395.41 ns 414.52 ns 433.84 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/crate%20%27sharded-slab%27/report/index.html)

> Mean 238.64 ns 251.49 ns 263.93 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/none%20object%20poll/report/index.html)

> Mean 55.954 ns 58.496 ns 62.443 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_1%20nb_readder_1)/mutex%20object%20poll/report/index.html)

> Mean 1.0579 µs 1.1214 µs 1.1866 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/crate%20%27sharded-slab%27/report/index.html)

> Mean 500.75 ns 515.06 ns 529.45 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/none%20object%20poll/report/index.html)

> Mean 492.47 ns 499.78 ns 508.16 ns
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/forward%20msg%20from%20pull%20(nb_writter_5%20nb_readder_5)/mutex%20object%20poll/report/index.html)

> _data: Vec::with_capacity(16 * 1024),
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

</details>
