# ts-rust / tsc-rs (TypeScript checker ported to Rust by LLMs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT AND Apache-2.0` · 🟢 active

> LLM-written Rust port of the TypeScript checker: 2.1x faster than the Go-native tsc 7 and about 15x faster than tsc 6 on six real apps.

| | |
|---|---|
| **Beats** | tsc 7 (TypeScript's Go-native compiler, 7.1.0-dev pinned) and tsc 6.0.3 on Node 24; bun check as a second fast checker |
| **Claimed result** | Six apps, geometric mean: tsc-rs 0.6.0 2.10× faster than tsc 7, 2.90× with --fast, 15.3× vs tsc 6; VS Code 4.81s vs tsc 7 9.57s vs tsc 6 91.75s; T3 Code with Effect 14.30s vs 42.55s (2.98×), without Effect 7.95s vs 19.45s (bun check 6.24s) |
| **Workload** | Full type check (--noEmit --incremental false) of VS Code, Sentry frontend, Playwright, Excalidraw, TypeORM and tRPC at pinned commits, plus T3 Code's five projects with and without Effect diagnostics; median of 5 runs after 1 warmup. |
| **Metric** | type-check wall time (median of 5) |
| **Hardware** | Blacksmith blacksmith-16vcpu-ubuntu-2404 runners (16 AMD EPYC vCPUs, about 62 GiB RAM) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | tsc-rs 0.6.0 release PGO build without BOLT, static musl; TypeScript 6.0.3 on Node 24.19.0; TypeScript 7.1.0-dev.20261008.1 |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Native binaries via npm for Linux, macOS, Windows; WebAssembly |
| **Install** | npm install -D tsc-rs |
| **Links** | [repository](https://github.com/pingdotgg/ts-rust) · [documentation](https://www.npmjs.com/package/tsc-rs) · [benchmark](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md) |

## Verdict

Across six open-source apps tsc-rs 0.6.0 type-checked 2.10x faster than tsc 7 by geometric mean (2.90x with --fast) and about 15x faster than the JavaScript tsc 6, with identical diagnostics to tsc 7 on every app. It is not the fastest checker measured: bun check was faster on four of six apps and on T3 Code without Effect diagnostics.

**Why tier A:** Public benchmark scripts and CI workflow, pinned app revisions, stated runner hardware (Blacksmith 16 AMD EPYC vCPUs), versions and build (release PGO, static musl), with results JSON in the repository.

## Use it when

- CI type checks of large TypeScript apps where tsc 7 is still slow
- You want tsc 7-identical diagnostics with a faster binary

## Skip it when

- bun check already covers your needs: it was faster on four of the six apps
- You need a checker whose code has had human review: the author has never read it

## How it is fast

A line-by-line port of the Go typescript-go checker to Rust, built with profile-guided optimisation; --fast splits files across parallel checkers the way tsgo --checkers does.

## What it costs

- Tracks a pinned tsc 7 dev build; new TypeScript features need re-porting

## Problems with the evidence

- Early release; the author states he has never read a line of the code
- --fast raises CPU time up to 2.2x and peak memory up to 1.9x
- Bun reports no diagnostics on any app, so its times are not for identical checking

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> `tsc-rs` 0.6.0 is **2.10× faster than `tsc` 7** across these apps (geometric mean).
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> The corresponding figures are 2.90× for `tsc-rs --fast` and 3.29× for Bun. Bun is fastest on four apps;
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | **Geometric mean vs `tsc` 6** | **1.0×** | **7.3×** | **15.3×** | **21.2×** | **24.0×** |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | [VS Code](https://github.com/microsoft/vscode/tree/3f07e1aba32acacb8b08ae91bfdc954b580ad1fd) | 91.75s | 9.57s | 4.81s | 2.64s | 2.32s |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | `tsc-rs` | 14.30s | ██ | 2.98× |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | `tsc` 7 | 42.55s | █████ | baseline |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | `bun check` | 6.24s | ██ | 3.12× |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | `tsc-rs` | 7.95s | ██ | 2.45× |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> | `tsc` 7 | 19.45s | █████ | baseline |
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> Full type check of six open-source apps on Blacksmith `blacksmith-16vcpu-ubuntu-2404` runners (16 AMD EPYC vCPUs, about 62 GiB RAM).
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> The `tsc-rs` build is release PGO without BOLT, static musl, built from the tag source with the same training process as the release workflow.
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

> Also worth mentioning: I've never read a line of this code.
>
> — [github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85a…](https://github.com/pingdotgg/ts-rust/blob/91f3d021c4f1f102cebee704ac285e85ae0c8ff5/README.md)

</details>
