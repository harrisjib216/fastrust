# RustScenic (Rust rewrite of pySCENIC and SCENIC+ gene-regulatory-network stages)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python package)` · `Apache-2.0` · 🟢 active

> Rust rewrite of pySCENIC/SCENIC+ stages; network inference on 1.3M cells ran about 3x faster than arboreto (GRNBoost2) with 55-79% less memory.

| | |
|---|---|
| **Beats** | arboreto 0.1.6 (GRNBoost2, the network-inference step of pySCENIC) with Dask or multiprocessing; whole pySCENIC and SCENIC+ workflows |
| **Claimed result** | GRN inference on 1,306,127 cells: 31m20s vs 96m00s (arboreto, Dask) and 92m12s (multiprocessing), 3.06x and 2.94x faster; whole RNA workflow 3.85x faster than pySCENIC (47.1 vs 168.4 minutes, matched-hardware estimate) and paired RNA+ATAC workflow 14.4x faster than SCENIC+ |
| **Workload** | Gene-regulatory-network inference on 1,306,127 real mouse-brain cells, 2,095 selected genes and 256 TFs, three seeds; whole RNA and RNA+ATAC workflows on 1.3M and 817,740 cells |
| **Metric** | median wall-clock time and peak PSS over three seeds |
| **Hardware** | Intel Xeon Platinum 8568Y+, 16 CPUs |
| **Toolchain** | Python 3.12.5 (rustc version not stated) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython 3.10-3.14 on Linux, macOS and Windows (prebuilt wheels) |
| **Install** | python -m pip install rustscenic |
| **Links** | [repository](https://github.com/Ekin-Kahraman/rustscenic) · [documentation](https://ekin-kahraman.github.io/rustscenic/) · [benchmark](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md) |

## Verdict

On 1,306,127 real mouse-brain cells with matched inputs and hardware, three seeds and 16 CPUs, RustScenic 0.5.0's network inference took a median 31m20s against arboreto's 96m00s with Dask and 92m12s with multiprocessing: 3.06x and 2.94x faster with 78.7% and 54.5% lower peak PSS. The README's larger headline figures (3.85x vs pySCENIC, 14.4x vs SCENIC+) are for whole configured workflows whose linking, pruning and assembly steps differ, and the pySCENIC side was not rerun on the same nodes, so treat those as workflow-level estimates.

**Why tier C:** First-party; the harness, seeds, CPU model and Python and arboreto versions are committed, but no rustc version is given and the network rankings of the two tools differ.

## Use it when

- pySCENIC or arboreto network inference on atlas-scale single-cell data runs out of memory or takes hours
- You want SCENIC-style regulons from a pip-installable package with fewer dependencies

## Skip it when

- You need results identical to a published pySCENIC or SCENIC+ analysis: network rankings and downstream steps differ

## How it is fast

Gradient-boosted tree fitting for each target gene runs in native Rust threads on a sparse expression matrix, avoiding arboreto's Dask scheduling, Python-object overhead and per-worker data copies.

## What it costs

- Different algorithms in later stages mean outputs are not drop-in identical to SCENIC+

## Problems with the evidence

- First-party benchmark; network rankings differ from arboreto, so it is performance evidence, not proof of biological equivalence
- The 3.85x pySCENIC figure is a matched-hardware estimate: pySCENIC was not rerun and the v0.7.0 runs used different nodes
- Workflow comparisons (3.85x, 14.4x) compare different linking, pruning and assembly methods
- Timings exclude data preparation, which on the full atlas took 7m18s and peaked at 71.49 GB

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | RustScenic 0.5.0 | 31m20s | 2.97 GB | 3 | | Arboreto 0.1.6, sparse Dask | 96m00s | 13.93 GB | 3 | | Arboreto 0.1.6, sparse multiprocessing | 92m12s | 6.52 GB | 3 |
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> three matched seeds. Exact ratios of medians: **3.06× and 78.7%**.
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> Against multiprocessing arboreto, the result is **2.94× faster with 54.5% lower PSS**. Network rankings differ, so this is performance evidence rather than proof of biological equivalence.
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> Matched inputs and hardware; 2,095 selected genes, 256 TFs and 16 CPUs;
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> | Configured paired workflow vs SCENIC+ | 817,740 | **14.4×** | **57.1%** | | Configured RNA workflow vs pySCENIC | 1,306,127 | **3.85×** | **96.5%** |
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> pySCENIC was not rerun and the v0.7.0 runs used different nodes, so the RNA figures are matched-hardware estimates (measured medians 47.1 vs 168.4 minutes).
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

> Intel Xeon Platinum 8568Y+, Python 3.12.5, arboreto 0.1.6 and Dask 2024.4.1.
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/docs/benchmarks/huangfu-atlas-20261026/benchmark-source-record.md)

> Separate full-data preparation took 7m18s and peaked at 71.49 GB.
>
> — [github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5…](https://github.com/Ekin-Kahraman/rustscenic/blob/31d3e318f6f713e71780f611c5fc1de10bc6691b/site_docs/benchmarks.md)

</details>
