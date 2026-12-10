# coitrees (cache-oblivious interval trees)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Static interval tree in van Emde Boas layout for genomic overlap queries; 22x-56x faster than bedtools and 2x-6x faster than cgranges on its author's BED benchmark.

| | |
|---|---|
| **Beats** | bedtools coverage -counts (with and without -sorted), plus the interval libraries cgranges, AIList, CITree, NCList and AITree, each run as a BED-intersection program |
| **Claimed result** | Count overlaps, intervals in sorted order: A vs B coitrees 11.4s (5.8s with --sorted, 11.8s AVX), cgranges 35.4s, AIList 13.8s, NCList 22.5s, bedtools coverage -counts -sorted 257.5s, bedtools coverage -counts 322.4s; B vs A coitrees AVX 3.7s vs cgranges 6.6s vs bedtools 295.6s and 378.5s. Randomized order, A vs B: coitrees AVX 23.9s, cgranges 55.7s, bedtools 1160.4s. That is 22x to 56x faster than bedtools and 2.3x to 6.1x faster than cgranges on A vs B (derived from page data) |
| **Workload** | Intersect two BED files and count overlaps per interval: A is 2,755,864 Ensembl human genome annotations, B is 62,159,484 RNA-Seq alignment intervals, B' the first 2 million lines of B |
| **Metric** | wall-clock time for the whole program, including BED parsing and output |
| **Hardware** | AMD Ryzen 9 5950X |
| **Measured** | 2023-10 |
| **Last commit** | 2024-05-29 |
| **Platforms** | Any Rust target; AVX2 (x86-64) and Neon (ARM) variants are picked when compiled with target-cpu=native |
| **Install** | cargo add coitrees |
| **Links** | [repository](https://github.com/dcjones/coitrees) · [documentation](https://docs.rs/coitrees) · [benchmark](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md) |

## Verdict

On real genome annotations and RNA-Seq alignments (2.76 million and 62.2 million intervals) the coitrees example program counted overlaps in 5.8 s to 11.4 s where bedtools took 257.5 s to 322.4 s, and it beat cgranges, the fastest other library, in every cell (35.4 s for A vs B). The author notes the programs are not apples to apples since each parses BED differently, but the margins are large.

**Why tier C:** First-party benchmark on public data descriptions with a stated CPU and runnable example, but no toolchain, versions of the competitors, or independent reproduction; the bedtools rows were last rerun in 2021.

## Use it when

- You query a large, static set of genomic intervals many times
- Queries arrive roughly sorted, where SortedQuerent cuts the time again

## Skip it when

- The interval set changes often: the layout is built once and is static
- You need bedtools' full feature set and BED-format handling rather than an overlap library

## How it is fast

Like cgranges it stores intervals in one contiguous array, but orders the nodes in an in-order van Emde Boas layout so a query touches fewer cache lines. Small subtrees are scanned linearly with AVX2 or Neon, and a SortedQuerent reuses the previous query's results when sorted queries overlap.

## What it costs

- Building the van Emde Boas layout costs extra time and memory up front
- Integer coordinates and a static set only

## Problems with the evidence

- The README warns the comparison is not apples to apples: each program parses and writes BED differently and some take shortcuts
- bedtools rows were unchanged in the 2023 rerun and date from 2021
- AVX variants need RUSTFLAGS="-Ctarget-cpu=native" to be selected
- In an independent September 2025 benchmark by the polars-bio team, which uses COITrees as its default overlap backend, the newer SuperIntervals was the fastest or tied for fastest on all three dataset pairs, 1.25x to 1.44x faster than COITrees; that run compared Rust interval structures inside polars-bio and did not include cgranges or bedtools.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> `A` is 2,755,864 intervals from Ensembl's human genome annotations, `B` is 62,159,484 intervals from some RNA-Seq alignments, and `B'` is the first 2 million lines of `B`.
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> | coitrees AVX                        |      11.8s |   **3.7s** |      0.7 |      5.3s  | | coitrees AVX (`--sorted`)           |       6.4s |       4.2s | **0.6s** |  **0.5s**  | | coitrees                            |      11.4s |       5.2s |     0.8s |      8.3s  | | coitrees (`--sorted`)               |   **5.8s** |       5.4s | **0.6s** |  **0.5s**  | | cgranges (`bedcov-cr -c`)           | …
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> | coitrees AVX                        |  **23.9s** |   **7.2s** | **1.6s** |  **6.1s** |
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> | cgranges (`bedcov-cr -c`)           |      55.7s |      11.1s |     3.3s |     19.6s |
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> | `bedtools coverage -counts`         |    1160.4s |     849.6s |   104.5s |   9254.6s |
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> All benchmarks run on a ryzen 5950x.
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> These benchmarks are somewhat realistic in that they use real data, but are not entirely apples-to-apples because they all involve parsing and writing BED files.
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> Borrowing from [cgranges](https://github.com/lh3/cgranges), this data structure stores intervals in contiguous memory, but improves query performance by storing the nodes in in-order [van Emde Boas layout](http://erikdemaine.org/papers/FOCS2000b/paper.pdf).
>
> — [github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051…](https://github.com/dcjones/coitrees/blob/05a282d6be9923d01120fb6eda45c03051d3bd93/README.md)

> SuperIntervals seems to be the best default. Across all three test cases, it is consistently the fastest or tied for fastest, delivering 1.25–1.44x speedups over the polars-bio default (COITrees)
>
> — [biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-ben…](https://biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-benchmark--update-september-2025/)

> as of version 0.12.0 it supports:
>
> — [biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-ben…](https://biodatageeks.org/polars-bio/blog/2025/09/05/interval-operations-benchmark--update-september-2025/)

</details>
