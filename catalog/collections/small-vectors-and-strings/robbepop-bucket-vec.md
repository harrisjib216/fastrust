# bucket_vec (BucketVec, a vector of fixed-capacity buckets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Pointer-stable vector of fixed buckets; its README has push 9.4x faster than Vec<Box<T>>, from a benchmark whose container keeps growing across iterations.

| | |
|---|---|
| **Beats** | Vec<Box<T>>, the usual way to get elements that never move (plus plain Vec<T> as the unattainable optimum) |
| **Claimed result** | 10k elements: push bucket_vec 43.861 us vs vec_box 410.91 us (vec_value 25.915 us); iter 4.4316 us vs 9.6246 us; get (fast config) 17.782 us vs 14.485 us, (mid config) 244.75 us |
| **Workload** | Push, get, iterate and reverse-iterate 10,000 i32 values |
| **Metric** | Time per 10,000 operations (Criterion) |
| **Hardware** | Intel Core i7-6700HQ @ 2.60GHz |
| **Measured** | 2020-02 |
| **Last commit** | 2020-02-24 |
| **Platforms** | Any Rust target |
| **Install** | cargo add bucket_vec |
| **Links** | [repository](https://github.com/Robbepop/bucket_vec) · [documentation](https://docs.rs/bucket_vec) · [benchmark](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md) |

## Verdict

Avoiding one heap allocation per element is a real win, and the Criterion run shows push at 43.861 us against 410.91 us for Vec<Box<i32>>, with iteration about 2x faster. But every push benchmark creates its container outside b.iter, so each iteration appends another 10,000 elements to an ever-growing container, and the numbers mix steady-state growth with whatever size Criterion reached. The README picks the best configuration per operation: with the quadratic config used for push, get is 244.75 us against 14.485 us for Vec<Box<T>>. The crate was last touched in February 2020; arena crates such as typed-arena or boxcar now cover this need.

**Why tier C:** First-party Criterion output with the CPU named; benchmark code is in the repository but has a setup bug, and no toolchain is given.

## Use it when

- You need references into a growing vector to stay valid and want to avoid a Box per element

## Skip it when

- Random access dominates and you would use the growing-bucket configs: get is up to 24x slower than Vec<Box<T>>
- You want a maintained crate (typed-arena, boxcar or an index-based slab)

## How it is fast

Elements are stored inline in a list of buckets that are never reallocated, so references stay valid without boxing each element: one allocation per bucket instead of one per element, and contiguous memory inside each bucket for iteration.

## What it costs

- Index lookup costs a bucket computation (cheap only with equal-size buckets)
- About 50% slower than plain Vec<T> on push and iteration per the README

## Problems with the evidence

- Push benchmarks build the container outside b.iter, so it grows by 10,000 elements every iteration
- The README picks a different configuration per benchmark group; no single config wins push and get
- Single 2020 run, no toolchain stated; the author notes the crate was not battle tested

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks have been run on a Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz.
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> bucket_vec::push              time:   [43.647 us 43.861 us 44.108 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> vec_box::push                 time:   [405.37 us 410.91 us 417.20 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> vec_value::push               time:   [25.826 us 25.915 us 26.020 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> bucket_vec::get (fast config) time:   [17.732 us 17.782 us 17.840 us] bucket_vec::get (mid config)  time:   [243.95 us 244.75 us 245.66 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> vec_box::get                  time:   [14.446 us 14.485 us 14.537 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> bucket_vec::iter              time:   [4.4195 us 4.4316 us 4.4454 us] vec_box::iter                 time:   [9.5925 us 9.6246 us 9.6610 us]
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> Note that for every of the benchmark groups (`push`, `get` and `iter`) the most efficient configuration for the `BucketVec` has been chosen.
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/README.md)

> let mut vec = Vec::<Box<i32>>::new();             b.iter(|| {                 for _ in 0..size {                     vec.push(Box::new(0));
>
> — [github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6dd…](https://github.com/Robbepop/bucket_vec/blob/d39ac8c3e793263793f1bedce6ee6ddd1697b2eb/benches/bench.rs)

</details>
