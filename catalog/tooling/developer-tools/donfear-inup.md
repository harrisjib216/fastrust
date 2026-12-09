# inup

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `TypeScript, Rust` · `MIT` · 🟢 active

> Interactive dependency upgrader that lists outdated packages 2.4x-9.5x faster than npm-check-updates cold; its Rust core's share of that is not measured.

| | |
|---|---|
| **Beats** | npm-check-updates (ncu), plus taze, syncpack, npm-check and the package managers' own outdated commands |
| **Claimed result** | First run, listing: expressjs/express 0.25 s vs ncu 0.61 s; vuejs/core 0.57 vs 3.23 s; TanStack/query 1.25 vs 9.78 s; backstage 1.09 vs 10.4 s (up to 9×). Repeat run: syncpack 0.04, 0.15, 0.43 and 0.52 s vs inup 0.17, 0.21, 0.64 and 0.77 s |
| **Workload** | List every outdated dependency in five public repositories pinned to commits (1 to 269 package.json files, 44 to 591 dependencies), first run with caches emptied and repeat run with caches kept; also time to open each tool's picker |
| **Metric** | median wall time over 10 runs (seconds) |
| **Hardware** | GitHub Actions ubuntu24 runners, 4 CPUs, 16 GB (AMD EPYC 9V74, EPYC 7763 or Intel Xeon, varying per repository job) |
| **OS** | Linux 7.0 (ubuntu24 runner image 20261111) |
| **Toolchain** | Node v24.22.2; hyperfine 1.20.0; inup built from the tested commit with its native core; latest npm releases of the other tools |
| **Measured** | 2026-11-14 |
| **Last commit** | 2026-11-14 |
| **Platforms** | Node.js on macOS, Linux and Windows; the optional Rust core (about 1.5 MB) is downloaded on first interactive run for x64 and arm64 |
| **Install** | npm install -g inup |
| **Links** | [repository](https://github.com/donfear/inup) · [documentation](https://www.npmjs.com/package/inup) · [benchmark](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/docs/guide/benchmarks.md) |

## Verdict

The tool-level claim holds on cold caches: listing outdated dependencies takes 0.25-1.25 s against 0.61-10.4 s for npm-check-updates (2.4x-9.5x) across five pinned repositories. But the Rust share is unmeasured: every timed run uses the native core and no run of the TypeScript core is published, and with warm caches syncpack is faster than inup on four of five repositories.

**Why tier A:** Public GitHub Actions workflow with hyperfine 1.20.0, pinned repository commits, tool versions, CPU per job and medians of 10 runs; first-party.

## Use it when

- You upgrade dependencies in large monorepos and ncu or taze take many seconds on a cold cache
- You want changelogs, audit and a picker in one tool

## Skip it when

- You run repeated checks with warm caches: syncpack was faster in most of those runs
- You do not want a tool that downloads a native binary at run time

## How it is fast

Registry metadata is fetched concurrently and parsed by an optional Rust core (reqwest with rustls, tokio, brotli) loaded through napi-rs; the README credits it with about half the CPU and a quarter less memory on large projects, without published numbers. Much of a cold run is network latency, which concurrency rather than language addresses.

## What it costs

- A runtime download of a native core (hash-checked) for the fast path
- Falls back to the TypeScript core when the binary cannot be used

## Problems with the evidence

- Every inup run in the benchmark used the native core; no Rust-versus-TypeScript comparison is published
- Each repository ran on a different runner CPU, so compare tools within a column only
- inup ran with --no-audit to match the other tools

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | inup | **0.25 s** | **0.57 s** | **1.25 s** | **0.86 s** | **1.09 s** | | npm-check-updates | 0.61 s | 3.23 s | 9.78 s | 2.81 s | 10.4 s |
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/README.md)

> | inup | 0.17 s | 0.21 s | 0.64 s | 0.38 s | 0.77 s | | npm-check-updates | 0.61 s | 3.14 s | 9.82 s | 2.81 s | 10.5 s | | taze | 0.16 s | 0.45 s | 6.65 s | 1.58 s | 4.66 s | | syncpack | **0.04 s** | **0.15 s** | **0.43 s** | 0.50 s | **0.52 s** |
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/README.md)

> On a first run, inup lists outdated dependencies up to 9× faster than npm-check-updates and up to 8× faster than taze on these repositories.
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/README.md)

> Median of 10 runs per tool on GitHub Actions ubuntu24 20261111.370.1, 4 CPUs, Node v24.22.2, 14 Nov 2026; listing timed with [hyperfine](https://github.com/sharkdp/hyperfine) 1.20.0.
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/README.md)

> inup is built from the commit being tested, native (Rust) core included (`pnpm build:all`), so every inup run uses the native core.
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/docs/guide/benchmarks.md)

> inup fetches and parses registry data with a native core written in Rust: on large projects it uses about half the CPU and a quarter less memory
>
> — [github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd…](https://github.com/donfear/inup/blob/5a4e95a3dcc6a3c3991717b8c9d4dcca43adcd4f/README.md)

</details>
