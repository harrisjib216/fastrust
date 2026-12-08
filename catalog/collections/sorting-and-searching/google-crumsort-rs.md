# crumsort-rs (parallel crumsort port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Parallel Rust port of crumsort for Copy integer types; 20-76% more throughput than rayon's par_sort_unstable on uniform random u32 and u64 on an M1 Pro.

| | |
|---|---|
| **Beats** | rayon's par_sort_unstable, a parallel copy of std's pre-1.81 pdqsort that rayon still uses; rayon version not stated (crumsort-rs depends on rayon 1.5.3 or later) |
| **Claimed result** | Apple M1 Pro, uniformly random keys, par_crumsort vs par_sort_unstable in Mkeys/s: u32 38.70 vs 32.15 at 2^12 (20.39%), 368.09 vs 226.31 at 2^20 (62.65%) and 399.89 vs 227.80 at 2^24 (75.54%); u64 40.79 vs 33.18 at 2^12 (22.91%) and 385.42 vs 226.83 at 2^24 (69.92%). |
| **Workload** | examples/bench.rs: par_crumsort against rayon's par_sort_unstable on 2^12, 2^16, 2^20 and 2^24 uniformly random u32 and u64 (the example also covers u8 and u128; those results are not published). |
| **Metric** | throughput (Mkeys/s) |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | cargo run --release --example bench; rustc version not stated |
| **Measured** | 2022-08 |
| **Last commit** | 2022-08-24 |
| **Platforms** | Rust targets with threads (built on rayon) |
| **Install** | cargo add crumsort (0.1.0) |
| **Links** | [repository](https://github.com/google/crumsort-rs) · [documentation](https://docs.rs/crumsort) · [benchmark](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md) |

## Verdict

On an M1 Pro, par_crumsort sorted uniformly random u32 and u64 20% to 76% faster than rayon's par_sort_unstable, whose algorithm has not changed since, so the baseline still stands. But only uniform random keys were measured, the README itself says skewed distributions sort slower than in C crumsort because its analysis step is missing, it sorts only Copy + Default + Ord + Send types, and a third-party safety analysis found it can leave duplicated elements when Ord is inconsistent or a comparison panics.

**Why tier C:** First-party README table from the repository's bench example, on an Apple M1 Pro, with no rustc or rayon version, thread count or date.

## Use it when

- Sorting large slices (2^16 keys or more) of uniformly distributed integers on several cores, where rayon's par_sort_unstable is the alternative.

## Skip it when

- The data is skewed, presorted or has few distinct values: only uniform keys were measured, and it lacks crumsort's analysis step.
- Types that are not Copy + Default, or calls that need sort_by or sort_by_key: they are not supported.
- Unsafe code relies on a sort keeping the same set of elements: an inconsistent Ord or a panicking comparison can leave duplicates.
- Single-threaded sorting: there is no sequential version.

## How it is fast

crumsort is an unstable quicksort whose BlockQuicksort-style partition swaps a block of elements through the slice in one cyclic pass, cutting branch mispredictions and writes; this port runs the recursive partitions as rayon tasks. It leaves out crumsort's analysis pass for presorted input and is limited to Copy + Default types to limit unsafe code.

## What it costs

- Parallel only: elements must be Send and sorting runs on rayon's thread pool.
- Unstable, and no _by or _by_key variants.

## Problems with the evidence

- A single first-party run on an Apple M1 Pro, with no rustc or rayon version, thread count or x86 results.
- Unmaintained since August 2022; none of the README's 'temporary caveats' were addressed.
- sort-research-rs's safety analysis lists it as the only Rust sort tested that is neither Ord safe nor exception safe (crumsort-rs issues 1 and 2).

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> The goal of this port is to excel at sorting well-distributed data which is why it is not an exact 1:1 replica.
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> * sorts uniform data faster than crumsort, but severly skewed distributions slower (missing `crumsort_analyze` function)
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> * only sorts `Copy + Default` data as a way to limit the use of `unsafe`
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> * missing `*_by` and `*_by_key` sorting alternatives (data needs to implement `Ord`)
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> All banchmarks run with the `bench` example on an M1 Pro:
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> ### Uniformly distributed random `u32`s
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>12</sup> |  pdqsort  |  32.15Mkeys/s |       0.00% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>12</sup> | crumsort  |  38.70Mkeys/s |      20.39% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>20</sup> |  pdqsort  | 226.31Mkeys/s |       0.00% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>20</sup> | crumsort  | 368.09Mkeys/s |      62.65% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>24</sup> |  pdqsort  | 227.80Mkeys/s |       0.00% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>24</sup> | crumsort  | 399.89Mkeys/s |      75.54% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> ### Uniformly distributed random `u64`s
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>12</sup> |  pdqsort  |  33.18Mkeys/s |       0.00% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>12</sup> | crumsort  |  40.79Mkeys/s |      22.91% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>24</sup> |  pdqsort  | 226.83Mkeys/s |       0.00% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> | 2<sup>24</sup> | crumsort  | 385.42Mkeys/s |      69.92% |
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/README.md)

> Algo::PdqSort => slice.par_sort_unstable(),
>
> — [github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596…](https://github.com/google/crumsort-rs/blob/cc0af613964a0f46f752e66f4cf91596413474d0/examples/bench.rs)

> This module contains a sorting algorithm based on Orson Peters' pattern-defeating quicksort,
>
> — [github.com/rayon-rs/rayon/blob/599425d4a4c64714632817f48496dbc53f65…](https://github.com/rayon-rs/rayon/blob/599425d4a4c64714632817f48496dbc53f656a90/src/slice/sort.rs)

> With the exception of rust_crumsort_rs_unstable ([reported issue](https://github.com/google/crumsort-rs/issues/2)), which is a port of the C based c_crumsort_unstable, all Rust based implementations are Ord safe.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/sort_safety/text.md)

> However is breaks the assumption that calling `sort` will retain the original set of elements after the call, which can lead to UB in adjacent logic that uses unsafe code otherwise considered sound.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/sort_safety/text.md)

</details>
