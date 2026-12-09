# rust-lapper 2 (interval overlap queries)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A sorted-array interval index whose 2.0 rewrite answers genomic overlap queries 1.4-1.6x faster than COITrees and removes the 1.x worst case on long intervals.

| | |
|---|---|
| **Beats** | COITrees 0.4 (polars-bio's default interval index) and rust-bio's IITree and AVL interval trees |
| **Claimed result** | Total build + query medians, AMD Ryzen 9 3950X, AIList cases from the September 2025 polars-bio benchmark: 1-2 Lapper 8.600 ms vs COITrees 13.886 ms vs rust-bio IITree 18.150 ms; 7-3 97.084 vs 136.789 vs 221.536 ms; 8-7 779.564 vs 1101.420 vs 1783.182 ms. SuperIntervals: 11.968, 90.807 and 685.273 ms. rust-lapper 1.3.0 on 7-3: 8756.427 ms, so 2.0 is 90.2 times faster there. Lapper 2.0 is 1.4–1.6x COITrees and 2.1–2.3x IITree (derived from page data). The polars-bio blog found 1.x ≈25x slower than COITrees on 7-3. |
| **Workload** | Building one index per chromosome and counting all overlaps for every query interval on three AIList dataset pairs (438K to 2M indexed intervals, up to 9.9M queries, up to 307M overlaps) |
| **Metric** | time (build + query, single core) |
| **Hardware** | AMD Ryzen 9 3950X (AVX2); also Apple M3 |
| **Toolchain** | rustc 1.95.0, RUSTFLAGS="-C target-cpu=native", thin LTO |
| **Measured** | 2026-07-28 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Any; NEON on aarch64, runtime-detected AVX2 on x86-64, scalar elsewhere (MSRV 1.59) |
| **Install** | cargo add rust-lapper |
| **Links** | [repository](https://github.com/sstadick/rust-lapper) · [documentation](https://docs.rs/rust-lapper) · [benchmark](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md) |

## Verdict

On the polars-bio benchmark cases, rust-lapper 2.0's build-plus-query totals are 1.4-1.6x faster than COITrees and 2.1-2.3x faster than rust-bio's IITree on a Ryzen 9 3950X, with identical overlap counts. It fixes the pathology the independent September 2025 polars-bio benchmark found in 1.x (about 25x slower than COITrees on 7-3, 90x better now). SuperIntervals is still faster on two of the three cases.

**Why tier A:** First-party, but run with the public lapper_bakeoff harness, with the CPU, rustc 1.95.0, target-cpu=native and pinned competitor versions stated. The 1.x collapse is independently reported by the polars-bio authors.

## Use it when

- Bulk interval overlap queries over static genomic intervals (BED-like data)
- Datasets with long intervals that engulf many short ones, which broke 1.x

## Skip it when

- Dense, output-heavy workloads such as the 8-7 case, where SuperIntervals was 12-14% faster
- Intervals that change often: every insert rebuilds the index

## How it is fast

Intervals stay in one start-sorted vector indexed in blocks of 32. A max tree over block end positions skips runs of blocks that cannot overlap in logarithmic time, and blocks that might overlap are tested 32 intervals at a time with NEON or AVX2 compare-and-mask. count() uses the BITS algorithm's two binary searches.

## What it costs

- Coordinates must be 'static types and half-open
- Editing Lapper::intervals directly leaves the index stale

## Problems with the evidence

- First-party measurements, native-CPU builds; portable builds were not timed for these tables
- Benchmarks the 2.0.0 query implementation (commit 0eeeafd); 2.0.1 adds the max-tree skip
- The independent polars-bio figures predate 2.0 and show the 1.x collapse

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> All times below are medians in milliseconds. Totals combine independently reported build and query medians. The tables record commit `0eeeafd`, the 2.0.0 query implementation.
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> The native x86-64 run used rustc 1.95.0 and `RUSTFLAGS="-C target-cpu=native"`.
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> | Case | SuperIntervals | Worked Lapper | COITrees | rust-bio IITree | rust-bio AVL |
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> | `1-2` | 11.968 | **8.600** | 13.886 | 18.150 | 68.153 | | `7-3` | **90.807** | 97.084 | 136.789 | 221.536 | 539.133 | | `8-7` | **685.273** | 779.564 | 1101.420 | 1783.182 | 3302.566 |
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> | `7-3` | 8756.427 | 97.084 | **-98.89%** |
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> The pathological `7-3` total improved by 90.2 times.
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/plans/simd/PORTABLE_SIMD_INDEX.md)

> Times are medians on one core of an AMD Ryzen 9 3950X with AVX2, built with Rust 1.95, thin LTO, and `-C target-cpu=native`.
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/README.md)

> [September 2025 polars-bio benchmark]
>
> — [github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3c…](https://github.com/sstadick/rust-lapper/blob/ee23f0663b61d1d610859d9bcdca3cff862e4ad7/README.md)

> Lapper caveat: performs well on 1‑2 and 8‑7, but collapses on 7‑3 (≈25x slower than default), so it’s risky as a general‑purpose algorithm.
>
> — [biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-ben…](https://biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-benchmark--update-september-2025/)

> delivering 1.25–1.44x speedups over the polars-bio default (COITrees)
>
> — [biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-ben…](https://biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-benchmark--update-september-2025/)

</details>
