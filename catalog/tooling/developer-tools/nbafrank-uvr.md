# uvr (R package and project manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A uv-style R package manager in Rust; installs are much faster than install.packages but only slightly faster than renv with its cache.

| | |
|---|---|
| **Beats** | R's install.packages and renv |
| **Claimed result** | tidyverse (100 packages): uvr sync 0.57s vs renv 0.81s vs install.packages 14.92s; jsonlite: 0.52s vs 0.56s vs 2.95s |
| **Workload** | Installing jsonlite, ggplot2 or tidyverse into an empty library from P3M binaries with warm index caches |
| **Metric** | Median install wall time of 5 runs |
| **Hardware** | Apple Silicon (arm64) |
| **OS** | macOS |
| **Toolchain** | R 4.6.0, uvr 0.4.6 |
| **Last commit** | 2026-12-02 |
| **Platforms** | macOS, Linux, Windows |
| **Install** | curl install script from the repository (install.sh / install.ps1) |
| **Links** | [repository](https://github.com/nbafrank/uvr) · [documentation](https://nbafrank.github.io/uvr/) · [benchmark](https://github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c144c/README.md) |

## Verdict

Installing tidyverse takes 0.57 s with uvr sync vs 14.92 s with install.packages, but only 0.81 s with renv using its global cache, so against the usual reproducibility tool the gain is 1.1-1.4x (derived). uvr resolves dependencies ahead of time with uvr lock and only the install is timed, while the other tools resolve inline.

**Why tier A:** Benchmark script and a Dockerfile pinning R, Rust toolchain and the CRAN snapshot are public; the README run names the machine class, R and uvr versions; first-party.

## Use it when

- You want lockfile-based, reproducible R environments that also pin the R version

## Skip it when

- You already use renv with a warm cache and install speed is your only concern

## How it is fast

Pre-resolved lockfiles, parallel downloads of P3M binaries and a global package cache, with no R process in the install path.

## What it costs

- A separate tool outside R's own package management

## Problems with the evidence

- Resolution (uvr lock) is excluded from uvr's time but included for the other tools
- Warm caches; pak not measured in this run

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Install wall time (empty library, index caches warm). All tools use P3M as CRAN mirror. Median of 5 runs on Apple Silicon (arm64), R 4.6.0, uvr 0.4.6.
>
> — [github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c14…](https://github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c144c/README.md)

> | jsonlite  | 1        | **0.52s**  | 0.56s  | 2.95s              |
>
> — [github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c14…](https://github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c144c/README.md)

> | tidyverse | 100      | **0.57s**  | 0.81s  | 14.92s             |
>
> — [github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c14…](https://github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c144c/README.md)

> uvr pre-resolves dependencies into a lockfile (`uvr lock`); only `uvr sync` (install) is timed. The other tools resolve dependencies inline.
>
> — [github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c14…](https://github.com/nbafrank/uvr/blob/26b3972e2e7f01b77a7c186d41fb2a3fda7c144c/README.md)

</details>
