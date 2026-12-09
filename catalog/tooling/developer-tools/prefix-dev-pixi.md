# Pixi (conda package and environment manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust conda package manager with lockfiles; prefix.dev says 10x faster than conda, independent runs found 1.4x-2.2x against conda with libmamba and 6.7x against mamba once.

| | |
|---|---|
| **Beats** | conda (with the libmamba solver, its default from 23.10 until 26.10) and mamba/micromamba, for creating an environment from conda-forge and bioconda packages |
| **Claimed result** | prefix.dev: 10x faster than conda; about 3x faster than micromamba and over 10x faster than conda resolving and installing an environment from scratch (M2 MacBook Pro); elsewhere up to 4x faster than micromamba. Pixi paper: 3× speedup compared to micromamba and 10× improvement over conda. Independent hyperfine run (conda from miniforge v24.7.1-2 with libmamba): all seven packages 186.445 s vs 411.287 s, 2.21 ± 0.07 times faster; single packages from 1.43 ± 0.02 (bcftools, 38.168 s vs 54.631 s) to 2.00 ± 0.07 (pangolin) times faster. Oxford BMRC head node, scanpy environment: mamba 1 min 39 s vs Pixi 14.9 s, ×6.7 faster |
| **Workload** | Creating an environment with packages from conda-forge and bioconda: seven popular bioinformatics tools together and one at a time (pixi add, install and remove against conda create and rm -rf, 4 runs after 1 warm-up, so package caches are warm), and a scanpy/anndata environment timed once |
| **Metric** | wall time |
| **Hardware** | prefix.dev: M2 MacBook Pro. Independent runs: not stated (an Oxford BMRC cluster head node for the scanpy timing) |
| **Toolchain** | conda from miniforge v24.7.1-2 with the libmamba solver; Pixi version not stated (a release from about October 2024); current Pixi 0.86.0 |
| **Measured** | 2024-10-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64 |
| **Install** | curl -fsSL https://pixi.sh/install.sh \| sh (or the PowerShell installer on Windows) |
| **Links** | [repository](https://github.com/prefix-dev/pixi) · [documentation](https://pixi.sh/) · [benchmark](https://ubinfie.github.io/2024/10/03/pixi-basics.html) |

## Verdict

prefix.dev says Pixi is 10x faster than conda and about 3x faster than micromamba when resolving and installing an environment from scratch, from an unpublished benchmark on an M2 MacBook Pro (March 2024); the 2025 Pixi paper, co-written by prefix.dev, repeats 3x and 10x with the figures only in a chart. An independent hyperfine run in October 2024 against conda 24.7.1 with the libmamba solver found Pixi 1.43x to 2.21x faster on seven bioinformatics packages, and an Oxford cluster's single timing found 6.7x against mamba. Pixi is faster, but the 10x is not reproduced, and since conda 26.10 conda's default solver is rattler's, the one Pixi uses.

**Why tier B:** The October 2024 run is independent of prefix.dev, publishes its hyperfine script and the conda version, but not the Pixi version or the machine. prefix.dev's own 3x and 10x come with only the machine stated.

## Use it when

- You create conda environments often (CI, per-project environments, clusters) and want lockfiles as well as speed
- Mixed conda and PyPI dependencies, which Pixi resolves together through uv

## Skip it when

- You rely on conda's shared named environments and activation workflow, which Pixi replaces with per-project environments
- You expect the 10x: independent runs against current conda found about 1.4x to 2.2x, and conda 26.10 now uses rattler's solver too

## How it is fast

Pixi is a single native binary built on the rattler crates: it downloads repodata and packages concurrently with async Rust, solves with resolvo (a CDCL SAT solver ported from libsolv and generalised), fetches only the repodata shards it needs from sharded channels, and links packages from a shared cache into each project environment. conda is a Python program whose solve, download and link steps run with more interpreter overhead and less concurrency.

## What it costs

- A different workflow from conda: per-project manifests and lockfiles instead of global named environments
- Each project gets its own environment directory (packages are linked from a shared cache, but the environments still take space)

## Problems with the evidence

- prefix.dev's 3x and 10x come from an unpublished benchmark in March 2024 with only the machine stated; the Pixi paper's Figure S1 shows them only as a chart, and prefix.dev staff are co-authors
- The independent hyperfine run includes pixi remove on one side and rm -rf on the other, with warm package caches on both, so it measures more than solving
- The Oxford timing is a single run with different package lists and channels for the two tools (mamba also had bioconda and anndata)
- The baseline has moved: conda adopted libmamba in 23.10 and rattler's resolvo solver (conda-rattler-solver) as its default in 26.10, so conda's solver is now Pixi's
- No independent measurement uses a current Pixi release

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> a package manager that’s 10x faster than conda
>
> — [prefix.dev/blog/pixi_a_fast_conda_alternative](https://prefix.dev/blog/pixi_a_fast_conda_alternative)

> Pixi is written in Rust, is up to 4x faster than micromamba, and natively supports lockfiles and cross-platform tasks.
>
> — [prefix.dev/blog/pixi_a_fast_conda_alternative](https://prefix.dev/blog/pixi_a_fast_conda_alternative)

> Our benchmarks show that pixi is about 3x faster than micromamba and over 10x faster than conda when resolving and installing an environment from scratch (on a M2 MacBook Pro).
>
> — [prefix.dev/blog/pixi_a_fast_conda_alternative](https://prefix.dev/blog/pixi_a_fast_conda_alternative)

> Written on March 1, 2024
>
> — [prefix.dev/blog/pixi_a_fast_conda_alternative](https://prefix.dev/blog/pixi_a_fast_conda_alternative)

> achieving 3× speedup compared to micromamba and 10× improvement over conda for typical scientific workloads
>
> — [arxiv.org/html/2511.04827v1](https://arxiv.org/html/2511.04827v1)

> Supplementary Figure S1 : Package manager performance comparison across different environments.
>
> — [arxiv.org/html/2511.04827v1](https://arxiv.org/html/2511.04827v1)

> Tobias Fischer 1 ∗ , Wolf Vollprecht 2 , Bas Zalmstra 2 , Ruben Arts 2 , Tim de Jager 2
>
> — [arxiv.org/html/2511.04827v1](https://arxiv.org/html/2511.04827v1)

> For Conda, I used miniforge v24.7.1-2 which uses the libmamba solver.
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Essentially, for conda it runs conda create followed by rm -rf to delete the environment. For pixi, it runs pixi add , pixi install , and then pixi remove .
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Time (mean ± σ): 186.445 s ± 4.742 s
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Time (mean ± σ): 411.287 s ± 6.462 s
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> 2.21 ± 0.07 times faster than 'conda create -y -p condaenv fastqc bcftools samtools vadr ska pangolin ivar && rm -rf condaenv'
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Time (mean ± σ): 38.168 s ± 0.514 s
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Time (mean ± σ): 54.631 s ± 0.446 s
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> 1.43 ± 0.02 times faster than 'conda create -y -p condaenv bcftools && rm -rf condaenv'
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> 2.00 ± 0.07 times faster than 'conda create -y -p condaenv pangolin && rm -rf condaenv'
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> RUNS = 4
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Published 2024 Oct 10 13:22
>
> — [ubinfie.github.io/2024/10/03/pixi-basics.html](https://ubinfie.github.io/2024/10/03/pixi-basics.html)

> Speed. Benchmarked on a BMRC head node, creating a scanpy + anndata environment:
>
> — [kir-rescomp.github.io/kir-researchcomp-hub/software/application_spe…](https://kir-rescomp.github.io/kir-researchcomp-hub/software/application_specific_notes/pixi/)

> mamba mamba create -n bench_env -c conda-forge -c bioconda scanpy anndata -y 1 min 39 s Pixi pixi add scanpy scipy 14.9 s
>
> — [kir-rescomp.github.io/kir-researchcomp-hub/software/application_spe…](https://kir-rescomp.github.io/kir-researchcomp-hub/software/application_specific_notes/pixi/)

> Pixi resolved and installed the same packages ×6.7 faster than mamba
>
> — [kir-rescomp.github.io/kir-researchcomp-hub/software/application_spe…](https://kir-rescomp.github.io/kir-researchcomp-hub/software/application_specific_notes/pixi/)

> Starting with conda 26.10 , conda-rattler-solver replaces conda-libmamba-solver as conda’s default solver , delivering faster dependency resolution, especially for medium and large environments.
>
> — [docs.conda.io/projects/conda/en/latest/new-features.html](https://docs.conda.io/projects/conda/en/latest/new-features.html)

</details>
