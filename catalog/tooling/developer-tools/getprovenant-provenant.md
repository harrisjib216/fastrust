# Provenant (license, copyright and SBOM scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust port of the ScanCode Toolkit engine that scanned 255 of 255 recorded targets faster, with a 19.6x median speedup.

| | |
|---|---|
| **Beats** | ScanCode Toolkit (nexB / AboutCode), whose engine Provenant ports |
| **Claimed result** | 255 of 255 runs faster, 19.6× median and 19.6× geometric-mean speedup; 9.1× median on sub-100-file targets, 37.2× on 10k+ file targets. Example: aosp-mirror/platform_build (1,515 files) 8.68 s vs 155.12 s (17.87× faster). |
| **Workload** | Scan a repository or extracted artifact for copyrights, licenses, URLs, packages and emails with the shared common profile, both scanners on the same target and machine. |
| **Metric** | wall-clock scan time |
| **Hardware** | Apple M5 Pro, 64 GB |
| **OS** | macOS 26.5.1 |
| **Toolchain** | Both scanners with --processes 4; Rust version not stated |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install --locked provenant-cli, or brew install getprovenant/tap/provenant |
| **Links** | [repository](https://github.com/getprovenant/provenant) · [documentation](https://getprovenant.dev) · [benchmark](https://github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c151154dca7b3b7/docs/BENCHMARKS.md) |

## Verdict

Across 255 recorded same-machine runs on real repositories and artifacts, Provenant finished first every time, with a 19.6x median speedup growing from 9.1x on targets under 100 files to 37.2x on 10k+ file targets. The targets were runs in the authors' compare-and-fix loop, not a random sample, and ScanCode's version isn't stated per run.

**Why tier C:** First-party, but each run records the target commit, file count, date, machine and process count, and the xtask harness that runs both scanners with the same flags (-clupe --system-package --strip-root --processes 4) is in the repository.

## Use it when

- License and copyright scanning in CI, where ScanCode's minutes per repository are a bottleneck
- Producing SPDX or CycloneDX SBOMs over large repositories or container images

## Skip it when

- Workflows that need ScanCode's exact output or plugins: the evaluation guide lists differences

## How it is fast

Native Rust code instead of ScanCode's Python: files are scanned in parallel with rayon threads, the license index is built once and cached on disk between runs, and package manifests and lockfiles are parsed natively.

## What it costs

- Output intentionally differs from ScanCode in places (extra package and dependency data, some corrected attributions)
- A newer, smaller project than ScanCode, whose license rule data it relies on

## Problems with the evidence

- All numbers are from the Provenant authors on one Mac
- The 255 targets were benchmarked while fixing Provenant to match or beat ScanCode on each, so they are not a random sample
- The ScanCode version used is not given in the run records

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> Provenant is faster on 255 of 255 recorded runs, with a **19.6× median speedup** and **19.6× geometric-mean speedup** overall; the median gap grows from **9.1×** on sub-100-file targets to **37.2×** on 10k+ file targets.
>
> — [github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c15…](https://github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c151154dca7b3b7/docs/BENCHMARKS.md)

> — **17.87× faster**  - Files: 1,515 - Run context: 2026-06-15 · macOS 26.5.1 · Apple M5 Pro · 64 GB · arm64 · 4 proc - Timing: Provenant `8.68s`; ScanCode `155.12s`
>
> — [github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c15…](https://github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c151154dca7b3b7/docs/BENCHMARKS.md)

> the resulting deltas are reviewed to find where ScanCode currently performs better on that target, Provenant is improved with generic fixes and focused regression coverage, and the comparison is rerun until Provenant reaches parity or a justified better result on that target.
>
> — [github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c15…](https://github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c151154dca7b3b7/docs/BENCHMARKS.md)

> `--profile common`: convenience shorthand for `-clupe --system-package --strip-root --processes 4`.
>
> — [github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c15…](https://github.com/getprovenant/provenant/blob/b29086b5357dde29fc0848351c151154dca7b3b7/xtask/README.md)

</details>
