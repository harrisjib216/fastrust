# vue-ts-mapper-rs (@chatium/vue-ts-mapper-rs: Rust content mapper so TypeScript 7 can type-check Vue SFCs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust port of Volar's Vue-to-TypeScript code generation that lets TypeScript 7 check .vue files 7-14x faster than vue-tsc, mostly because of TypeScript 7 itself.

| | |
|---|---|
| **Beats** | vue-tsc 3.3.12 on TypeScript 6.0.3 (the standard Vue type-checker, built on Volar and the JavaScript TypeScript compiler) |
| **Claimed result** | 3 571 SFCs: 130 s, 13.0 GB vs 9.3 s, 6.5 GB; 1 931 SFCs: 124 s vs 11.6 s; element-plus (164 SFCs): 11.0 s vs 1.9 s; gitea (23 SFCs): 6.5 s vs 1.1 s. Mapper alone: about 1 000 SFCs per second per core |
| **Workload** | Full --noEmit type-check of Vue 3 projects from 23 to 3,571 single-file components |
| **Metric** | wall time and peak memory of the process tree |
| **Hardware** | Apple M-series laptop (model not stated) |
| **OS** | macOS |
| **Toolchain** | TypeScript 7.1.0-dev.20261003.1 (tsgo) with the mapper, against vue-tsc 3.3.12 on TypeScript 6.0.3 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Prebuilt binaries for macOS and Linux (x64, arm64) and Windows x64 |
| **Install** | npm i -D typescript@7.1.0-dev.20261003.1 @chatium/vue-ts-mapper-rs |
| **Links** | [repository](https://github.com/chatium/vue-ts-mapper-rs) · [documentation](https://www.npmjs.com/package/@chatium/vue-ts-mapper-rs) · [benchmark](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md) |

## Verdict

The table is real: 7x to 14x less wall time and roughly half the memory on nine projects (3,571 SFCs: 130 s, 13.0 GB against 9.3 s, 6.5 GB). But it compares whole pipelines, and most of the gain comes from swapping the JavaScript TypeScript 6 compiler for TypeScript 7 (the Go port). The Rust mapper itself takes about 1 ms per SFC, and the README gives no comparison against @vue/language-core's own TypeScript 7 content mapper, which is what isolates the Rust part.

**Why tier C:** First-party wall times on an unspecified "Apple M-series laptop"; five of the nine projects are private workspaces; no run counts or harness for the vue-tsc comparison (only a mapper-only bench example).

## Use it when

- vue-tsc takes minutes or many GB on a large Vue codebase and you can adopt a TypeScript 7 dev build in CI

## Skip it when

- You must stay on a stable TypeScript release
- You rely on vue-tsc's exact diagnostics: the README lists deliberate differences

## How it is fast

It ports @vue/language-core's virtual-code generation to Rust (swc plus a Rust port of the Vue SFC compiler) and plugs it into TypeScript 7's native content-mapper hook. Type-checking then runs in the Go compiler instead of TypeScript 6 on Node; the mapper adds about 1 ms per SFC.

## What it costs

- Diagnostics differ from vue-tsc in documented cases
- A native binary per platform

## Problems with the evidence

- Most of the speedup is TypeScript 7 (Go) replacing TypeScript 6 (JS), not the Rust mapper
- Requires a TypeScript 7.1 dev build
- Five of nine benchmark projects are private

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> `vue-tsc --noEmit` (3.3.12, TypeScript 6.0.3) against `tsc --runExternalCode --noEmit` (TypeScript 7.1.0-dev.20261003.1) with this mapper, on an Apple M-series laptop (wall time, peak memory of the process tree):
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md)

> | production workspace | 3 571 | 130 s, 13.0 GB | 9.3 s, 6.5 GB |
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md)

> | production workspace | 1 931 | 124 s, 12.3 GB | 11.6 s, 6.7 GB |
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md)

> | element-plus | 164 | 11.0 s, 1.3 GB | 1.9 s, 1.0 GB | | gitea (web) | 23 | 6.5 s, 1.1 GB | 1.1 s, 0.8 GB |
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md)

> On its own, the mapper transforms about 1 000 SFCs per second on one core (≈1 ms per SFC, 13 KB on average)
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/README.md)

> license = "MIT"
>
> — [github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d9084…](https://github.com/chatium/vue-ts-mapper-rs/blob/0f8cdaa5009d87a02c037d90840fd6b1c32ac88f/Cargo.toml)

</details>
