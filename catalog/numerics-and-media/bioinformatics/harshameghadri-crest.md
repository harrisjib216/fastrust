# CREST (Chunked Rust Engine for Single-cell Transcriptomics, scanpy-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3) with a Python scanpy-style API` · `MIT` · 🟢 active

> A Rust re-implementation of the scanpy pipeline that runs 3-17x faster than scanpy at its best thread count on datasets above ~10k cells, with an out-of-core mode at ~1 GB.

| | |
|---|---|
| **Beats** | scanpy 1.11 (igraph Leiden, numba warmed up) running the standard tutorial pipeline |
| **Claimed result** | Core workflow, best vs best (Threadripper PRO 3975WX): PBMC 68k 9.13 s vs 93.8 s (10.28×), synthetic 200k 20.0 s vs 333 s (16.70×), PBMC 3k 1.20×; 1 thread PBMC 68k 46.3 s vs 195 s. 4-core VM: 100k cells 346.4 s vs 56.8 s (6.1x), 68k 133.7 s vs 18.8 s (7.1x). seurat_v3 HVG 0.48–0.56× (slower) |
| **Workload** | scanpy tutorial pipeline on single-cell RNA-seq (read, QC, HVG, scale+PCA, neighbors, Leiden, UMAP, t-test and Wilcoxon markers), 2,700 to 200,000 cells |
| **Metric** | median wall time of the core workflow over 5 repeats; peak RSS |
| **Hardware** | AMD Threadripper PRO 3975WX (32 cores / 64 threads, 123 GB), performance governor; also a 4-core / 17 GB cloud VM |
| **OS** | Ubuntu 26.04 (Threadripper run) |
| **Toolchain** | CREST dev d75475e (0.4.0 line); scanpy 1.11; Python 3.11.15 on the VM run |
| **Measured** | 2026-10-02 |
| **Last commit** | 2026-10-03 |
| **Platforms** | CPython wheels |
| **Install** | pip install crest-sc |
| **Links** | [repository](https://github.com/harshameghadri/crest) · [documentation](https://pypi.org/project/crest-sc/) · [benchmark](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md) |

## Verdict

The speedups hold up and the project handles thread counts fairly: its headline is the smaller of 'matched threads' and 'best vs best', because scanpy gets slower above 8 threads (PBMC 68k: 93.8 s at 8 threads, 210 s at 64). Best vs best on a 32-core Threadripper, the core workflow is 1.20x faster on PBMC 3k, rising to 10.28x on PBMC 68k and 16.70x on 200k synthetic cells, with 1.6-4.7x less memory; on one thread PBMC 68k takes 46.3 s vs 195 s. The README's 4-core VM table (7.1x, 6.1x) matches the committed report. CREST is slower for seurat_v3 HVG (0.48-0.56x) and on tiny datasets for PCA/UMAP, and Leiden clusters agree with scanpy at ARI 0.87-0.89 rather than exactly.

**Why tier A:** First-party, with a one-command public harness, 5 repeats with bootstrap CIs, a named CPU with the governor set, thread scans, committed per-step results for the 4-core run, and accuracy checks against scanpy.

## Use it when

- You run the standard scanpy workflow on tens of thousands of cells or more
- Your dataset does not fit in RAM with scanpy (200k cells ran out of memory on 16.9 GB)

## Skip it when

- You rely on seurat_v3 HVG selection speed (about 2x slower)
- Your datasets are a few thousand cells (1.2x)
- You need bit-identical Leiden clusters to scanpy (ARI 0.87-0.89)

## How it is fast

Rust kernels for sparse QC, HVG, scaling, PCA, kNN, Leiden, UMAP and rank tests that parallelize to 64 threads (scanpy stops scaling at ~8), plus chunked Parquet streaming that keeps memory near 1 GB.

## What it costs

- Re-implementation: coverage of scanpy's API is partial

## Problems with the evidence

- The headline 64-thread run's full report is archived off-repo; the committed report is the older 4-core run
- Matched-thread ratios (up to 27.83x) overstate the gain because scanpy slows down above 8 threads

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | PBMC 68k | 68,551 | 9.13 | 9.13 (64) | 210 | 93.8 (8) | 22.97× | 10.28× | **10.28×** | 3.17× |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> | synthetic 200k | 199,531 | 20.0 | 20.0 (64) | 555 | 333 (8) | 27.83× | 16.70× | **16.70×** | 4.70× |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> | PBMC 3k | 2,700 | 4.35 | 2.79 (8) | 5.21 | 4.68 (8) | 1.20× | 1.68× | **1.20×** | 1.58× |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> Same Threadripper PRO 3975WX (32 cores / 64 threads, 123 GB), CPU governor set to `performance`, 5 repeats
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> **Thread scaling** (PBMC 68k, core workflow, 1→64 threads): CREST 46.3 s → 9.13 s (5.08×, Amdahl serial fraction 0.19, still improving at 64). scanpy 195 s → 93.8 s at its best (8 threads, 2.08×)
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> | `seurat_v3` HVG (10k–200k cells) | 0.48–0.56× (loess fit runs in Python; at 2,700 cells, PBMC 3k, it's 1.14×) |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> | **total** | 346.4 s | 56.8 s | 109.4 s | 6.1x |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/bench/whitepaper/results/report.md)

> | **total** | 133.7 s | 18.8 s | 24.4 s | 7.1x |
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/bench/whitepaper/results/report.md)

> Machine: 4 cores, 17 GB RAM, Python 3.11.15.
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/bench/whitepaper/results/report.md)

> 4-core / 16.9 GB machine (scanpy 1.11 with igraph Leiden, numba JIT warmed up beforehand; CREST in-memory and streamed from Parquet).
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/README.md)

> Threadripper PRO 3975WX (32 cores / 64 threads, 128 GB), Ubuntu 26.04, CPU governor
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

> crest-bench-rinamochana-20261002-0323.tar.gz
>
> — [github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabb…](https://github.com/harshameghadri/crest/blob/25333dc27b21300caa21351fdbaabbb229d3ed2f/docs/benchmarks.md)

</details>
