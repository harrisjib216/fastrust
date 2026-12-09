# utoo (package manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Ant Group's Rust npm-compatible package manager; fastest of utoo, Bun, pnpm 10/12 and aube in its own harness, by a wide margin only on warm installs.

| | |
|---|---|
| **Beats** | Bun 1.4.0, pnpm 10.34.5 and pnpm 12.0.0 (itself rewritten in Rust), plus aube 1.29.1, installing the ant-design project |
| **Claimed result** | ant-design install, utoo vs Bun vs pnpm 10 vs pnpm 12 vs aube. Linux (ubuntu-latest): full cold 7.87s vs 9.62s vs 29.56s vs 10.14s vs 16.13s; lock-only cold 9.66s vs 10.40s vs 18.32s vs 10.58s; warm 2.35s vs 3.65s vs 6.14s vs 3.39s. macOS (macos-latest): full cold 20.46s vs 23.42s vs 57.19s vs 30.32s vs 51.44s; warm 4.76s vs 6.43s vs 24.69s vs 21.89s. npmmirror from a China host, warm: 1.22s vs pnpm 12's 2.60s |
| **Workload** | Install the ant-design project's dependencies in three states: p0 full cold (no lockfile, caches or node_modules), p3 lockfile only, p4 warm package store with node_modules removed; network traffic recorded to reject accidentally cold warm cells |
| **Metric** | wall time (s); p4 is the mean and spread over 5 interleaved rounds, p0 and p3 one round each (3 rounds on the npmmirror host) |
| **Hardware** | GitHub Actions ubuntu-latest and macos-latest (Apple Silicon) runners; a Linux x86_64 host in China with 96 logical CPUs and 16 GiB RAM for the npmmirror run |
| **OS** | Ubuntu (GitHub-hosted runner), macOS, Linux |
| **Toolchain** | utoo built from 2204fd0f4; Bun 1.4.0, pnpm 10.34.5, pnpm 12.0.0, aube 1.29.1 (Bun 1.3.14 and Node.js 22.18.0 on the npmmirror host) |
| **Measured** | 2026-08-27 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS and Linux (Homebrew), cross-platform via npm, or built from source with Cargo |
| **Install** | npm install -g utoo, brew install utooland/tap/utoo, or cargo install utoo-pm |
| **Links** | [repository](https://github.com/utooland/utoo) · [documentation](https://utoo.land/en/docs/utoo/performance) · [benchmark](https://utoo.land/en/docs/utoo/performance) |

## Verdict

In the project's own harness utoo is fastest in every install state on Linux and macOS. The clearest signal is warm installs (5 interleaved rounds): 2.35s against 3.39s for pnpm 12 and 3.65s for Bun on Linux, and 1.22s against pnpm 12's 2.60s on a China host using npmmirror. Cold-install leads over Bun and pnpm 12 are small (7.87s vs 9.62s and 10.14s), and the page itself says to treat those single-round cells as directional only.

**Why tier C:** First-party harness (bench/pm-bench.sh) with versions, harness commit, project and sampling stated; GitHub-hosted runners and one measured round for the cold states.

## Use it when

- Warm installs in CI or locally where the package store is cached
- Large frontend monorepos in the Ant Design and umi ecosystem

## Skip it when

- You need the maturity and ecosystem support of pnpm, npm or Bun
- Cold installs are your bottleneck: the lead over Bun and pnpm 12 there is small and measured once

## How it is fast

Native Rust resolver and installer that downloads, extracts and links packages in parallel from a global package store, so warm installs only rebuild node_modules from local data.

## What it costs

- Smaller user base than pnpm, npm or Bun
- npm-compatible, but lockfile and workspace behaviour differ from pnpm's

## Problems with the evidence

- Harness and project chosen by the utoo authors; one project only
- p0 and p3 are single measured rounds on shared CI runners; the page calls them directional smoke evidence
- aube's p3 and p4 cells were rejected because its lockfile was not produced

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Project: ant-design
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> Versions: utoo built from 2204fd0f4, Bun 1.4.0, pnpm 10.34.5, pnpm 12.0.0, aube 1.29.1
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> Sampling: one measured round for p0 / p3; 5 interleaved rounds for p4. Treat p0 / p3 as directional smoke evidence only.
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> Linux (ubuntu-latest)
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> 7.87s 9.62s 29.56s 10.14s 16.13s
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> 9.66s 10.40s 18.32s 10.58s
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> 2.35s ± 0.04s 3.65s ± 0.34s 6.14s ± 0.07s 3.39s ± 0.24s
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> macOS (macos-latest, Apple Silicon)
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> 20.46s 23.42s 57.19s 30.32s 51.44s
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> 4.76s ± 0.20s 6.43s ± 0.42s 24.69s ± 3.67s 21.89s ± 2.63s
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> In this smoke run, utoo was fastest in all three user-visible install states on both Linux and macOS.
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> p4: utoo takes 1.22s versus pnpm 12’s 2.60s. Both have low variance, making this the run’s strongest signal.
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> Last updated on August 27, 2026
>
> — [utoo.land/en/docs/utoo/performance](https://utoo.land/en/docs/utoo/performance)

> High-performance Rust package manager (Fast, Parallel, `npm` compatible).
>
> — [github.com/utooland/utoo/blob/6fbf65c362713931b02032f001eeecfa4d0e7…](https://github.com/utooland/utoo/blob/6fbf65c362713931b02032f001eeecfa4d0e7942/README.md)

</details>
