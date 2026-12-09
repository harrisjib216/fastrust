# fastatomstruct (structural analysis of atomic simulations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with Python bindings (PyO3), optional MPI` · `GPL-3.0-or-later` · 🟢 active

> Rust atomic-structure analysis library for Python; about 20x faster than MDAnalysis for an RDF, but using 36 cores against MDAnalysis's single-threaded code.

| | |
|---|---|
| **Beats** | MDAnalysis (Python) radial distribution function; also pymatgen and ASE built-ins |
| **Claimed result** | RDF of a 108,000-atom copper crystal: approximately 20 times faster than MDAnalysis on 36 cores (two Xeon Gold 6140), short of the ideal 36x; coordination numbers for half a million atoms in approximately 0.3 seconds on 96 cores |
| **Workload** | Radial distribution function of a 108,000-atom copper crystal, fastatomstruct (parallel) vs MDAnalysis; separately, coordination numbers and scaling tests on a 96-core EPYC. |
| **Metric** | time |
| **Hardware** | Two Intel Xeon Gold 6140 (36 cores) for the MDAnalysis comparison; AMD EPYC Genoa 9654 (96 cores) for scaling |
| **Measured** | 2025-06 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS (Python wheels) |
| **Install** | pip install fastatomstruct |
| **Links** | [repository](https://zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct) · [benchmark](https://zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/5782080317d2746548aa9f7752abca3edec3a87c/paper.md) |

## Verdict

The JOSS paper's only head-to-head is a radial distribution function on a 108,000-atom copper crystal: fastatomstruct is about 20x faster than MDAnalysis using 36 cores. The paper attributes the speedup mainly to parallelising the distance calculations and notes it falls short of an ideal 36x. MDAnalysis's RDF is serial, so per core fastatomstruct is roughly on par with, or slower than, MDAnalysis on this task (36 cores for 20x). The claim is real for users with many cores, but it is a parallel-versus-serial comparison rather than a faster algorithm.

**Why tier C:** First-party paper statement and figure; CPUs named, but no software versions, MDAnalysis settings or thread counts for the baseline, and no published benchmark script for the comparison.

## Use it when

- You analyse large ASE-readable trajectories (RDFs, coordination numbers, bond-order correlations, scattering functions) on many-core machines

## Skip it when

- Single-core or small-system analysis, where the 20x does not apply
- You need MDAnalysis's broader topology and selection features

## How it is fast

Rayon thread parallelism (plus optional MPI across trajectory images) over distance calculations, with spatial-hashing cell lists that make neighbour finding O(N) instead of all-pairs.

## What it costs

- GPL-3.0 licence
- Narrower feature set than MDAnalysis

## Problems with the evidence

- Speedup is from 36-core parallelism versus a serial baseline
- Single comparison (RDF) against one library; no versions stated
- First-party benchmark

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> The calculations yield equivalent results, but `fastatomstruct` is approximately $20$ times faster due to its parallelized implementation.
>
> — [zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/578208031…](https://zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/5782080317d2746548aa9f7752abca3edec3a87c/paper.md)

> The RDF was calculated for a copper crystal with $108,000$ atoms. Calculations were performed on two Intel Xeon Gold 6140 processors with a total of $36$ cores and threads. The speedup is mainly due to the parallelization of distance calculations. Note that we do not observe an ideal $36\times$ speedup
>
> — [zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/578208031…](https://zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/5782080317d2746548aa9f7752abca3edec3a87c/paper.md)

> computing the coordination numbers of a bulk structure containing half a million atoms can be completed in approximately $0.3$ seconds on $96$ cores
>
> — [zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/578208031…](https://zivgitlab.uni-muenster.de/ag-salinga/fastatomstruct/-/raw/5782080317d2746548aa9f7752abca3edec3a87c/paper.md)

</details>
