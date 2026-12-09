# bixverse (Rust single-cell and computational biology suite for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (extendr) with thin R wrappers; a Python wrapper over the same core` · `MIT` · 🟢 active

> A Rust-backed single-cell suite for R that ran a full 100k-cell pipeline in 15-19 s against about 2 minutes for Seurat or Scanpy, and finished 685k real cells where in-memory tools ran out of memory.

| | |
|---|---|
| **Beats** | Seurat 5.6.0 (in memory and with BPCells), Scanpy 1.12.4 (in memory and with Dask), scrapper 1.6.3 and CyteArc 1.3.0 |
| **Claimed result** | Simulation, 100k cells, total without tSNE: bixverse h5ad 15 s, Scanpy h5ad 122, Seurat std h5ad 125, Seurat BPCells 223; peak GB 1.6 vs Scanpy 2.6, Seurat 8.9; ARI 0.976 vs Scanpy 0.884, Seurat 0.812. PBMC 500k: bixverse 73 s vs Scanpy 832 s (11x), 6.6 GB vs 14.2 GB; full data bixverse 151 s, Seurat + BPCells 3,012 s |
| **Workload** | A standard single-cell RNA-seq pipeline (load, QC, HVG, PCA, Harmony, kNN/sNN, Leiden, UMAP, DGE, tSNE) on simulated data (100k-1M cells, 24 batches) and the Parse 1M PBMC data set |
| **Metric** | wall seconds per step and in total (one run each), peak memory, and clustering/embedding quality against truth |
| **Hardware** | Apple M1 Max, Docker Desktop containers capped at 8 CPUs and 24 GB |
| **OS** | Linux containers on macOS (Docker Desktop) |
| **Toolchain** | bixverse 0.8.1, manifoldsR 0.5.0, Scanpy 1.12.4, scrapper 1.6.3, Seurat 5.6.0, CyteArc 1.3.0 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-29 |
| **Platforms** | R via r-universe binaries (source builds need Rust); Python |
| **Install** | install.packages("bixverse", repos = c("https://gregorlueg.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/GregorLueg/bixverse) · [documentation](https://gregorlueg.github.io/bixverse) · [benchmark](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md) |

## Verdict

In the author's end-to-end benchmark on an 8-CPU, 24 GB container, a full pipeline (load to DGE, without tSNE) on 100k simulated cells took 15-19 s with bixverse against 125-151 s for Seurat and 122-141 s for Scanpy, at 1.6 GB peak against 8.9 GB and 2.6-4.8 GB, with clustering quality as good or better against the simulation truth (ARI 0.976 vs 0.812 Seurat, 0.884 Scanpy). On real PBMC data at 500k cells it was 11x faster than in-memory Scanpy (73 s vs 832 s), and on the full 685k-cell set it finished in 151 s where in-memory Seurat and Scanpy ran out of memory and Seurat + BPCells took 3,012 s.

**Why tier A:** First-party, but the harness, Docker images, data generation, raw per-step timings and quality scores are published, with the machine, resource caps and every tool's version stated; each configuration was run once.

## Use it when

- Single-cell data sets of hundreds of thousands of cells or more on a laptop-sized machine
- Repeated analyses where the one-off conversion into its store pays back

## Skip it when

- You depend on the Seurat or Bioconductor object ecosystem and its downstream packages
- One-shot analyses of small data, where conversion cost and familiarity matter more

## How it is fast

Counts are converted once into an on-disk Rust binary store and every step streams chunks through Rust kernels (PCA, Harmony, NN-Descent kNN, Leiden, UMAP, Wilcoxon DGE) with metadata in DuckDB, so no step materialises the full matrix in R.

## What it costs

- A different object model and API from Seurat and Scanpy
- Up-front conversion into its store (48 s from h5ad on the full PBMC data)

## Problems with the evidence

- First-party benchmark, one run per configuration on a Docker VM on an M1 Max
- Memory is cgroup anonymous memory, which favours out-of-core tools such as bixverse
- Scanpy Dask skips DGE, and quality metrics depend on parameter choices per tool

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> - **Machine**: M1 Max, Docker Desktop, containers capped at   `--cpus=8 --memory=24g`.
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/methods.md)

> Stack: bixverse 0.8.1, bixverse.gpu 0.6.1, manifoldsR 0.5.0, Scanpy 1.12.4, scrapper 1.6.3, Seurat 5.6.0, CyteArc 1.3.0.
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> ### 100k cells (96,342 after QC)
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> | total without tSNE | 19 | 15 | 12 | 9 | 141 | 122 | 77 | 112 | 83 | 216 | 151 | 125 | 223 | 186 | 164 | | **peak GB** | **1.6** | **1.6** | **1.9** | **1.5** | **4.8** | **2.6** | **1.8** | **5.5** | **5.5** | **3.3** | **8.9** | **8.9** | **2.5** | **7.7** | **8.3** |
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> | bixverse | 11 | 0.976 | 0.958 |
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> | Scanpy | 11 | 0.884 | 0.855 |
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> | Seurat std | 13 | 0.812 | 0.911 |
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> at 500k, the largest size it survives: bixverse   from h5ad is 11x faster without tSNE (73 s against 832 s) at under half the   memory (6.6 GB against 14.2 GB).
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> Four frameworks finish the   full set, all out-of-core: bixverse in 151 s from h5ad (202 s from mtx;   81 s and 75 s on wgpu and MLX), Scanpy Dask in 490 s without DGE, CyteArc   in 1,300 s (1,521 s from mtx), Seurat + BPCells in 3,012 s. Everything that holds the counts in memory dies at   load.
>
> — [github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735…](https://github.com/GregorLueg/single-cell-benchmark/blob/e616738c3207059735745b7f415b88ead806fc66/docs/results.md)

> This is an *opinionated* package taking bioinformatics and computational biology workflows from R and Python, reimplementing them in Rust and exposing them through thin R wrappers.
>
> — [github.com/GregorLueg/bixverse/blob/1b64201fcf74f6c4159f7fd79bd39c5…](https://github.com/GregorLueg/bixverse/blob/1b64201fcf74f6c4159f7fd79bd39c5a633bfb26/README.md)

</details>
