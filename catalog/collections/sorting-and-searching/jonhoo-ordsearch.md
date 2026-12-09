# ordsearch (Eytzinger-layout lower-bound search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Branch-free lower-bound search over an Eytzinger-ordered array; its 2023 plot shows about 3x faster lookups than binary_search with nightly prefetching and target-cpu=native.

| | |
|---|---|
| **Beats** | slice::binary_search on a sorted Vec (and BTreeSet range lookups) |
| **Claimed result** | Search on u32 keys at 8 to 65,536 elements, read off the README plot (i7-1068NG7, rustc 1.75.0-nightly, target-cpu=native, nightly prefetch feature): ordsearch about 9 to 29 ns vs binary search about 23 to 105 ns, roughly 2.6x to 3.8x faster (derived from page data). The older bench.dat in the repository shows the reverse: u32 search l1 103 ns vs sorted_vec 51 ns, l2 150 vs 67 ns, l3 352 vs 118 ns. |
| **Workload** | Lower-bound lookups of random keys in a sorted collection of n values of u8 to u64, n from 8 to 65,536; construction measured separately |
| **Metric** | time per lookup (ns) |
| **Hardware** | Intel Core i7-1068NG7 @ 2.30GHz |
| **Toolchain** | rustc 1.75.0-nightly (e0d7ed1f4 2023-10-01), RUSTFLAGS='-C target-cpu=native', --features nightly |
| **Measured** | 2023-11 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any Rust target; prefetching only with the nightly feature |
| **Install** | cargo add ordsearch |
| **Links** | [repository](https://github.com/jonhoo/ordsearch) · [documentation](https://docs.rs/ordsearch) · [benchmark](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/README.md) |

## Verdict

The README's 2023 plot, run with nightly prefetching and target-cpu=native, has ordsearch searches at roughly a quarter to a third of binary_search's time for 8 to 65,536 elements. But the numbers exist only as a chart, the README itself says the gain shrank after std's binary_search was optimized and depends on those flags, and the repository's older bench.dat shows binary_search 2-3x faster than ordsearch.

**Why tier D:** Results are published only as an SVG plot (values read off its coordinates); the criterion benchmark, CPU, rustc version and flags are stated.

## Use it when

- A static sorted set is queried many times for lower bounds and you can build with target-cpu=native (and nightly for prefetch)

## Skip it when

- The collection changes often: it must be rebuilt, and construction is slower than sorting a Vec
- You cannot use the nightly feature or native CPU flags, under which the older results favoured binary_search

## How it is fast

Values are stored in Eytzinger (BFS heap) order, so the search walks i -> 2i+1/2i+2 with a branch-free comparison and can prefetch the cache line holding the descendants several levels ahead, as in Khuong and Morin's 'Array Layouts for Comparison-Based Searching'.

## What it costs

- Static: no insertion or removal after construction
- Results come back as references into the reordered array, not indices into the sorted order

## Problems with the evidence

- Numbers exist only as a plotted SVG; values here were read from the plot coordinates
- bench.dat dates from 2018 and an older harness; it shows binary_search ahead after std's binary_search was optimized
- The README says the gain is best on Intel and smaller after std's binary_search improvement

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> The general trend is that `ordsearch` is faster when `n` is smaller and `T` is larger as long as you compile with
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/README.md)

> The performance gain seems to be best on Intel processors, and is smaller since the (relatively) recent improvement to [SliceExt::binary_search performance](https://github.com/rust-lang/rust/pull/45333).
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/README.md)

> Below are summarized results from an Intel(R) Core(TM) i7-1068NG7 CPU @ 2.30GHz CPU run with:
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/README.md)

> rustc 1.75.0-nightly (e0d7ed1f4 2023-10-01) $ env CARGO_INCREMENTAL=0 RUSTFLAGS='-C target-cpu=native' cargo +nightly bench --features nightly
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/README.md)

> Execution time (ns.)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/plots/plot.svg)

> input_path.'/sorted_vec.csv' skip 1 using 1:2 with lp title 'binary search' ls 2
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/plots/plot.gnuplot)

> test b::sorted_vec::search::u32::l1             ... bench:          51 ns/iter (+/- 0)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

> test b::sorted_vec::search::u32::l2             ... bench:          67 ns/iter (+/- 0)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

> test b::sorted_vec::search::u32::l3             ... bench:         118 ns/iter (+/- 0)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

> test b::this::search::u32::l1                   ... bench:         103 ns/iter (+/- 0)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

> test b::this::search::u32::l2                   ... bench:         150 ns/iter (+/- 6)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

> test b::this::search::u32::l3                   ... bench:         352 ns/iter (+/- 7)
>
> — [github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6…](https://github.com/jonhoo/ordsearch/blob/876c8ac7a3474fe2c0dcfdb59454870ba6434f13/bench.dat)

</details>
