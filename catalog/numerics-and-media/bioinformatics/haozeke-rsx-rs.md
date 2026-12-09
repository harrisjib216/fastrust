# rsx (RAD-seq sex-determination toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with Python and C bindings` · `GPL-3.0-or-later` · 🟢 active

> Rust drop-in for RADSex (C++) sex-marker workflows; 8.38x geometric-mean speedup over 56 paired runs, but only 2.77x on the heavy FASTQ step and far higher RSS.

| | |
|---|---|
| **Beats** | RADSex v1.2.0 (C++), the reference workflow for RAD-seq sex-linked marker discovery |
| **Claimed result** | 56 paired timings on four literature datasets: geometric mean 8.38-fold faster than RADSex v1.2.0; process stage 2.77-fold (2.44-fold to 2.96-fold); depth 6.91-fold, frequency 22.5-fold, distribution 29.0-fold; significance 1.25-fold (faster on 13 of 16 pairs). Literature marker tables: 1.23-fold to 18.95-fold; max RSS 1.22–6.01 GiB vs RADSex 16.7–17.1 MiB. Optional CUDA p-value batch up to 29.86-fold |
| **Workload** | FASTQ processing to a marker-by-individual depth table, then depth, frequency, distribution and significance commands, on four published RAD-seq panels at the RADSex workflow minimum depths; five-run medians on deposited 6.93-29.36 million-marker tables. |
| **Metric** | time (wall) |
| **Hardware** | AMD Ryzen Threadripper PRO 3955WX workstation (16 threads) |
| **OS** | Linux |
| **Toolchain** | rsx 0.2.8 (Rust >= 1.85), RADSex v1.2.0 |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS (Intel and ARM), Windows (without map) |
| **Install** | pip install pyrsx, or build with cargo from the repository |
| **Links** | [repository](https://github.com/HaoZeke/rsx-rs) · [benchmark](https://arxiv.org/html/2606.06434v2) |

## Verdict

rsx reproduces RADSex v1.2.0's calls on four published RAD-seq panels (41.9 billion bases). Running identical commands on the same 16-thread workstation, it was faster on 53 of 56 command/dataset/depth pairs, 8.38x in geometric mean. The heavy FASTQ process stage gains only 2.77x (2.44-2.96x). The table-summary commands gain 6.91-29.0x, and significance extraction just 1.25x (slower on 3 of 16 pairs). On the deposited marker tables rsx won all eight comparisons (1.23-18.95x). It used far more resident memory, 1.22-6.01 GiB against RADSex's 16.7-17.1 MiB, mostly page-cache-backed mmap. The map step uses minimap2 rather than BWA-MEM, so it is not a like-for-like comparison.

**Why tier A:** Same-machine, same-command comparison with a Zenodo reproducibility archive, version 0.2.8 named, hardware stated and raw per-run CSVs; written by rsx's authors.

## Use it when

- You run RADSex-style sex-linked marker analyses and want the same calls faster, plus Bayesian marker grades and QC outputs

## Skip it when

- Memory-capped environments that count resident mmap pages: RSS was 1.22-6.01 GiB vs RADSex's 16.7-17.1 MiB
- You need BWA-MEM-based mapping identical to RADSex's map step

## How it is fast

Streams the marker table through bounded-memory accumulators or a two-pass mmap, packs tags as 2-bit sequences inline, and counts sex-group presence with bitmask AND plus popcount instead of per-individual loops; FASTQ counting is parallel.

## What it costs

- Higher measured RSS from file-backed mappings
- GPL-3.0-or-later

## Problems with the evidence

- First-party benchmark
- Largest ratios are on table-summary commands that take seconds anyway; the FASTQ stage is 2.77x
- map uses minimap2 instead of BWA-MEM, a different algorithm

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On four published RAD-seq panels comprising 41.9 billion sequenced bases, rsx reproduced the RADSex v1.2.0 calls, recovered every Bonferroni-significant positive-control marker, and was 8.38-fold faster in geometric mean across 56 paired timings; the CUDA backend adds up to 29.86-fold on the p-value batch.
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

> We ran the identical commands on the downloaded FASTQ files and on the marker tables produced from them, on a single AMD Ryzen Threadripper PRO 3955WX workstation (16 threads)
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

> rsx ran faster on 53 of 56 command-by-dataset-by-depth pairs. With speedup defined as C++ wall time over Rust wall time, the geometric mean is 8.38-fold across the 56 pairs. The process stage alone reaches 2.77-fold (2.44-fold to 2.96-fold across the four datasets). Table-summary commands improve the most: 6.91-fold geometric mean for depth, 22.5-fold for frequency, 29.0-fold for distribution. Sig…
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

> rsx was faster in all eight comparisons, with speedups from 1.23-fold to 18.95-fold. Its maximum RSS was 1.22–6.01 GiB because Linux counts the scanned, file-backed mapping while those pages remain resident; RADSex reported 16.7–17.1 MiB.
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

> The two run different alignment algorithms, so the map timing is not the cost of an identical computation
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

> version 0.2.8 produced every result reported here
>
> — [arxiv.org/html/2606.06434v2](https://arxiv.org/html/2606.06434v2)

</details>
