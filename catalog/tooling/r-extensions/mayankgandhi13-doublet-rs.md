# doublet-rs / doubletrs (Rust DoubletFinder for single-cell RNA-seq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (rayon, ndarray) with an extendr R package` · `MIT` · 🟢 active

> A drop-in Rust replacement for DoubletFinder that reproduces its scores exactly and runs 1.5-4x faster end to end (10-20x on the step it replaces).

| | |
|---|---|
| **Beats** | DoubletFinder, the R package (on Seurat) for artificial-nearest-neighbour doublet detection |
| **Claimed result** | Total time DoubletFinder vs doublet-rs: pbmc-ch (15,272 cells) 39 s vs 10 s; mkidney-ch (21,179) 91 s vs 31 s; HMEC-orig-MULTI (26,426) 202 s vs 79 s. Replaced step ~32 s vs 1.8 s, ~68 s vs 3.5 s, ~118 s vs 11 s; 'End to end, doublet-rs is 1.5 to 4 times faster'; pANN identical for 504,717 / 504,717 cells |
| **Workload** | Doublet detection (pN = 0.25, pK = 0.09, 10 PCs, default Seurat preprocessing) on real 10x datasets with experimentally identified doublets |
| **Metric** | wall time of a single run; AUPRC/AUROC for accuracy |
| **Hardware** | Shared HPC cluster (Northeastern Explorer) with mixed node types |
| **Toolchain** | doubletrs 0.1.0 (extendr), rust-version 1.71 |
| **Last commit** | 2026-10-23 |
| **Platforms** | R (CRAN as doubletrs); Python binding planned |
| **Install** | install.packages("doubletrs") |
| **Links** | [repository](https://github.com/mayankgandhi13/doublet-rs) · [documentation](https://cran.r-project.org/package=doubletrs) · [benchmark](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md) |

## Verdict

On three of the Xi & Li (2021) benchmark datasets (15-26k cells) the full run took 10 s vs 39 s, 31 s vs 91 s and 79 s vs 202 s, and the step it replaces (DoubletFinder's dense cell-by-cell distance matrix and sorting) dropped from ~32-118 s to 1.8-11 s; across all 16 datasets it reproduced DoubletFinder's pANN exactly. The speedup is end-to-end 1.5-4x because Seurat preprocessing is shared, and the memory savings the project is built for were not measured.

**Why tier C:** First-party; the validation scripts, Slurm jobs and raw per-run results are in the repository, but the timings are single runs on a shared cluster with mixed node types and no CPU or toolchain stated.

## Use it when

- Running DoubletFinder or its pK sweep on datasets of tens of thousands of cells
- Machines where DoubletFinder's dense distance matrix exhausts memory

## Skip it when

- Small datasets, where Seurat preprocessing dominates the run time anyway
- Expecting HNSW mode to help: it was slower than exact search at these sizes (45 s vs 11 s)

## How it is fast

Instead of building DoubletFinder's dense cells-by-cells distance matrix and sorting every row in R, it runs an exact k-nearest-neighbour search over the PCA embedding in parallel with rayon, which needs neither the matrix nor the full sort.

## What it costs

- Another native dependency next to Seurat; source installs need Rust

## Problems with the evidence

- Speed is from single runs on a shared cluster with mixed node types
- Peak memory, the project's stated motivation, was not compared
- Timings shown for 3 of the 16 datasets

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **Speed.** End to end, doublet-rs is 1.5 to 4 times faster. Most of the remaining time is Seurat preprocessing, which both tools share; the step doublet-rs replaces (DoubletFinder's dense distance matrix and per-cell sorting) is roughly 10 to 20 times faster:
>
> — [github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a08918…](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md)

> | pbmc-ch | 15,272 | 39 s | 10 s | ~32 s | 1.8 s | | mkidney-ch | 21,179 | 91 s | 31 s | ~68 s | 3.5 s | | HMEC-orig-MULTI | 26,426 | 202 s | 79 s | ~118 s | 11 s |
>
> — [github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a08918…](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md)

> doublet-rs reproduces its pANN for **504,717 / 504,717 cells** (every cell, every dataset, every seed)
>
> — [github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a08918…](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md)

> Timings are single runs on a shared cluster with mixed node types, so treat them as approximate. Peak memory was not compared here, because both tools ran in the same process; that is the next step.
>
> — [github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a08918…](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md)

> HNSW is *slower* than exact search at these sizes (45 s vs 11 s on HMEC-orig-MULTI)
>
> — [github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a08918…](https://github.com/mayankgandhi13/doublet-rs/blob/5a9e393f1887dfe3de7a0891886d0e8bfcc0984d/README.md)

</details>
