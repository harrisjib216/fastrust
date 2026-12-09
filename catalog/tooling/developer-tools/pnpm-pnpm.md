# pnpm 12 (pnpm rewritten in Rust, developed as pacquet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (pnpm 12); TypeScript on Node.js up to pnpm 11` · `MIT` · 🟢 active

> pnpm reimplemented in Rust: in pnpm's public benchmark 1.3x-1.7x faster than pnpm 11 on cold installs, 3x-4x with a warm cache and ~30x on no-op reinstalls.

| | |
|---|---|
| **Beats** | pnpm 11 (the TypeScript implementation running on Node.js), and npm 12 as the default Node.js package manager |
| **Claimed result** | pnpm README: Up to 2x faster than the alternatives. pnpm benchmark, alotta-files fixture (npm 12.2.3, pnpm 11.29.0, pnpm 12.28.0, ms): clean first install 43131, 6593, 4129; with lockfile 10178, 4352, 3094; warm cache and lockfile 4448, 1703, 386; repeat install with nothing changed 588, 469, 15; updated dependencies 2784, 2733, 794. alotta-packages: first install 96448, 21284, 12531; warm cache and lockfile 12636, 3168, 950; repeat install 1449, 475, 17. Vercel (pnpm 12.0.0 vs 10.28.0, 1,670 packages): median install-time reductions of 64.4% to 90.5% across six scenarios; warm install from 1.476 s to 142 ms; fully cold with scripts from 9.850 s to 3.472 s; Corepack download 47.3 MB vs 17.5 MB. pnpm 12 vs pnpm 11: 1.6x clean, 4.4x warm cache, 31x repeat install; vs npm: 10.4x clean (derived from page data) |
| **Workload** | Installing two real fixtures, alotta-files (a wide graph of about 1.3k small packages) and alotta-packages (fourteen toolchains such as Angular, Nest, Vite, webpack and Storybook, about 1 GB), from a local pnpr registry reached through a proxy emulating 50 ms round trips and 200 Mbit/s, in nine cache, lockfile and node_modules states; the published figure is the fastest recorded sample. Vercel: six install scenarios in a 21-project Turborepo workspace, medians of 20 runs per version on one Linux machine. |
| **Metric** | wall time (ms, lower is better; minimum of samples for pnpm's benchmark, medians for Vercel's) |
| **Hardware** | GitHub Actions ubuntu-latest runner (pnpm benchmark); one Linux machine, unspecified (Vercel) |
| **OS** | Ubuntu (GitHub-hosted runner); Linux (Vercel) |
| **Toolchain** | Node.js v24.23.0; npm 12.2.3, pnpm 11.29.0, pnpm 12.28.0 (pnpm benchmark measured 2026-12-08); pnpm 12.0.0 against 10.28.0 (Vercel) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64, as native binaries |
| **Install** | pnpm self-update latest-12, npm install -g pnpm@latest-12, or the standalone install script (no Node.js needed) |
| **Links** | [repository](https://github.com/pnpm/pnpm) · [documentation](https://pnpm.io/) · [benchmark](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json) |

## Verdict

pnpm 12, released in August 2026, is the same package manager reimplemented in Rust, with the same commands, lockfile and node_modules layout, which makes pnpm 11 a like-for-like baseline. pnpm's public benchmark (December 2026, GitHub Actions, emulated 50 ms and 200 Mbit/s link) has pnpm 12.28.0 faster than pnpm 11.29.0 in every reported scenario: 1.3x to 1.7x for cold and lockfile installs, which are bound by the network, 3.3x to 4.4x for reinstalling with a warm cache, and about 30x when nothing has changed (15 ms against 469 ms). Against npm 12.2.3 it is 10.4x faster on a clean install of the file-heavy fixture. Vercel's own measurement on a 1,670-package workspace found install times 64.4% to 90.5% lower than pnpm 10.28. The README's 'up to 2x faster than the alternatives' now understates it.

**Why tier A:** The benchmark harness, fixtures and raw results are public, the tool versions, Node.js version and network shaping are recorded, and the runs are on GitHub's ubuntu-latest runners. It is pnpm's own benchmark; Vercel's figures are independent but reach us through press coverage of a pull request.

## Use it when

- You already use pnpm: the commands, lockfile and node_modules layout are unchanged, and repeat and warm-cache installs get several times faster
- CI and local loops that run install often with a warm store, where start-up and no-op checks dominate

## Skip it when

- Cold installs on a slow network are your bottleneck: those gained only 1.3x to 1.7x over pnpm 11
- Uncached CI jobs that fetch pnpm through Corepack every time: the native download is larger (47.3 MB against 17.5 MB), and Vercel saw uncached start-up get slower

## How it is fast

pnpm 12 is a native binary, so each command skips Node.js start-up and module loading, which dominated short commands such as a reinstall that finds nothing to do. Fetching, unpacking and linking run on native threads instead of one JavaScript event loop, and the lockfile and store are read without the JavaScript object overhead. Cold installs gain less because they are bound by downloads. Some of the gains also come from changes shipped with 12 (deterministic peer resolution, hardlink-first imports on Linux) rather than from the language.

## What it costs

- Larger per-platform native download than the JavaScript package
- A new implementation: behaviour is meant to match pnpm 11, but the compatibility guide lists differences (for example --resolution-only removed)

## Problems with the evidence

- pnpm's benchmark is first-party and reports the fastest sample per scenario, not a median
- Not all of the gain is the rewrite: pnpm 12 also changed peer resolution for cyclic graphs and the Linux import order, and the release post credits 2-3x faster peer resolution in cycle-heavy workspaces to the former
- The benchmark's registry is local behind an emulated 50 ms, 200 Mbit/s link; installs from the public registry over other networks will differ
- Vercel's numbers compare against pnpm 10.28, not 11, and are known from press coverage (InfoQ, OpenReplay) of a Turborepo pull request that could not be fetched here
- pnpm's public page no longer shows Bun or Yarn; its raw results still record them, with Bun faster than pnpm 12 in some warm-cache scenarios

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> * **Fast.** Up to 2x faster than the alternatives (see [benchmark](#benchmark)).
>
> — [github.com/pnpm/pnpm/blob/d9056a2577aad6b2a3099b3dc1246dc6da10042a/…](https://github.com/pnpm/pnpm/blob/d9056a2577aad6b2a3099b3dc1246dc6da10042a/README.md)

> The [pnpm](https://pnpm.io) CLI is implemented in Rust. `pacquet` is its in-repository package name; the published CLI and executable are named `pnpm`.
>
> — [github.com/pnpm/pnpm/blob/d9056a2577aad6b2a3099b3dc1246dc6da10042a/…](https://github.com/pnpm/pnpm/blob/d9056a2577aad6b2a3099b3dc1246dc6da10042a/pnpm/README.md)

> pnpm 12 is stable. It is a rewrite of pnpm in Rust.
>
> — [pnpm.io/blog/releases/12.0](https://pnpm.io/blog/releases/12.0)

> Large workspaces with many cycles also resolve peers 2–3× faster and use about 25% less memory, and their lockfiles shrink.
>
> — [pnpm.io/blog/releases/12.0](https://pnpm.io/blog/releases/12.0)

> "measuredAt": "2026-12-08T13:01:51.677Z", "node": "v24.23.0", "pnpr": "0.1.0-alpha.22", "network": { "roundTripMs": 50, "bandwidthMbps": 200 }, "fixtures": [ { "name": "alotta-files", "packageManagers": { "npm": { "version": "12.2.3", "results": { "firstInstall": 43131, "withWarmModules": 895, "withLockfile": 10178, "withWarmCacheAndModules": 903, "withWarmCache": 7266, "withWarmCacheAndLockfile":…
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> "name": "alotta-packages", "packageManagers": { "npm": { "version": "12.2.3", "results": { "firstInstall": 96448, "withWarmModules": 6184, "withLockfile": 27094, "withWarmCacheAndModules": 6397, "withWarmCache": 23552, "withWarmCacheAndLockfile": 12636, "withWarmModulesAndLockfile": 1442, "repeatInstall": 1449, "updatedDependencies": 11736 } }, "pnpm11": { "version": "11.29.0", "results": { "first…
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> "bun": { "version": "1.4.5", "results": { "firstInstall": 4026, "withWarmModules": 3882, "withLockfile": 2942, "withWarmCacheAndModules": 1610, "withWarmCache": 177, "withWarmCacheAndLockfile": 165,
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> The published number for a tool at a version is the minimum of the samples recorded for it
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/README.md)

> runs-on: ubuntu-latest
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/.github/workflows/benchmark.yml)

> 21-project Turborepo workspace, containing 1,670 packages, recorded median install-time reductions of 64.4% to 90.5% across six scenarios.
>
> — [infoq.com/news/2026/09/pnpm-12-rust/](https://www.infoq.com/news/2026/09/pnpm-12-rust/)

> With node_modules already present, a warm store and scripts turned off, installs fell from 1.476 s to 142 ms. A fully cold install with lifecycle scripts enabled went from 9.850 s to 3.472 s. Each median comes from 20 runs per version on one Linux machine, in a 21-project Turborepo workspace.
>
> — [blog.openreplay.com/pnpm-rust-rewrite/](https://blog.openreplay.com/pnpm-rust-rewrite/)

> Vercel put the pnpm 12 Corepack download at 47.3 MB, up from 17.5 MB for pnpm 10.28.0
>
> — [blog.openreplay.com/pnpm-rust-rewrite/](https://blog.openreplay.com/pnpm-rust-rewrite/)

</details>
