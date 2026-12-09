# sofka (Kubernetes terminal UI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust Kubernetes terminal UI modelled on k9s; 5-11x faster on filtering and resource switches with under half the memory, but startup only about 1.4x faster.

| | |
|---|---|
| **Beats** | k9s 0.51.0 (Go), the Nix package |
| **Claimed result** | sofka 0.31.0 vs k9s 0.51.0, medians of ten fresh processes each: large pod view 2818.31 ms vs 3848.97 ms; apply pod-name filter 55.41 ms vs 625.51 ms; clear filter 33.38 ms vs 75.13 ms; first StatefulSets view 80.70 ms vs 402.56 ms; process RSS 324.41 MiB vs 738.23 MiB; version command 6.72 ms vs 43.26 ms. About 1.4x, 11x, 2.3x, 5x, 2.3x less memory and 6.4x (ratios derived from page data). |
| **Workload** | Scripted tmux sessions against a live cluster with 1,441 pods, both programs in --readonly mode with empty config directories: time to show at least 1,368 pods, filter to one pod by name and clear the filter, open StatefulSets for the first time, RSS five seconds after load, and 100 runs each of --version and --help. |
| **Metric** | task latency (median of ten processes); resident memory |
| **Hardware** | Apple M3 Max |
| **OS** | macOS (Darwin 27.0.0, arm64) |
| **Toolchain** | rustc 1.98.1, cargo build --release with thin LTO and stripped symbols; k9s from the installed Nix package |
| **Measured** | 2026-10-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux and Windows (aarch64 and x86_64 binaries) |
| **Install** | cargo install sofka (or brew install sofka) |
| **Links** | [repository](https://github.com/nklmilojevic/sofka) · [benchmark](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md) |

## Verdict

In the author's scripted run against a 1,441-pod cluster, alternating ten fresh processes of each, sofka had lower medians on every task: about 11x faster to apply a pod-name filter, 5x faster to open StatefulSets for the first time, under half the RSS and 6x faster --version/--help. Startup to a usable pod view was only about 1.4x faster and its range overlapped k9s's, and the report itself warns the two programs use different columns, filter rules and API requests.

**Why tier A:** The test script and raw JSON results are in the repository, with the machine, OS, rustc 1.98.1 and the release build stated; first-party and on one live cluster.

## Use it when

- You browse large clusters interactively and k9s's filtering or view switching feels slow
- You want built-in Flux CD and Argo CD actions without their CLIs

## Skip it when

- You rely on k9s plugins or behaviours sofka hasn't reimplemented (check docs/vs-k9s.md)

## How it is fast

A native Rust binary with one shared object pipeline and one generic render path for all resource kinds, so filtering and switching views work on state it already holds, without a garbage collector or the launcher script k9s's package uses; the executable is 26 MiB against k9s's 136 MiB.

## What it costs

- A younger project than k9s with a smaller plugin ecosystem

## Problems with the evidence

- One cluster, one machine, ten process pairs; the author says the results do not establish a general performance advantage
- The programs fetch different columns and use different filter rules and refresh schedules
- Startup ranges overlap (2157.78-6444.63 ms vs 3757.17-6750.60 ms), and an earlier run on the same cluster gave sofka a much faster startup that the author attributes to the environment

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> This test compared sofka 0.31.0 and k9s 0.51.0 on 6 October 2026.
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Large pod view          |   2818.31 ms | 3848.97 ms | 2157.78-6444.63 ms | 3757.17-6750.60 ms |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Apply pod-name filter   |     55.41 ms |  625.51 ms |     40.55-73.08 ms |   602.63-643.27 ms |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Clear filter            |     33.38 ms |   75.13 ms |     28.52-41.52 ms |     67.37-78.17 ms |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | First StatefulSets view |     80.70 ms |  402.56 ms |    73.42-147.23 ms |   393.97-447.53 ms |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Process RSS             |   324.41 MiB | 738.23 MiB |  323.41-325.66 MiB |  648.83-751.80 MiB |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Version command         |      6.72 ms |   43.26 ms |       5.10-9.25 ms |     38.58-46.23 ms |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Computer            | Apple M3 Max                               |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Rust                | rustc 1.98.1 (48a229cea 2026-09-01)        |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> | Pods before / after | 1441 / 1441                                |
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

> They do not establish a general performance advantage.
>
> — [github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ec…](https://github.com/nklmilojevic/sofka/blob/a3d2a2003733858a9e9da84686f0e0ecc84af290/docs/benchmark-k9s.md)

</details>
