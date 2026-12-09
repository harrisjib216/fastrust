# harmorust (Rust kernel for Harmony single-cell batch integration)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (CLI and library) called from an R package` · `MIT` · 🟢 active

> A Rust port of Harmony's batch-integration kernel that runs about 2x faster than the CRAN package's C++ loop on synthetic atlases of up to 8,000 cells.

| | |
|---|---|
| **Beats** | The CRAN harmony 2.0.5 package's C++ (RcppArmadillo) integration kernel |
| **Claimed result** | Median wall time, original Harmony vs harmorust, default nclust: atlas-500 16.3 ms vs 7.92 ms (2.06×); atlas-8000 1.15 s vs 543.9 ms (2.12×); geometric mean 1.98×, ncores=1 1.67×; nclust=20 atlas-8000 253.7 ms vs 165.9 ms (1.53×), geometric mean 1.87×; nclust=5 geometric mean 2.26× |
| **Workload** | One Harmony integration (max_iter = 8, early stopping off, lambda = 1, 20 PCs, 4 batches) on synthetic atlases of 500 to 8,000 cells |
| **Metric** | median wall time (2 warmups, 5 repeats) |
| **Hardware** | 4-core Intel Xeon |
| **Toolchain** | rustc 1.89.0 (rust-toolchain.toml), fat LTO, codegen-units = 1; Harmony 2.0.5 with reference BLAS |
| **Measured** | 2026-10-26 |
| **Last commit** | 2026-11-28 |
| **Platforms** | R >= 4.2 via r-universe; source installs need rustc >= 1.89 |
| **Install** | install.packages("harmorust", repos = c("https://NebilI.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/NebilI/harmony-rs) · [documentation](https://nebili.r-universe.dev/harmorust) · [benchmark](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md) |

## Verdict

On synthetic atlases of 500-8,000 cells with identical hyperparameters, the Rust kernel ran about twice as fast as Harmony's C++ loop (geometric mean 1.98x at the default cluster count, 1.87x at 20 clusters, 2.26x at 5), and 1.67x on a single core. The gain is real but modest, and was measured only on small inputs against Harmony linked to R's reference BLAS.

**Why tier A:** First-party, but the compare command and scripts are in the repository with the protocol (warmups, repeats, hyperparameters), date, Harmony version and a pinned rustc 1.89.0 toolchain; the CPU is described only as a 4-core Xeon.

## Use it when

- Running Harmony repeatedly (parameter sweeps, many samples) where the integration step itself is the bottleneck

## Skip it when

- You need bit-identical output: harmorust computes in f64 where Harmony uses float, so results differ slightly
- Integration is a small share of the pipeline runtime

## How it is fast

The soft k-means, diversity penalty and per-cluster ridge loop are rewritten with a column-major layout, a fused ridge step, cached updates and vectorised std::arch exp/ln, compiled with fat LTO; Harmony's Armadillo code leans on whatever BLAS R is linked to.

## What it costs

- Not a byte-for-byte reproduction of Harmony's numbers
- Requires a Rust toolchain to build

## Problems with the evidence

- Only synthetic atlases up to 8,000 cells; real atlases are often 100x larger
- Harmony was linked to R's reference BLAS; an optimised BLAS may narrow the gap
- Called from R through a separate binary; the drop-in CLI path roughly doubled the time at 500 cells (6.11 ms vs 3.35 ms)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Both kernels get the same embeddings and hyperparameters (`max_iter = 8`, early stopping off, `lambda = 1`, 20 PCs, 4 batches). Times are **median wall time** after 2 warmup runs and 5 measured repeats.
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> Measured on this 4-core machine against Harmony 2.0.5 / reference BLAS / harmorust 0.1.0 (`ncores=4` unless noted), 2026-10-26 America/New_York
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> | atlas-500 | 500 | 20 | 17 | 16.3 ms | 7.92 ms | 2.06× |
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> | atlas-8000 | 8000 | 20 | 100 | 1.15 s | 543.9 ms | 2.12× |  Geometric-mean speedup: **1.98×**. Same protocol at `ncores=1`: 1.67× geo-mean (500 / 2000 / 8000).
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> | atlas-8000 | 8000 | 20 | 20 | 253.7 ms | 165.9 ms | 1.53× |  Geometric-mean speedup: **1.87×**.
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> Geometric-mean speedup: **2.26×**. Drop-in CLI (`--via-r-package`, JSON/`run-bin` overhead included) was 6.11 ms at 500 cells and 19.6 ms at 2000 cells (`nclust=5`), vs 3.35 ms / 11.0 ms in-process.
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/PARITY.md)

> On a 4-core Xeon against Harmony 2.0.5
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/README.md)

> channel = "1.89.0"
>
> — [github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bb…](https://github.com/NebilI/harmony-rs/blob/f5754d0bf70544a0773346bb26ca476bbbf02733/rust-toolchain.toml)

</details>
