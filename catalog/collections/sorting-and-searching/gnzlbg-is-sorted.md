# is_sorted (SIMD is_sorted for iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> 2019 nightly-only SIMD is_sorted: 1.5-10x over a scalar loop on small types, nothing on 64-bit integers; std has had slice::is_sorted since Rust 1.82.

| | |
|---|---|
| **Beats** | The crate's own generic scalar loop (benchmarked on newtype-wrapped integers and floats), which is what rustc produced for is_sorted before std had one; std's slice::is_sorted since Rust 1.82 |
| **Claimed result** | Xeon E5-2695 v3, sorted ascending/descending slices: i8 136,164 ns vs 909,540 ns (baseline); i16 164,685 vs 530,724 ns; f32 270,014 vs 3,870,192 ns; i32 329,381 vs 530,887 ns; f64 538,037 vs 2,180,730 ns; i64 628,104 vs 691,102 ns; u64 690,421 vs 690,482 ns. README: 'between 1.5x and 10x speed-ups'. |
| **Workload** | libtest benches checking whether a sorted (or reverse-sorted) slice of 4 million 8-bit or 2 million 16/32/64-bit random values is sorted, the crate's specialized SIMD path versus the same call on a newtype wrapper that falls back to the scalar loop. |
| **Metric** | time per iteration |
| **Hardware** | Intel Xeon E5-2695 v3 @ 2.30GHz (also a 2012 Intel Core i5 laptop in the crates.io README) |
| **Toolchain** | nightly with --features unstable (2018-2019) |
| **Measured** | 2019-01 |
| **Last commit** | 2019-01-25 |
| **Platforms** | Stable Rust gets only the scalar path; the SIMD specializations need nightly (specialization, stdsimd, fn_traits) |
| **Install** | cargo add is_sorted (nightly: --features unstable) |
| **Links** | [repository](https://github.com/gnzlbg/is_sorted) · [documentation](https://docs.rs/is_sorted) · [benchmark](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md) |

## Verdict

The README's 1.5x-10x holds for its own numbers: on a Xeon E5-2695 v3, checking 4 million sorted i8 took 136,164 ns against 909,540 ns for the scalar loop, and 2 million f32 270,014 ns against 3,870,192 ns. But the speedups need the nightly-only 'unstable' feature, 64-bit integers gained nothing (690,421 vs 690,482 ns for u64), the crate has not changed since January 2019, and std has shipped slice::is_sorted since Rust 1.82 with no published comparison against it.

**Why tier C:** First-party libtest benchmarks with the code in the repository and the CPU named; no compiler version or date, and the explicit-SIMD path only builds on a 2019-era nightly.

## Use it when

- Legacy code already on this crate's nightly API; new code should call std's is_sorted

## Skip it when

- You are on stable Rust: you get the scalar loop, and std's slice::is_sorted and Iterator::is_sorted (Rust 1.82) cover the same API
- Your elements are 64-bit integers: the SIMD path measured no gain

## How it is fast

On nightly it uses specialization to route slices of primitive integers and floats compared with its Increasing/Decreasing callables to hand-written std::arch SSE/AVX kernels, which compare many adjacent pairs per instruction with runtime feature detection; everything else uses a plain pairwise loop.

## What it costs

- Nightly-only for any speedup

## Problems with the evidence

- Numbers come from a 2018-2019 nightly and have never been compared with std's is_sorted, whose loop LLVM may auto-vectorize for primitive slices
- The 'baseline' rows are the crate's own scalar fallback on wrapped types, not std
- The unstable feature relies on nightly features (stdsimd among them) that later nightlies reorganized; we did not try to build it
- Last commit January 2019

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Explicit vectorization delivers between 1.5x and 10x speed-ups over the code produced by `rustc` for some `Iterator`s.
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> On an Xeon(R) CPU E5-2695 v3 @ 2.30GHz:
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_8i_baseline   ... bench:     909,540 ns/iter (+/- 16,632) test run_gt_8i_is_sorted  ... bench:     136,164 ns/iter (+/- 1,880)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_16i_baseline  ... bench:     530,724 ns/iter (+/- 9,966) test run_gt_16i_is_sorted ... bench:     164,685 ns/iter (+/- 2,791)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_32f_baseline  ... bench:   3,870,192 ns/iter (+/- 58,284) test run_gt_32f_is_sorted ... bench:     270,014 ns/iter (+/- 3,011)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_32i_baseline  ... bench:     530,887 ns/iter (+/- 2,091) test run_gt_32i_is_sorted ... bench:     329,381 ns/iter (+/- 5,795)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_64f_baseline  ... bench:   2,180,730 ns/iter (+/- 52,635) test run_gt_64f_is_sorted ... bench:     538,037 ns/iter (+/- 8,761)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_64i_baseline  ... bench:     691,102 ns/iter (+/- 14,588) test run_gt_64i_is_sorted ... bench:     628,104 ns/iter (+/- 15,375)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> test run_gt_64u_baseline  ... bench:     690,482 ns/iter (+/- 16,620) test run_gt_64u_is_sorted ... bench:     690,421 ns/iter (+/- 15,802)
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> * `stdsimd`: `std::arch` is used by the specialization to explicitly vectorize the algorithms
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/readme.md)

> const N8: usize = 4_000_000;
>
> — [github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d611…](https://github.com/gnzlbg/is_sorted/blob/6949d7858147b725ffd55ee038d7a3d6117a545f/benches/all.rs)

> [T]::is_sorted
>
> — [blog.rust-lang.org/2024/10/17/Rust-1.82.0/](https://blog.rust-lang.org/2024/10/17/Rust-1.82.0/)

> Checks if the elements of this slice are sorted.
>
> — [doc.rust-lang.org/std/primitive.slice.html](https://doc.rust-lang.org/std/primitive.slice.html)

</details>
