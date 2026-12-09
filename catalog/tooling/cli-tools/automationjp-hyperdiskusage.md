# HyperDU (parallel disk usage analyzer, CLI, GUI and MCP server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Parallel du in Rust: up to 3.25x GNU du on wide or deep million-file trees on Linux, 1.19x on a flat directory.

| | |
|---|---|
| **Beats** | GNU du (coreutils) on Linux and, through MSYS, on Windows; dua-cli as a parallel Rust alternative |
| **Claimed result** | Linux, 1,000,000 files, du / HyperDU: flat 2763.52 ms vs 2327.49 ms (1.187×), wide 2428.80 ms vs 745.96 ms (3.256×), deep 2434.28 ms vs 764.67 ms (3.183×); headline up to 3.25×. Windows 10K diagnostic vs MSYS du: 21.35×, 25.94×, 25.89×. Windows vs dua-cli: 1.08× (deep) to 2.77× (wide), Cargo registry 554.61 ms vs 478.55 ms (1.16×) |
| **Workload** | Walking directory trees and reporting per-directory usage: Linux 1,000,000 256-byte files arranged flat, wide and deep with every directory row printed; Windows 10,000-file diagnostics and five 28K-108K-file datasets including a Cargo registry and node_modules |
| **Metric** | wall time including process start and output (median of 8 alternating runs on Linux; 2 or 12 on Windows) |
| **Hardware** | Linux: AMD EPYC 9V74, 4 vCPU, 15.6 GiB RAM (GitHub-hosted runner). Windows: Ryzen 9 3900X, 128 GiB RAM, NVMe |
| **OS** | Ubuntu 24.04 (ext4); Windows 11 (NTFS) |
| **Toolchain** | HyperDU at source commit 2645689515ab2e608a78b7492637e55179e4739a; hyperdu --compat gnu-strict --block-size 1 --one-file-system against du -x --block-size=1; GNU du 8.32 from Git for Windows on Windows |
| **Measured** | 2026-09-09 |
| **Last commit** | 2026-10-01 |
| **Platforms** | Windows x86_64, Linux x86_64 and aarch64 |
| **Install** | cargo install hyperdu --locked --version 0.5.0-beta.7, a GitHub release binary, or the project's Scoop bucket |
| **Links** | [repository](https://github.com/automationjp/HyperDiskUsage) · [documentation](https://hyperdu.automation.jp/) · [benchmark](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md) |

## Verdict

The headline is stated with its limits and the data supports it: on a GitHub-hosted Linux runner with a million files per tree, HyperDU beat GNU du 3.256x on a wide tree and 3.183x on a deep one, but only 1.187x on a flat directory, all with byte-for-byte matching output. The Windows 21-26x figures against MSYS du are labelled a 10K-file diagnostic and not extrapolated. Against dua-cli, the parallel Rust tool, it is 1.08-2.77x faster outside the unrepresentative flat case.

**Why tier A:** First-party, but the Linux run is a public GitHub Actions workflow at a stated source commit with all raw samples published, the hardware and commands are given, output is checked against an independent oracle and against du, and the README fences each figure to its conditions.

## Use it when

- Sizing large trees with many subdirectories (source checkouts, node_modules, package caches) where du is single-threaded
- On Windows, where MSYS du is very slow and a native tool avoids POSIX emulation
- You want the same scan as JSON for scripts or an AI agent through its MCP server

## Skip it when

- Trees are mostly one flat directory, where the gain was 1.19x
- Cold caches, HDDs or network storage: none of these were measured, as the README warns
- You need a stable interface; it is a beta whose CLI and output formats may change

## How it is fast

It walks directories in parallel and uses each OS's bulk metadata calls rather than a stat per file, so trees with many sibling directories fan out across cores. A single flat directory gives it little to parallelise, which is why that row is close to du.

## What it costs

- More threads and memory than a single-threaded du for the same answer

## Problems with the evidence

- Measured at an earlier source commit than the published package
- Warm cache only on every run
- Windows dua-cli comparisons were taken with unrelated jobs using 60-90% of the CPU

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> GitHub-hosted Ubuntu 24.04 / ext4, AMD EPYC 9V74 (4 vCPU, 15.6 GiB RAM), 1,000,000 regular 256-byte files per shape. Warm cache, allocated bytes, medians of eight alternating runs per tool.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | flat | 2327.49 ms | 2763.52 ms | 1.187× | | wide | 745.96 ms | 2428.80 ms | 3.256× | | deep | 764.67 ms | 2434.28 ms | 3.183× |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> “Up to 3.25× faster” is the headline for this Linux measurement, not a claim about cold caches, other filesystems, HDDs, or network storage.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | flat | 32.98 ms | 704.17 ms | 21.35× | | wide | 27.46 ms | 712.33 ms | 25.94× | | deep | 32.32 ms | 836.73 ms | 25.89× |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | 10K diagnostic, median of two runs per tool | HyperDU | GNU `du` (MSYS) | du / HyperDU |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> Do not extrapolate these diagnostic ratios to 1M files or Windows generally.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> Windows 11 / NTFS / NVMe, Ryzen 9 3900X (12 cores / 24 threads, 128 GiB RAM), warm cache and logical bytes.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> GNU `du` 8.32 (Git for Windows / MSYS)
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | Deep directory tree (synthetic) | 100,000 | 179.68 ms | 194.62 ms | 1.08× |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | Wide directory tree (synthetic) | 99,856 | 67.57 ms | 187.37 ms | 2.77× |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> | Cargo registry (real files) | 107,953 | 478.55 ms | 554.61 ms | 1.16× |
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> Unrelated jobs held the CPU at roughly 60-90% busy during measurement, so absolute times are inflated.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> The measured source is `2645689515ab2e608a78b7492637e55179e4739a`, separate from the published package version.
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/README.en.md)

> hyperdu --compat gnu-strict --block-size 1 --one-file-system ROOT du -x --block-size=1 ROOT
>
> — [github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de6…](https://github.com/automationjp/HyperDiskUsage/blob/cf30ca64d0dd55415054de67fc8dc394e4886b4c/docs/benchmarks.md)

</details>
