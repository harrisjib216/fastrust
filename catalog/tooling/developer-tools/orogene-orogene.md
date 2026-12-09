# Orogene (node_modules package manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 (open-source releases up to 0.3.34); later releases under a paid licence` · 🟡 stale

> Rust npm replacement whose own 2023 tables had warm installs 70x faster than npm, but Bun beat it cold; no release since 2023 and the source is now closed.

| | |
|---|---|
| **Beats** | npm install (npm 9, early 2023), with pnpm, Yarn 1 and Bun alongside, installing a Next.js app's dependencies from a lockfile |
| **Claimed result** | Warm cache with lockfile, mean: orogene 417.3 ms, bun 1535.2 ms (3.68x), pnpm 8285.1 ms (19.85x), yarn 20616.7 ms (49.41x), npm 29132.0 ms (69.81x). Cold cache with lockfile: bun 5.203 s, orogene 8.346 s (bun 1.60x faster), pnpm 27.653 s, npm 31.613 s, yarn 72.815 s; orogene 3.8x faster than npm cold (derived from page data). Peak memory, lockfile and warm cache: orogene 38.6 mb, bun 34.5 mb, pnpm 260.1 mb, npm 833.7 mb |
| **Workload** | Installing the dependencies of a Next.js 13.2 app (40 dependencies and 15 dev dependencies, including Prisma, tRPC, UnoCSS and TypeScript ESLint, per the later benchmark script) with --ignore-scripts, using each tool's own lockfile, after deleting node_modules (warm cache) or node_modules and the package cache (cold cache), timed with hyperfine |
| **Metric** | wall time (mean of hyperfine runs) and peak resident memory |
| **Hardware** | Not stated |
| **OS** | Ubuntu under WSL2, ext4 filesystem |
| **Toolchain** | orogene 0.3.x release build (March 2023); npm, pnpm and Yarn 1 through npx and Bun at their early-2023 versions (not recorded) |
| **Measured** | 2023-03-18 |
| **Last commit** | 2026-02-25 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | npx oro, or cargo install orogene (0.3.34, the last open-source release) |
| **Links** | [repository](https://github.com/orogene/orogene) · [documentation](https://orogene.dev/) · [benchmark](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md) |

## Verdict

Orogene's own March 2023 hyperfine tables had it installing a Next.js app's dependencies from a warm cache in 0.42 s against 29.1 s for npm (69.81x), 8.3 s for pnpm and 20.6 s for Yarn, and from a cold cache 3.8x faster than npm. Bun beat it with a cold cache (5.2 s against 8.3 s), Bun was within 4x warm, and the current benchmarks page has the results only as chart images. The runs were on one WSL2 machine with no hardware stated, pnpm and Yarn were launched through npx, nobody else has published a measurement, there has been no release since 0.3.34 in October 2023, and in February 2026 the source was removed for a closed, paid model with no closed release since.

**Why tier C:** First-party. The later benchmark script (hyperfine with one warm-up, the commands and the package.json) is in the repository history, but the numbers in text predate it and the machine is only described as Ubuntu under WSL2 on ext4.

## Use it when

- You have a pinned 0.3.34 workflow already and want its fast warm-cache installs
- Reference only: as evidence that warm installs are dominated by linking work, which Bun, pnpm 12 and aube now do as well

## Skip it when

- Starting a project: no release since October 2023, the source is closed, and maintained Rust and Zig package managers (pnpm 12, aube, Bun) cover the same ground
- Cold installs: Bun was faster in Orogene's own table

## How it is fast

Orogene resolves and fetches packages concurrently with async Rust, keeps a content-addressed cache of extracted packages (cacache), and materializes node_modules from it with reflinks where the filesystem supports them or hard links and copies otherwise, so a warm install is mostly file-system linking with no JavaScript runtime start-up.

## What it costs

- Not a drop-in npm: it installs node_modules but does not cover publishing or every npm command
- Closed source and paid licences for new releases

## Problems with the evidence

- First-party numbers from March 2023 on one WSL2 machine, hardware unstated, tool versions unrecorded
- The current BENCHMARKS.md shows only chart images; the numbers in text are in the March 2023 revision
- pnpm and Yarn were run through npx -p, which adds npx's own start-up to every run, and Yarn was the classic 1.x line
- npm taking 29 s for a warm, lockfile install is unusually slow and may reflect WSL2 filesystem costs; the page itself warns gaps may be much smaller elsewhere
- No independent measurement; no release since 0.3.34 (October 2023); source removed in February 2026

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Even at this early stage, orogene is **very** fast. These benchmarks are all on ubuntu linux running under wsl2, with an ext4 filesystem.
>
> — [github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a…](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md)

> | `orogene` | 417.3 ± 43.3 | 374.6 | 524.8 | 1.00 | | `bun` | 1535.2 ± 72.5 | 1442.3 | 1628.9 | 3.68 ± 0.42 | | `pnpm` | 8285.1 ± 529.0 | 7680.4 | 9169.9 | 19.85 ± 2.42 | | `yarn` | 20616.7 ± 1726.5 | 18928.6 | 24401.5 | 49.41 ± 6.59 | | `npm` | 29132.0 ± 4569.2 | 25113.4 | 38634.2 | 69.81 ± 13.13 |
>
> — [github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a…](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md)

> | `bun` | 5.203 ± 1.926 | 3.555 | 9.616 | 1.00 | | `orogene` | 8.346 ± 0.416 | 7.938 | 9.135 | 1.60 ± 0.60 | | `pnpm` | 27.653 ± 0.467 | 26.915 | 28.294 | 5.31 ± 1.97 | | `npm` | 31.613 ± 0.464 | 30.930 | 32.192 | 6.08 ± 2.25 | | `yarn` | 72.815 ± 1.285 | 71.275 | 74.932 | 13.99 ± 5.19 |
>
> — [github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a…](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md)

> | `orogene` | 266.8 mb | 155.2 mb | 38.6 mb | 35.5 mb | | `bun` | 2,708.7 mb | 792.1 mb | 34.5 mb | 25.8 mb | | `pnpm` | 950.9 mb | 638.4 mb | 260.1 mb | 168.7 mb | | `npm` | 1,048.9 mb | 448.2 mb | 833.7 mb | 121.7 mb |
>
> — [github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a…](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md)

> example, the gaps might be much smaller on Windows or (sometimes) macOS.
>
> — [github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a…](https://github.com/orogene/orogene/blob/4eaf476c13d31ad530a51ef173ede83bc3a510b3/BENCHMARKS.md)

> !
>
> — [github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6…](https://github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6c0bdf/BENCHMARKS.md)

> Orogene has shifted to a closed source development model with paid licenses to make the project more sustainable and help support its developers.
>
> — [github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6…](https://github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6c0bdf/README.md)

> ## 0.3.34 (2023-10-09)
>
> — [github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6…](https://github.com/orogene/orogene/blob/7793618494db676bcfd3364b85fb21452a6c0bdf/CHANGELOG.md)

> "npx -p pnpm pnpm install --ignore-scripts --store-dir pm-cache",                 "npx -p yarn yarn --ignore-scripts --cache-folder pm-cache",
>
> — [github.com/orogene/orogene/blob/bc49c65edbb334d53698b9fa307c01c6c6f…](https://github.com/orogene/orogene/blob/bc49c65edbb334d53698b9fa307c01c6c6f65379/examples/render-benchmarks.rs)

> "next": "13.2.3",
>
> — [github.com/orogene/orogene/blob/bc49c65edbb334d53698b9fa307c01c6c6f…](https://github.com/orogene/orogene/blob/bc49c65edbb334d53698b9fa307c01c6c6f65379/examples/render-benchmarks.rs)

</details>
