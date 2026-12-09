# yarn-why

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Native reimplementation of `yarn why` that reads yarn.lock directly; 4.9 ms vs 416 ms for Yarn 1 and 6.0 ms vs 295 ms for Yarn 4 on one lockfile.

| | |
|---|---|
| **Beats** | yarn why, the command built into Yarn (1.22.22 classic and 4.1.0 Berry) on Node.js 21.7.1 |
| **Claimed result** | yarn.lock v1: yarn-why lodash 4.9 ms ± 0.6 ms vs yarn why (yarn 1.22.22) 416.0 ms ± 76.7 ms; yarn.lock v8: 6.0 ms ± 0.6 ms vs yarn why (yarn 4.1.0) 295.0 ms ± 57.7 ms. About 85x and 49x (derived from page data). |
| **Workload** | Explaining why lodash is in the dependency tree of the renovate 35.45.5 yarn.lock, in lockfile format v1 and again after upgrading it to v8 |
| **Metric** | Wall-clock time per command (hyperfine mean) |
| **Hardware** | Framework Laptop 13, AMD Ryzen 7 7840U |
| **Toolchain** | node 21.7.1; yarn 1.22.22 / yarn 4.1.0 |
| **Measured** | 2024-04 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS and Windows (prebuilt binaries); also published to npm |
| **Install** | cargo install yarn-why (or download a prebuilt binary) |
| **Links** | [repository](https://github.com/riquito/yarn-why) · [benchmark](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md) |

## Verdict

hyperfine puts yarn-why lodash at 4.9 ms against 416.0 ms for yarn why on a v1 lockfile, and 6.0 ms against 295.0 ms on the same lockfile upgraded to v8: about 85x and 49x (derived from page data). Most of the gap is Node.js and Yarn start-up, which a native binary that only parses yarn.lock skips, so the win is real for interactive and scripted use, though it says little about per-dependency work.

**Why tier C:** First-party hyperfine runs with the machine, Node and Yarn versions and the lockfile named; the code is public, but no rustc version or build flags are given.

## Use it when

- You run yarn why often, in scripts, CI or editor integrations, where start-up time dominates
- You want JSON output or a dependency tree without a working Yarn install

## Skip it when

- You need answers that depend on Yarn state beyond yarn.lock (workspaces resolution quirks, plugins, PnP data)
- The occasional interactive query, where 0.3-0.4 s does not matter

## How it is fast

A single native binary parses yarn.lock (v1 or Berry format) with yarn-lock-parser and walks the dependency graph in memory, so there is no Node.js start-up, no Yarn plugin loading and no project install state to read.

## What it costs

- A reimplementation: output follows yarn why but is produced by its own parser, so edge cases can differ
- GPL-3.0-or-later, unlike most of the JavaScript tooling it sits beside

## Problems with the evidence

- Single lockfile and single query; the gap is mostly Node.js and Yarn start-up, not graph work
- No rustc version or build flags stated
- The README in the repository is newer than the 1.1.0 release on crates.io

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks run on Framework Laptop 13 AMD Ryzen 7 7840U
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

> - node 21.7.1 - yarn 1.22.22 / yarn 4.1.0
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

> $ hyperfine -w 3 './target/release/yarn-why lodash' # yarn.lock v1 Benchmark 1: ./target/release/yarn-why lodash   Time (mean ± σ):       4.9 ms ±   0.6 ms
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

> $ hyperfine -w 3 'yarn why lodash' # yarn v1.22.22 / yarn.lock v1 Benchmark 1: yarn why lodash   Time (mean ± σ):     416.0 ms ±  76.7 ms
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

> $ hyperfine -w 3 './target/release/yarn-why lodash' # yarn.lock v8 Benchmark 1: ./target/release/yarn-why lodash   Time (mean ± σ):       6.0 ms ±   0.6 ms
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

> $ hyperfine 'yarn why lodash' # yarn v4.1.0 / yarn.lock v8 Benchmark 1: yarn why lodash   Time (mean ± σ):     295.0 ms ±  57.7 ms
>
> — [github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e…](https://github.com/riquito/yarn-why/blob/a5203d38ee690000859678de8bd63cac4e9403e0/README.md)

</details>
