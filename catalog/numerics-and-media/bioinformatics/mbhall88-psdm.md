# psdm (pairwise SNP distance matrix, against snp-dists)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust pairwise SNP distance matrix tool: 2.4x faster than snp-dists on one thread, 1.2x at 16 threads, and it can compare two alignments.

| | |
|---|---|
| **Beats** | snp-dists v0.8.2 (Torsten Seemann's C tool) |
| **Claimed result** | Mean seconds, psdm vs snp-dists: 1 thread 95.4 vs 231.0; 4 threads 33.0 vs 61.8; 8 threads 22.3 vs 33.1; 16 threads 17.6 vs 20.7 (2.4x at 1 thread to 1.18x at 16, ratios derived from page data) |
| **Workload** | Intra-alignment pairwise SNP distance matrix for 151 sequences of 4,411,532 bp (M. tuberculosis consensus sequences) |
| **Metric** | hyperfine mean wall time over 10 runs |
| **Measured** | 2021-11 |
| **Last commit** | 2024-09-12 |
| **Platforms** | Linux, macOS (cargo, conda, Homebrew, container) |
| **Install** | cargo install psdm, or conda install -c bioconda psdm |
| **Links** | [repository](https://github.com/mbhall88/psdm) · [benchmark](https://github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2604/README.md) |

## Verdict

On a 151-sequence, 4.4 Mbp alignment psdm is 2.4x faster than snp-dists single-threaded (95.4 vs 231.0 s), but the gap narrows as threads are added, to 1.18x at 16 threads (17.6 vs 20.7 s; ratios derived from page data). The claim holds; expect a modest win on a many-core machine. Its distinctive feature is inter-alignment distances, which snp-dists lacks.

**Why tier C:** First-party hyperfine runs (10 per setting) with the raw JSON committed, but the machine and compiler are not stated and the input alignment is not published.

## Use it when

- You compute SNP distance matrices for bacterial alignments, especially on few cores
- You need distances between two different alignments (e.g. Illumina vs Nanopore consensus)

## Skip it when

- You already run snp-dists on 16+ cores: the remaining gap is about 18%

## How it is fast

Compares sequences as byte slices with a tight per-pair loop and parallelises over pairs with rayon.

## What it costs

- Case-insensitive by default since 0.2.0 (use -c to emulate the old behaviour)

## Problems with the evidence

- Hardware and build not stated
- One input alignment

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> We benchmark against [`snp-dists`][snp-dists] (v0.8.2).
>
> — [github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2…](https://github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2604/README.md)

> | psdm      |         1 |   95.4 |  1.0 |  94.2 |     95.3 |  97.9 | | snp-dists |         1 |  231.0 |  4.8 | 224.2 |    231.8 | 240.4 |
>
> — [github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2…](https://github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2604/README.md)

> | psdm      |         4 |   33.0 |  0.8 |  32.5 |     32.7 |  35.0 | | snp-dists |         4 |   61.8 |  0.2 |  61.5 |     61.8 |  62.2 | | psdm      |         8 |   22.3 |  0.1 |  22.1 |     22.3 |  22.4 | | snp-dists |         8 |   33.1 |  0.3 |  32.8 |     33.1 |  33.7 | | psdm      |        16 |   17.6 |  0.2 |  17.4 |     17.5 |  18.0 | | snp-dists |        16 |   20.7 |  0.2 |  20.4 |     2…
>
> — [github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2…](https://github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2604/README.md)

> We use an alignment file of 151 sequences with a length of 4411532bp.
>
> — [github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2…](https://github.com/mbhall88/psdm/blob/d12fabdb6fe103b494d5767e31bdb67d4c8d2604/README.md)

</details>
