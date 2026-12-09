# cellchatr (Rust ligand-receptor screening helpers for CellChat)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust Wilcoxon and lookup helpers for CellChat workflows; its '183x faster than identifyOverExpressedGenes' compares a parallel Rust test with a naive R loop, not CellChat.

| | |
|---|---|
| **Beats** | CellChat's identifyOverExpressedGenes (which by default runs presto's C++ Wilcoxon test); measured instead against a hand-written loop over stats::wilcox.test |
| **Claimed result** | README, MacBook Air M-series, 8 cores, Rust vs 'Base R': 2,000 genes × 200 cells × 2 cell types 4.5ms vs 822ms (183x); same size, vignette 57ms vs 900ms (16x); 10,000 genes × 500 cells × 5 cell types 100ms vs ~5.5 hrs (est.) (>1000x). Gene lookups: Rust 1.9ms vs R 0.29ms and 2.5ms vs 0.38ms (R faster) |
| **Workload** | One-sided Wilcoxon rank-sum tests of each gene in each cell group against all other cells on random normal matrices, keeping genes below p = 0.05; plus gene-set and ligand-receptor table lookups. |
| **Metric** | time |
| **Hardware** | MacBook Air, Apple M-series, 8 cores |
| **OS** | macOS |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-20 |
| **Platforms** | R package (Bioconductor, r-universe) |
| **Install** | BiocManager::install("cellchatr") |
| **Links** | [repository](https://github.com/mayankgandhi13/cellchatr) · [documentation](https://bioconductor.org/packages/cellchatr) · [benchmark](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md) |

## Verdict

The vignette presents rust_wilcoxon_filter() as '183x faster' than CellChat's identifyOverExpressedGenes(), but the benchmark never runs CellChat: the 'Base R' side is a hand-written double loop calling stats::wilcox.test once per gene and cell type and growing a vector with c(), while CellChat's own function defaults to do.fast = TRUE, which uses presto's compiled wilcoxauc. The Rust side also runs on 8 cores against a single-threaded loop. The README's two rows for the same 2,000 × 200 dataset disagree by 11x (183x and 16x), and the '>1000x' row compares a measured 100 ms with an estimated '~5.5 hrs'. The same author's later Bioconductor release (1.1.0) drops all of these figures and says only that the vignette times an equivalent wilcox.test() loop.

**Why tier D:** First-party summary table with no versions, an unnamed 'M-series' laptop, one estimated rather than measured baseline, and a comparator that isn't the function it claims to replace.

## Skip it when

- You already use CellChat's default identifyOverExpressedGenes(do.fast = TRUE), which uses presto and was never compared
- Gene-set lookups, where base R's %in% was 6-7x faster than the Rust versions

## How it is fast

Each gene-by-group Wilcoxon test is computed in Rust and the tests are spread across cores with rayon, instead of one stats::wilcox.test call per test in an R loop. CellChat's default path already uses presto, which computes all the tests in one vectorised C++ pass, and that path was not benchmarked.

## What it costs

- Parallel by default, competing with other work in the R session

## Problems with the evidence

- The comparator is a hand-written wilcox.test loop, not CellChat
- The 183x and 16x rows are for the same data size; the >1000x row uses an estimated baseline
- The later Bioconductor release (1.1.0) removed these speedup figures

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Tested on MacBook Air M-series (aarch64-apple-darwin, 8 cores):
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | 2,000 genes × 200 cells × 2 cell types | 4.5ms | 822ms | **183x** |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | 2,000 genes × 200 cells × 2 cell types (vignette) | 57ms | 900ms | **16x** |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | 10,000 genes × 500 cells × 5 cell types | 100ms | ~5.5 hrs (est.) | **>1000x** |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | `rust_subset_genes()` | 1.9ms | 0.29ms | R faster — FFI overhead dominates |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | `rust_match_lr_pairs()` | 2.5ms | 0.38ms | R faster — FFI overhead dominates |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/README.md)

> | `rust_wilcoxon_filter()` | `identifyOverExpressedGenes()` | 183x faster |
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/vignettes/cellchatr-workflow.Rmd)

> p <- wilcox.test(group, other, alternative = "greater")$p.value
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/vignettes/cellchatr-workflow.Rmd)

> overexpressed <- c(overexpressed, gene_names[g])
>
> — [github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943…](https://github.com/mayankgandhi13/cellchatr/blob/19be0ab2a5925e4e8001188943adb5ed9ba44e28/vignettes/cellchatr-workflow.Rmd)

> thresh.pc = 0, thresh.fc = 0, thresh.p = 0.05, do.DE = TRUE, do.fast = TRUE, min.cells = 10) {
>
> — [github.com/jinworks/CellChat/blob/75253cd0c9e68410e6e721a6d3a0419a1…](https://github.com/jinworks/CellChat/blob/75253cd0c9e68410e6e721a6d3a0419a1d7e358f/R/utilities.R)

> genes.de <- presto::wilcoxauc(data.use, labels, groups_use = level.use)
>
> — [github.com/jinworks/CellChat/blob/75253cd0c9e68410e6e721a6d3a0419a1…](https://github.com/jinworks/CellChat/blob/75253cd0c9e68410e6e721a6d3a0419a1d7e358f/R/utilities.R)

> cellchatr runs these tests in parallel in Rust, and the vignette includes a reproducible timing comparison against an equivalent `wilcox.test()` loop.
>
> — [github.com/bioc/cellchatr/blob/b2bc37afb7e74a4b7ccd044f677052c0ec57…](https://github.com/bioc/cellchatr/blob/b2bc37afb7e74a4b7ccd044f677052c0ec57693d/README.md)

</details>
