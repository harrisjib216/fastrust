# seurust (Rust replacements for Seurat's C++ kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (extendr) behind Seurat's C++ function signatures` · `MIT` · 🟢 active

> Drop-in Rust ports of Seurat's C++ kernels that win most micro-benchmarks by 1.1-3x (up to 18x on one), but made an end-to-end pipeline only 3% faster.

| | |
|---|---|
| **Beats** | Seurat 5.6.0's own Rcpp/C++ native kernels (LogNorm, FastSparseRowScale, ComputeSNN, IntegrateDataC, modularity clustering and others) |
| **Claimed result** | Median per-kernel time, Seurat C++ vs seurust: FastSparseRowScaleWithKnownStats 104 ms vs 5.73 ms (18.20×); FastExpMean 4.49 ms vs 0.76 ms (5.91×); LogNorm 1.24 ms vs 0.86 ms (1.43×); ComputeSNN 1.30 ms vs 1.04 ms (1.25×); RunModularityClusteringCpp 4.93 ms vs 4.60 ms (1.07×); row_sum_dgcmatrix 0.92×; 36 of 38 kernels faster. Earlier end-to-end pipeline: total native kernels 2.39 s vs 2.33 s (1.03×), variable features 0.68×, clustering 0.84× |
| **Workload** | Individual Seurat native kernels on synthetic sparse and dense matrices (up to 5,000 x 2,000), plus an earlier simulated PBMC-style pipeline of ~2,500 cells and 2,000 genes |
| **Metric** | median time (microbenchmark) |
| **Hardware** | Cloud VM, Intel Xeon @ 2.10 GHz, 4 vCPUs, 15 GiB; both run with setThreads(3) |
| **OS** | Ubuntu 24.04.5 LTS (x86_64) |
| **Toolchain** | rustc 1.97.0 release profile (lto = true, codegen-units = 1); R 4.3.3, Seurat 5.6.0, Matrix 1.6.5 |
| **Last commit** | 2026-11-27 |
| **Platforms** | R >= 4.0 via r-universe or GitHub (source builds need Rust >= 1.81) |
| **Install** | install.packages("seurust", repos = c("https://NebilI.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/NebilI/seurust) · [documentation](https://nebili.r-universe.dev/seurust) · [benchmark](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md) |

## Verdict

Kernel by kernel the Rust ports win 36 of 38 micro-benchmarks, mostly by 1.1-3x and up to 18.20x on FastSparseRowScaleWithKnownStats, but the clustering and SCT kernels sit at parity and the only end-to-end measurement (an older single-cell pipeline) found the summed native-kernel time just 1.03x faster, with variable-feature selection and clustering slower in Rust. A real Seurat analysis should expect little change in wall time.

**Why tier A:** First-party, but the kernel benchmark script is in the repository and the README states the CPU, OS, R, Seurat and rustc versions; it notes the VM is shared and noisy. The end-to-end pipeline scripts are no longer published.

## Use it when

- Workflows dominated by sparse row scaling or variance computations on large matrices
- You want to experiment with a parity-tested alternative native backend for Seurat

## Skip it when

- Expecting a faster overall Seurat analysis: PCA, UMAP and neighbour search stay in R or Annoy
- Clustering-heavy work, where the Rust kernel was at parity or slower

## How it is fast

The kernels are rewritten in Rust with the same names and signatures as Seurat's Rcpp layer, avoiding some intermediate copies and parallelising sparse row statistics; the largest win comes from scaling rows with precomputed statistics without materialising a dense intermediate.

## What it costs

- Swaps Seurat's native layer for a third-party one; parity is tested but not guaranteed for every kernel
- Needs a Rust toolchain for source installs

## Problems with the evidence

- Kernel timings are on small inputs (mostly sub-10 ms) on a shared cloud VM with about ±10% noise
- Measured on an unreleased commit (f1443e1)
- The end-to-end pipeline number is older, from a different machine and Seurat version, and its scripts are no longer published

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Median runtime for every ported native function, Seurat's C++ kernels against seurust. **Speedup = Seurat time ÷ seurust time.**
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> **36 of 38** kernels were faster.
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `LogNorm` | 5,000 × 2,000 sparse, 5% nonzero | 1.24 ms | 0.86 ms | **1.43×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `FastExpMean` | 5,000 × 2,000 sparse, 5% nonzero | 4.49 ms | 0.76 ms | **5.91×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `FastSparseRowScaleWithKnownStats` | 5,000 × 2,000 sparse, 5% nonzero | 104 ms | 5.73 ms | **18.20×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `ComputeSNN` | 1,500 cells, k = 20 | 1.30 ms | 1.04 ms | **1.25×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `RunModularityClusteringCpp` | 250-cell SNN, 10 iterations | 4.93 ms | 4.60 ms | **1.07×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | `row_sum_dgcmatrix` | 6,000 × 1,500 sparse, 4% nonzero | 0.12 ms | 0.13 ms | 0.92× |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | CPU | Intel Xeon Processor @ 2.10 GHz, 4 vCPUs (1 thread per core); seurust and Seurat run with `setThreads(3)` |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | OS | Ubuntu 24.04.5 LTS (x86_64), kernel 6.18.44 |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | Rust | rustc 1.97.0, release profile |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | Variable features | 0.068 | 0.100 | 0.68× |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | Clustering | 0.234 | 0.280 | 0.84× |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> | **Total native kernels** | **2.39** | **2.33** | **1.03×** |
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> This is a separate, earlier measurement on Ubuntu 22.04 (Docker dev image, R 4.6, Rust 1.95), not the machine in the table above, and it predates Seurat 5.6.0.
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/README.md)

> [profile.release] opt-level = 3 lto = true codegen-units = 1
>
> — [github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faa…](https://github.com/NebilI/seurust/blob/fc513ec8ea48b7d51c102a3c701ffb3f9faab6fe/seurust/src/rust/Cargo.toml)

</details>
