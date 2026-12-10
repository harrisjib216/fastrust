# object-pool

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Object pool on a parking_lot Mutex<Vec<T>>; a 25 ns pull-and-return beats allocating a buffer by 1.7-3x below 16 MiB, but was 1.38x slower with many buffers out in a third-party run.

| | |
|---|---|
| **Beats** | Plain allocation: Vec::<u8>::with_capacity(size) allocated and dropped each iteration on the global allocator (not stated which), 4 KiB to 3 GiB; also lockfree-object-pool's NoneObjectPool (a new 16 KiB Vec per pull) in that crate's 2024 reuse run |
| **Claimed result** | BENCHMARK.md (object-pool 0.5.0), try_pull and drop vs Vec::with_capacity and drop, one thread: 4 KiB 25.149 vs 74.536 ns (3.0x), 16 KiB 25.151 vs 69.349 ns (2.8x), 1 MiB 25.299 vs 43.257 ns (1.7x), 16 MiB 44.080 ns to allocate; 32 MiB 26.883 ns vs 3.7670 us (140x), 1 GiB 25.172 ns vs 6.7110 us (267x). lockfree-object-pool's reuse benchmark (object-pool 0.5), 8192 pulls of 16 KiB Vecs from a pool holding 16384: 463.06 us vs 335.32 us for plain allocation, 1.38x slower (ratios derived from page data). |
| **Workload** | A Pool<Vec<u8>> holding one Vec with 4 KiB to 3 GiB of capacity: try_pull, then drop to return it, per iteration; against Vec::<u8>::with_capacity(size) created and dropped per iteration. Memory is reserved but never written. Third-party: 8192 pulls in a batch from a pool of 16384 Vecs with 16 KiB capacity, against allocating 8192 new ones. |
| **Metric** | time |
| **Toolchain** | Not stated; criterion 0.3, parking_lot 0.10, rustc version not stated |
| **Measured** | 2020-05-01 |
| **Last commit** | 2026-03-16 |
| **Platforms** | All targets with std; depends on parking_lot |
| **Install** | cargo add object-pool |
| **Links** | [repository](https://github.com/CJP10/object-pool) · [documentation](https://docs.rs/object-pool) · [benchmark](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md) |

## Verdict

The May 2020 numbers hold for what they measure: taking the pool's one Vec and putting it back costs about 25 ns on one thread against 43 to 75 ns to allocate and free an empty Vec up to 16 MiB, and the 140x to 267x gaps appear only from 32 MiB up, where the allocator switches to a far slower path. With thousands of 16 KiB buffers in play, lockfree-object-pool's February 2024 run found object-pool 0.5 1.38x slower than allocating new ones; a competitor's 2026 run with 32 threads found its shared Mutex costing 1,551 ns per lease against 1.4 ns to allocate a fresh 1 KiB buffer, while one thread still beat allocation (16.1 against 26.9 ns).

**Why tier B:** First-party raw criterion output in BENCHMARK.md (no CPU, OS, allocator or rustc stated), plus a September 2026 run by the author of the competing par-buffer-pool crate that times the same lease-and-return against fresh allocation with CPU, OS, allocator and rustc stated and the harness published.

## Use it when

- Buffers are large, tens of megabytes or more, and allocated repeatedly: from 32 MiB up a pull took about 26 ns against 3.5 to 7.6 us to allocate
- A small, fixed set of expensive objects (not just memory) is reused, and you want an RAII guard that returns them

## Skip it when

- Objects are small or mid-sized buffers and many are in use at once: in lockfree-object-pool's run it was 1.38x slower than allocating them
- Many threads pull at once: every pull and return takes the same lock, and no published benchmark measures contention
- Objects must come back clean: they are returned without being reset

## How it is fast

The pool is a stack of objects behind a parking_lot Mutex. try_pull locks, pops an object and wraps it in a guard; dropping the guard locks again and pushes the object back, so a round trip is two uncontended lock operations and no call into the allocator. The win over allocation is largest for big buffers, where the allocator maps and unmaps memory from the OS on every allocation instead of reusing a free block.

## What it costs

- Fixed capacity: try_pull returns None when the pool is empty, or pull takes a fallback closure
- Objects are not reset on return
- Every pull and return takes one lock, so heavy multi-threaded use serializes on it

## Problems with the evidence

- BENCHMARK.md is raw criterion output from May 2020 (version 0.5.0); the current 0.6 code and its experimental pool have no published results.
- The pool holds a single object and the loop runs on one thread, so the lock is never contended.
- The Vecs are reserved but never written, so neither side pays page faults; the jump above 16 MiB tracks the allocator's switch to mapping memory from the OS, which depends on the allocator and OS (not stated).
- The third-party reuse numbers come from lockfree-object-pool, a competing crate, with no CPU, OS or rustc stated.
- The crate's keywords include lock-free and non-blocking, but the pool is a parking_lot Mutex.
- In September 2026 the author of par-buffer-pool, a competing pool crate, timed object-pool 0.6.0 on an AMD Ryzen 9 9950X3D (Linux, glibc malloc, rustc 1.97.1, best of five, harness published): a lease and drop took 16.1 ns on one thread against 26.9 ns for a fresh 1 KiB vec![0u8; N] and 241.2 ns for 64 KiB, but with 32 rayon workers and near-zero work per task the shared Mutex cost 1,551.4 ns per task against 1.4 ns for a fresh 1 KiB buffer.

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-10</summary>

> The goal of an object pool is to reuse expensive to allocate objects or frequently allocated objects
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/README.md)

