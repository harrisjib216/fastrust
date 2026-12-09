# skif (dependency and dead-code linter for JavaScript/TypeScript monorepos)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (JavaScript/TypeScript parsing with oxc)` · `MIT` · 🟢 active

> Rust linter that covers knip, sherif and syncpack in one binary; a full run is 4-8x faster than knip on large public monorepos, with mixed results against the already-native sherif.

| | |
|---|---|
| **Beats** | knip 6.45.1 (Node.js) for unused files, exports and dependencies; sherif 1.13.0 and syncpack 15.3.3 for manifest and version-policy checks |
| **Claimed result** | README: "4.0–8.0x faster than knip" (median 5.5x) for dead-code analysis; "up to 7.9x faster than sherif" (median 3.2x), and slower on 3 of 12 targets; "1.6–22.3x faster than syncpack" (median 8.6x). Benchmarks page, skif vs knip: tanstack-query 359 ms vs 2.9 s (8x), npm-cli 83 ms vs 539 ms (7x), vscode 2.6 s vs 12.9 s (5x), n8n 5.1 s vs 21.7 s (4x). knip fails on create-t3-turbo and vue-core. |
| **Workload** | Full lint runs (with --no-cache) on pinned checkouts of public monorepos with dependencies installed (create-t3-turbo, vue-core, tanstack-query, babel, npm-cli, angular, vscode, n8n, next-js) plus generated workspaces of 50, 500 and 2000 packages; knip runs with the same configuration on the large repositories. |
| **Metric** | wall time per run (median of 15, or 5 on the largest repositories) |
| **Hardware** | GitHub-hosted runner: Intel Xeon 6975P-C, 4 logical CPUs (2 physical cores), 15.3 GiB, KVM |
| **OS** | Ubuntu 24.04.5 LTS (Linux 7.0.0-1014-aws) |
| **Toolchain** | rustc 1.100.0 (0ef1bc386 2026-11-09); hyperfine 1.20.0 |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Native binaries, or through npm on Node.js 22, 24, 26 and Bun 1.x, on macOS, Linux and Windows |
| **Install** | pnpm add -D @polylint/skif, cargo binstall skif-cli, or brew install polylint/tap/skif |
| **Links** | [repository](https://github.com/polylint/skif) · [documentation](https://polylint.github.io/skif/) · [benchmark](https://polylint.github.io/skif/guides/benchmarks/) |

## Verdict

On 7 pinned public repositories where knip completes, a full skif run was 4x-8x faster (median 5.5x), e.g. 2.6 s vs 12.9 s on vscode and 5.1 s vs 21.7 s on n8n, in a published CI workflow with pinned tool versions and medians of 15 runs. The manifest-check comparison is mixed and stated as such: skif --no-js is up to 7.9x faster than sherif but slower on 3 of 12 targets.

**Why tier A:** Generated from a public benchmark workflow run with the skif commit, rustc 1.100.0, the CPU and VM, pinned corpus and tool versions, and hyperfine medians; first-party.

## Use it when

- knip is slow or fails on your monorepo and you want unused-file, export and dependency checks in CI
- You want one tool and config for sherif, syncpack and knip checks

## Skip it when

- You only run sherif-style manifest checks on a large repository: skif --no-js was slower than sherif on vscode, n8n and next-js
- You depend on knip plugins or behaviour skif's static configuration reading doesn't reproduce

## How it is fast

Parses JavaScript and TypeScript with oxc and builds the module graph in parallel in a native binary, reading tool configurations statically instead of loading and executing them in Node.js as knip does; an on-disk parse cache (on by default, off in the benchmark) skips unchanged files.

## What it costs

- A newer tool than knip, with its own rule set and results that agree with knip only to the degree the parity table reports
- Large repositories still take seconds and several hundred MiB (844 MiB peak on n8n)

## Problems with the evidence

- knip fails outright on two of the nine repositories and exits with an error after its report on n8n and next-js, so those times are for partial runs
- On angular, vscode, n8n and next-js both tools run with the benchmark's configuration rather than the repository's own
- sherif is itself a Rust binary; the sherif comparison is mostly start-up and scope, not Rust versus JavaScript
- A 2-core GitHub runner with background load (load average 5.71 before the run)

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> [**4.0–8.0x faster than knip**](https://polylint.github.io/skif/guides/benchmarks/#speed) (median 5.5x) for dead-code analysis, on 7 pinned public repositories where knip completes
>
> — [github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478…](https://github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478d8d/README.md)

> [**up to 7.9x faster than sherif**](https://polylint.github.io/skif/guides/benchmarks/#speed) (median 3.2x), and slower on 3 of 12 targets for manifest and workspace checks
>
> — [github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478…](https://github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478d8d/README.md)

> [**1.6–22.3x faster than syncpack**](https://polylint.github.io/skif/guides/benchmarks/#speed) (median 8.6x)
>
> — [github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478…](https://github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478d8d/README.md)

> (knip fails on create-t3-turbo and vue-core and on n8n and next-js it exits with an error after its report)
>
> — [github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478…](https://github.com/polylint/skif/blob/88eb2af1d70710b2ca7922a0caaa3d0bbf478d8d/README.md)

> skif 0.9.0 at 69850aeed43d built with rustc 1.100.0 (0ef1bc386 2026-11-09) against knip 6.45.1, sherif 1.13.0, syncpack 15.3.3, measured on 2026-11-17 on a GitHub-hosted runner
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> Intel(R) Xeon(R) 6975P-C, 4 logical CPUs (2 physical cores), 15.3 GiB memory, hypervisor KVM, load average 5.71
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> Medians of 15 runs after 3 warmup runs (5 runs after 1 warmup run on angular, vscode, n8n and next-js) (hyperfine 1.20.0)
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> tanstack-query 359 ms 2.9 s 8x
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> npm-cli 83 ms 539 ms 7x
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> vscode 2.6 s 12.9 s 5x
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> n8n 5.1 s 21.7 s 4x
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> vscode 34 ms 27 ms 100 ms
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> n8n 5.1 s 844 MiB
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

> Every number above is measured with --no-cache.
>
> — [polylint.github.io/skif/guides/benchmarks/](https://polylint.github.io/skif/guides/benchmarks/)

</details>
