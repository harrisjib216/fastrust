# recycler

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Recycles the owned buffers of nested Vecs and Strings so the next value reuses them; about 2x faster than fresh allocation in its 2015 microbenchmark.

| | |
|---|---|
| **Beats** | Plain allocation: Vec::with_capacity and to_owned (and clone) through Rust's 2015 default allocator |
| **Claimed result** | Building a 10 by 10 Vec<Vec<String>>: 3,494 ns allocating vs 1,709 ns with a recycler; with u64 contents 267 vs 145 ns; recreating vs cloning 2,906 vs 1,773 ns. Ratios 2.0x, 1.8x and 1.6x (derived from page data) |
| **Workload** | Building a Vec of 10 Vecs of 10 Strings ('test!') or u64 values and dropping it, per iteration; and producing an owned copy of such a value from a reference |
| **Metric** | time per iteration (ns/iter) |
| **Toolchain** | Nightly rustc of mid-2015 (version not stated) |
| **Measured** | 2015-07 |
| **Last commit** | 2016-01-04 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add recycler (0.1.4, January 2016) |
| **Links** | [repository](https://github.com/frankmcsherry/recycler) · [documentation](https://docs.rs/recycler) · [benchmark](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md) |

## Verdict

Reusing stashed Vec and String buffers built a 10x10 Vec<Vec<String>> 2.0x faster than allocating it (1.8x for u64 contents, 1.6x for recreate vs clone). The numbers are from 2015, when Rust binaries used jemalloc, with no hardware stated; the gain is the allocator calls saved, so it shrinks with a fast allocator and grows with a slow one. The crate has not changed since January 2016.

**Why tier C:** First-party bench numbers with the benchmark code shown in the README; no hardware, OS or compiler version.

## Use it when

- A loop repeatedly builds and drops nested Vec/String structures of similar shape on one thread (the pattern Abomonation decoding produced).

## Skip it when

- Your allocator is already fast for these sizes; the saving is only the malloc/free pairs.
- Shapes vary a lot: recycled buffers keep their capacity and memory stays in the recycler.

## How it is fast

recycle() takes a value apart and stashes its Vec and String buffers; new() and recreate() pop stashed buffers and refill them, so building a nested structure makes no allocator calls once the stash is warm.

## What it costs

- Recycled values may have more capacity than needed, and memory lives in the recycler until it is dropped.
- Code must hand values back to the recycler explicitly.

## Problems with the evidence

- 2015 numbers on an unstated machine, when Rust's default allocator was jemalloc.
- Microbenchmark of allocation-heavy construction only.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> let mut v1 = Vec::with_capacity(10);
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

> test allocate_vec_vec_str ... bench:       3,494 ns/iter (+/- 1,128)     test recycler_vec_vec_str ... bench:       1,709 ns/iter (+/- 643)
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

> test allocate_vec_vec_u64 ... bench:         267 ns/iter (+/- 49)     test recycler_vec_vec_u64 ... bench:         145 ns/iter (+/- 26)
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

> test clone_vec_vec_str    ... bench:       2,906 ns/iter (+/- 774)
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

> test recreate_vec_vec_str ... bench:       1,773 ns/iter (+/- 625)
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

> The main down side is that you may get vectors that may have more memory than you need, and memory may also live for quite a while in the recycler.
>
> — [github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a0…](https://github.com/frankmcsherry/recycler/blob/93139172287edfde02333b2571a06a596dfd271e/README.md)

</details>