> The benchmarks compare `alloc()` vs `pool.try_pull()` vs `pool.detach()`.
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/README.md)

> pulling_from_pool/4096  time:   [25.114 ns 25.149 ns 25.185 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> pulling_from_pool/16384 time:   [25.072 ns 25.151 ns 25.252 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> pulling_from_pool/1048576 time: [25.227 ns 25.299 ns 25.375 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> pulling_from_pool/33554432 time: [26.836 ns 26.883 ns 26.931 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> pulling_from_pool/1073741824 time: [25.115 ns 25.172 ns 25.235 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/4096              time:   [70.460 ns 74.536 ns 78.851 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/16384             time:   [65.417 ns 69.349 ns 74.192 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/1048576           time:   [43.098 ns 43.257 ns 43.438 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/16777216          time:   [43.985 ns 44.080 ns 44.178 ns]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/33554432          time:   [3.7586 us 3.7670 us 3.7755 us]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> alloc/1073741824        time:   [6.6343 us 6.7110 us 6.8180 us]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/BENCHMARK.md)

> let pool: Pool<Vec<u8>> = Pool::new(1, || Vec::with_capacity(size));             b.iter(|| pool.try_pull())
>
> — [github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518…](https://github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518fbc5419/benches/bench.rs)

> |b, &&size| b.iter(|| Vec::<u8>::with_capacity(size)),
>
> — [github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518…](https://github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518fbc5419/benches/bench.rs)

> parking_lot = "0.10"
>
> — [github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518…](https://github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518fbc5419/Cargo.toml)

> criterion = "0.3"
>
> — [github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518…](https://github.com/CJP10/object-pool/blob/b2d82a554013ce2fce60efd24fb3b3518fbc5419/Cargo.toml)

> use parking_lot::Mutex;
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/src/lib.rs)

> keywords = ["atomic", "garbage", "non-blocking", "lock-free"]
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/Cargo.toml)

> Objects in the pool are not automatically reset, they are returned but NOT reset
>
> — [github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc8990…](https://github.com/CJP10/object-pool/blob/b748980389b03a3d8b55d6327cafc89907d6dbc4/README.md)

> Mean 461.18 µs 463.06 µs 465.40 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/crate%20%27object-pool%27/report/index.html)

> Mean 333.44 µs 335.32 µs 338.36 µs
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/criterion/reuse/none%20object%20poll/report/index.html)

> const VEC_SIZE: usize = 16384;     const BATCH_SIZE: usize = 8192;
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

> let pool = object_pool::Pool::new(VEC_SIZE, || Vec::<u8>::with_capacity(16 * 1024));
>
> — [github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b19…](https://github.com/EVaillant/lockfree-object-pool/blob/5564c04a4aaa4d758b1999a3790255d92c7a09d9/benches/bench.rs)

> object-pool = "0.5"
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

> | object-pool 0.6 | 16.1 | 92 | 16.2 | 92 |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

> | object-pool 0.6 (mutex pile) | 1 551.4 | +1 551.1 | 1 893.1 | +1 862.2 | 1 836 | −357 |
>
> — [raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b57…](https://raw.githubusercontent.com/ajz34/par-buffer-pool/b86ffe6296e5dfd8b574e60513e1caafef2cc02f/src/comparison.md)

</details>
