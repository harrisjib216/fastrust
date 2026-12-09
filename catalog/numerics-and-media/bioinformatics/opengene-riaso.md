# RIASO (spatial transcriptomics analysis)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust spatial-transcriptomics pipeline (CLI and Python bindings) that runs a standard scanpy-style analysis about 6x faster than scanpy on one slice.

| | |
|---|---|
| **Beats** | scanpy (also stereopy, Seurat and Giotto) |
| **Claimed result** | Total ≈12 s vs scanpy ≈75, stereopy ≈29, Seurat ≈396, Giotto ≈201; normalize + log1p 0.03 vs 13.48 s; neighbors 0.16 vs 22.32 s; peak memory 1.67 GB |
| **Workload** | Read, QC, filter, normalize, HVG, scale, PCA, neighbors, UMAP, clustering and marker genes on a 2,931-spot x 27,154-gene slice |
| **Metric** | Wall time per step (seconds) and peak memory |
| **Last commit** | 2026-11-12 |
| **Platforms** | Linux (Bioconda), Python bindings (riasopy) |
| **Install** | conda install -c bioconda riaso (or pip install riasopy) |
| **Links** | [repository](https://github.com/OpenGene/riaso) · [benchmark](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md) |

## Verdict

On one 2,931-spot mouse brain slice the full default chain takes about 12 s against about 75 s for scanpy and 29 s for stereopy, with lower peak memory. Steps are not all equivalent algorithms (riaso's PCA is slower than stereopy or Seurat; neighbors and UMAP implementations differ), and no hardware or versions are given.

**Why tier C:** First-party step table for a single small dataset with no hardware, versions or repeat counts.

## Use it when

- You process many Stereo-seq or Visium-style slices with the default chain

## Skip it when

- You need scanpy's exact algorithms or plugin ecosystem

## How it is fast

A compiled pipeline over sparse matrices with native readers for GEF/GEM and h5ad, avoiding AnnData copies and Python overhead between steps.

## Problems with the evidence

- One small dataset; no hardware or versions
- PCA is slower than stereopy and Seurat
- Different algorithms per step make totals a pipeline comparison, not like-for-like

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> The benchmark uses a 2,931-spot × 27,154-gene mouse brain slice, comparing riaso with scanpy, stereopy, Seurat and Giotto.
>
> — [github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f0…](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md)

> | Normalize + log1p | 0.03 | 13.48 | 0.25 | 2.28 | 4.68 |
>
> — [github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f0…](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md)

> | PCA | 6.95 | 11.01 | 0.52 | 1.01 | 7.79 | | Neighbors | 0.16 | 22.32 | 10.45 | 0.67 | 0.58 |
>
> — [github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f0…](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md)

> | Total | ≈12 | ≈75 | ≈29 | ≈396 | ≈201 |
>
> — [github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f0…](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md)

> | riaso | 1.67 | marker |
>
> — [github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f0…](https://github.com/OpenGene/riaso/blob/16fb1a3ba55ca25d6d2affc4d9e1121966f06779/README.md)

</details>
