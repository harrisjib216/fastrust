# tsrslint (Rust port of tsgolint, oxlint's type-aware lint backend, on the tsrs TypeScript port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust drop-in for tsgolint, oxlint's type-aware backend: 3.3x to 7.7x faster and 2x to 5.8x less memory on eight real projects, with near-identical diagnostics.

| | |
|---|---|
| **Beats** | tsgolint 7.0.2005 (oxc-project's Go type-aware lint backend for oxlint --type-aware, built on typescript-go), the default backend oxlint runs |
| **Claimed result** | GitHub Actions ubuntu-24.04 (4 vCPU, AMD EPYC 9V74), all 61 rules, median of 3 interleaved runs: vscode (9,401 files) 10.08 s against 37.37 s (3.7x) and 2.63 GiB against 10.49 GiB; mui-docs 3.20 s against 24.82 s (7.7x); supabase-studio 4.01 s against 17.89 s (4.5x); xstate 0.66 s against 2.20 s (3.3x, in the PGO training set) |
| **Workload** | Type-aware linting of eight open-source TypeScript projects with all 61 tsgolint rules through the headless protocol oxlint uses |
| **Metric** | process wall time and peak RSS (median of 3 interleaved runs) |
| **Hardware** | GitHub Actions ubuntu-24.04 runner, 4 vCPU AMD EPYC 9V74, 16 GB RAM |
| **OS** | Linux (Ubuntu 24.04, x86_64) |
| **Toolchain** | tsgolint 7.0.2005 from npm @oxlint-tsgolint/linux-x64 against tsrslint 7cec06124f4e PGO dist build |
| **Measured** | 2026-10-26 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Prebuilt binaries for macOS arm64 and Linux x64/arm64 (glibc), via npm |
| **Install** | npm i -D oxlint @maschwenk/tsrslint |
| **Links** | [repository](https://github.com/maschwenk/tsrslint) · [documentation](https://www.npmjs.com/package/@maschwenk/tsrslint) · [benchmark](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md) |

## Verdict

The CI-generated table shows it faster and leaner on all eight projects: 3.3x to 7.7x less wall time (vscode 37.37 s to 10.08 s) and 2.0x to 5.8x less peak memory, with diagnostics matching on all but a handful out of hundreds of thousands. Two of the eight projects are in the PGO training set, which the README flags.

**Why tier A:** Harness, project pins and CI workflow are in the repository; the run states the runner (GitHub Actions ubuntu-24.04, AMD EPYC 9V74, 4 vCPU), both binaries' versions and build, and reports medians of 3 interleaved runs. First-party.

## Use it when

- You run oxlint --type-aware on large TypeScript repositories and lint time or memory is the bottleneck
- You are on macOS arm64 or Linux glibc, where binaries ship

## Skip it when

- You need diagnostics exactly as TypeScript 7.0 prints them: tsrs ports 7.1-dev, so a few printed types and checks differ
- You are on Windows or musl Linux, where no binary ships

## How it is fast

It runs the same 61 rules on tsrs, a Rust port of the TypeScript checker, instead of tsgolint's Go typescript-go, and ships a profile-guided-optimized build; the README links its own write-ups of where the CPU time goes and of the PGO build for the details.

## What it costs

- An unofficial third-party backend opted into through OXLINT_TSGOLINT_PATH
- Follows TypeScript 7.1-dev semantics rather than tsgolint's 7.0

## Problems with the evidence

- First-party, though CI-generated with the harness public
- xstate and webpack are in the PGO training set, which the README says flatters tsrslint there
- One 4-vCPU runner type

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> `tsrslint` is a drop-in replacement for [tsgolint](https://github.com/oxc-project/tsgolint), the type-aware lint backend of [oxlint](https://oxc.rs), written in Rust on top of [tsrs](https://github.com/maschwenk/tsrs). It runs the same rules and reports the same diagnostics, faster and in a fraction of the memory.
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> | vscode | 9,401 | 37.37 s | 10.08 s | 3.7x | 10.49 GiB | 2.63 GiB | 4.0x | 2 of 284,054 | | mui-docs | 1,004 | 24.82 s | 3.20 s | 7.7x | 9.07 GiB | 1.57 GiB | 5.8x | 0 of 3,607 | | xstate † | 253 | 2.20 s | 0.66 s | 3.3x | 1012 MiB | 506 MiB | 2.0x | 0 of 6,509 |
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> | supabase-studio | 4,824 | 17.89 s | 4.01 s | 4.5x | 7.04 GiB | 1.89 GiB | 3.7x | 0 of 44,970 |
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> GitHub Actions `ubuntu-24.04` (4 vCPU, 16 GB RAM, Linux x86_64, AMD EPYC 9V74 80-Core Processor), 2026-10-26 13:03 UTC. Stock tsgolint 7.0.2005 (npm `@oxlint-tsgolint/linux-x64`) vs tsrslint `7cec06124f4e` (the PGO `dist` build, built like the npm release binaries), all 61 rules, wall time and peak RSS, median of 3 interleaved runs. †: in the PGO training set, which flatters tsrslint there.
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> tsrs ports TypeScript 7.1-dev while tsgolint 7.0.2005 is built on TypeScript 7.0, so some printed types (union member order, elided members, `typeof import("…")`) read differently
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> Binaries ship for macOS arm64 and Linux x64 and arm64 (glibc).
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> licensed under MIT
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/README.md)

> The GitHub Actions workflow `.github/workflows/bench.yml` runs it on every push to `main`
>
> — [github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c901…](https://github.com/maschwenk/tsrslint/blob/feea8d69d1cca176fb08318eb167c9013cce2630/bench/README.md)

</details>
