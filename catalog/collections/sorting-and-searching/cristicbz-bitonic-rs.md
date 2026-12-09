# bitonic (parallel bitonic sort on rayon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Parallel bitonic sort over rayon that beat single-threaded sort_unstable by 1.5x on 65,536 u32s but lost to rayon's own par_sort_unstable by 1.6x.

| | |
|---|---|
| **Beats** | slice::sort_unstable from std, and rayon's par_sort_unstable |
| **Claimed result** | u32 arrays on a 4-core (8 threads) Kaby Lake 3.8GHz laptop: 65,536 elements bitonic 1,211,296 ns vs std sort_unstable 1,774,216 ns vs rayon par_sort_unstable 748,362 ns; 32,768 elements 554,374 vs 895,112 vs 402,498 ns; 128 elements 1,110 vs 1,185 vs 1,066 ns. That is 1.5x and 1.6x faster than sort_unstable but 1.6x and 1.4x slower than par_sort_unstable at 65,536 and 32,768 elements (derived from page data). |
| **Workload** | Sort a freshly generated Vec<u32> of pseudo-random values (filled by an LCG inside the timed loop) of 128, 32,768 or 65,536 elements |
| **Metric** | time per sort (ns/iter) |
| **Hardware** | 4-core (8 threads) Kaby Lake 3.8GHz laptop |
| **Toolchain** | nightly cargo bench (version not stated) |
| **Measured** | 2017-10 |
| **Last commit** | 2023-11-21 |
| **Platforms** | Any target supported by rayon |
| **Install** | cargo add bitonic |
| **Links** | [repository](https://github.com/cristicbz/bitonic.rs) · [documentation](https://docs.rs/bitonic) · [benchmark](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md) |

## Verdict

The README's own numbers show rayon's par_sort_unstable, the ordinary way to sort in parallel, beating bitonic at both large sizes (402,498 vs 554,374 ns at 32,768 elements and 748,362 vs 1,211,296 ns at 65,536); bitonic only beat the single-threaded sort_unstable, and it accepts power-of-two lengths only.

**Why tier C:** First-party libtest benchmarks in the repository with the machine described (4-core Kaby Lake laptop); no rustc version, and the 2017 numbers were not re-run after the 2023 dependency update.

## Use it when

- You want a data-independent sorting network, for example as a reference for a GPU or SIMD port

## Skip it when

- You simply want a faster parallel sort: use rayon's par_sort_unstable
- Your slice length is not a power of two (it panics)

## How it is fast

Bitonic sort is a fixed network of compare-exchange passes, so each merge stage splits cleanly into independent halves that rayon runs in parallel; short slices fall back to sort_unstable.

## What it costs

- O(n log^2 n) comparisons instead of O(n log n)
- Power-of-two lengths only; not stable

## Problems with the evidence

- The timed loop also refills the vector with an LCG, which adds the same cost to every variant and narrows the ratios
- std's sort_unstable was replaced by ipnsort in Rust 1.81, so the single-threaded baseline is out of date
- 2017 numbers on one laptop; the code's 2023 rayon upgrade was not re-benchmarked

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks on 4-core (8 threads) Kaby Lake 3.8GHz laptop:
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md)

> test bitonic_128          ... bench:       1,110 ns/iter (+/- 79) test bitonic_32768        ... bench:     554,374 ns/iter (+/- 28,342) test bitonic_65536        ... bench:   1,211,296 ns/iter (+/- 132,500)
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md)

> test rayon_unstable_128   ... bench:       1,066 ns/iter (+/- 148) test rayon_unstable_32768 ... bench:     402,498 ns/iter (+/- 17,377) test rayon_unstable_65536 ... bench:     748,362 ns/iter (+/- 41,358)
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md)

> test std_unstable_128     ... bench:       1,185 ns/iter (+/- 112) test std_unstable_32768   ... bench:     895,112 ns/iter (+/- 80,483) test std_unstable_65536   ... bench:   1,774,216 ns/iter (+/- 48,544)
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md)

> Only works on power-of-two arrays for now.
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/README.md)

> r = r.wrapping_mul(1664525).wrapping_add(1013904223);
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/benches/bench.rs)

> slice.par_sort_unstable();
>
> — [github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713…](https://github.com/cristicbz/bitonic.rs/blob/16a1d54775d1af0ec761affc91f713d8d602e975/benches/bench.rs)

</details>
