# std Vec in-place iterate-and-collect specialization (Rust 1.48)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.48, vec.into_iter().map(..).collect::<Vec<_>>() writes into the source buffer instead of allocating; 1.1-2.5x faster in std's benches, 15x best case.

| | |
|---|---|
| **Beats** | Collecting vec.into_iter() through adapters such as map, filter or enumerate into a Vec before Rust 1.48, which allocated a fresh buffer and freed the source one (only a bare into_iter().collect() reused the allocation) |
| **Claimed result** | Best case, recycling one 1,000-element Vec<usize> through enumerate/map/fuse/collect each iteration: 188 ns vs 2,943 ns (x 15.65); zip variant 141 ns vs 1,264 ns (x 8.96); fresh 1,000-element Vec<u128> through enumerate/map: 951 ns vs 2,339 ns (x 2.46); 100-element Vec<u32>: 135 ns vs 120 ns (x 0.89); chain collect, not in place: 3,286 ns vs 3,074 ns (x 0.94). Author: a 15x speedup in the best case, tiny in real code. |
| **Workload** | liballoc's Vec benches: build a Vec of 10, 100 or 1,000 u8, u32 or u128 values, then into_iter().enumerate().map(xor with index).collect(); a recycle loop that collects the same Vec back into itself every iteration; plus the existing Vec benchmarks for regressions. |
| **Metric** | time per iteration |
| **Hardware** | not stated |
| **Toolchain** | Optimized std build with PR #70793 vs without (2020) |
| **Measured** | 2020-04 |
| **Platforms** | All targets |
| **Install** | built into std since 1.48 |
| **Links** | [documentation](https://doc.rust-lang.org/std/vec/struct.Vec.html#impl-FromIterator%3CT%3E-for-Vec%3CT%3E) · [benchmark](https://gist.github.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f) |

## Verdict

In the PR's alloc benchmarks, pipelines over a Vec's IntoIter that are collected back into a Vec ran 1.1-2.5x faster on 10 to 1,000 elements when they reuse the source allocation, and a loop that keeps recycling the same 1,000-element Vec ran 15.65x faster. The author is explicit that real programs gain little (no new allocation is the main saving), and a few unrelated Vec benchmarks moved 6-8% the other way in the same run, so this is a real but modest default win.

**Why tier C:** The change's author running std's own in-tree Vec benchmarks before and after, with the full result table published; the machine, OS and allocator are not stated.

## Use it when

- Already the default; to benefit, transform owned Vecs with into_iter()...collect() rather than iter().cloned()...collect() into a new Vec
- Hot loops that repeatedly map a Vec into a same-sized Vec, where the saved allocation matters

## Skip it when

- The result keeps far fewer or smaller items than the source and lives long: it inherits the source's large capacity, so call shrink_to_fit or collect into Box<[T]>

## How it is fast

When a chain of adapters (map, filter, enumerate, take, skip, zip on the left side and others) starts from a Vec, BinaryHeap or Box<[T]> IntoIter and is collected into a Vec, std writes each output item into the slot already read from the source allocation, which is safe because the adapters never produce items faster than they consume them. That removes one allocation, one free and the copy into new memory, and keeps the data in cache. The output must have compatible size and alignment with the input.

## What it costs

- The collected Vec keeps the source allocation, which can extend the life of a large buffer when only a few items survive a filter; std's docs now warn about this and suggest shrink_to_fit

## Problems with the evidence

- Microbenchmarks only, on an unstated machine; the PR author says that in real code the speedups are tiny and depend on the allocator
- The gain is mostly the saved allocation, so programs using a fast thread-local allocator see less
- Some unrelated Vec benchmarks were 6-8% slower in the same run (chain and rev collects at about x 0.93), likely noise or codegen shifts; one in-place case (100 u32) was slower too

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> In the best case of the vec::bench_in_place_recycle synthetic microbenchmark these optimizations can provide a 15x speedup over the regular implementation which allocates a new vec for every benchmark iteration.
>
> — [github.com/rust-lang/rust/pull/70793](https://github.com/rust-lang/rust/pull/70793)

> In real code the speedups are tiny, but it also depends on the allocator used, a system allocator that uses a process-wide mutex will benefit more than one with thread-local pools.
>
> — [github.com/rust-lang/rust/pull/70793](https://github.com/rust-lang/rust/pull/70793)

> specialize some collection and iterator operations to run in-place
>
> — [github.com/rust-lang/rust/pull/70793](https://github.com/rust-lang/rust/pull/70793)

> vec::bench_in_place_recycle            2,943 (+/- 15)                188 (+/- 1)                        -2,755  -93.61%  x 15.65
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_in_place_zip_recycle        1,264 (+/- 8)                 141 (+/- 0)                        -1,123  -88.84%   x 8.96
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_in_place_u128_i0_1000       2,339 (+/- 52)                951 (+/- 13)                       -1,388  -59.34%   x 2.46
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_in_place_xu32_i0_0100       120 (+/- 3)                   135 (+/- 1)                            15   12.50%   x 0.89
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_in_place_xxu8_i0_1000       279 (+/- 7)                   260 (+/- 4)                           -19   -6.81%   x 1.07
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_chain_collect               3,074 (+/- 129)               3,286 (+/- 88)                        212    6.90%   x 0.94
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> vec::bench_rev_1                       3,120 (+/- 198)               3,365 (+/- 218)                       245    7.85%   x 0.93
>
> — [gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f…](https://gist.githubusercontent.com/the8472/6d999b2d08a2bedf3b93f12112f96e2f/raw)

> .map(|(idx, e)| idx.wrapping_add(e))                 .fuse()                 .collect::<Vec<usize>>(),
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloctests/benches/vec.rs)

> But when big, short-lived allocations are created, /// only a small fraction of their items get collected, no further use is made of the spare capacity /// and the resulting `Vec` is moved into a longer-lived structure, then this can lead to the large /// allocations having their lifetimes unnecessarily extended which can result in increased memory /// footprint.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/vec/mod.rs)

</details>
