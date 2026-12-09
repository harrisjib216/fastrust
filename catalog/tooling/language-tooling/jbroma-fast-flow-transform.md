# fast-flow-transform (fft: native Hermes-parser-based Flow type stripping for webpack, rspack, Vite, Metro and others)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Native Flow type stripping that runs about 20-25x faster per file than Babel's flow-strip-types plugin, on one fixture.

| | |
|---|---|
| **Beats** | Babel (@babel/core 7.28 with only @babel/plugin-transform-flow-strip-types), the standard way to strip Flow types in a JS build |
| **Claimed result** | source.flow.js, 1000 warm iterations, Node v24.13.0: compact 0.332 ms vs Babel 8.238 ms (24.797x); pretty 0.338 vs 7.996 ms (23.661x); compact + sourcemaps 25.045x; pretty + sourcemaps 0.388 vs 8.190 ms (21.099x) |
| **Workload** | Stripping Flow types from one fixture file, compact or pretty output, with and without sourcemaps |
| **Metric** | warm mean time per transform over 1000 iterations |
| **Hardware** | Apple silicon (darwin-arm64; model not stated) |
| **OS** | macOS |
| **Toolchain** | Node v24.13.0; @babel/core ^7.28.4 with @babel/plugin-transform-flow-strip-types ^7.27.1 |
| **Measured** | 2026-03-22 |
| **Last commit** | 2026-07-14 |
| **Platforms** | Native bindings with adapters for webpack, rspack, rsbuild, Parcel, Vite, Rollup, Rolldown, esbuild and Metro |
| **Install** | npm install fast-flow-transform |
| **Links** | [repository](https://github.com/jbroma/fast-flow-transform) · [documentation](https://www.npmjs.com/package/fast-flow-transform) · [benchmark](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg) |

## Verdict

The committed JSON and SVG back the README's "roughly 20x". Warm mean per transform is 0.332 ms against Babel's 8.238 ms (24.797x) for compact output and 0.388 ms against 8.190 ms (21.099x) with pretty output and sourcemaps; medians give about 19x (derived from page data). Babel is set up minimally, with only the flow-strip-types plugin, which keeps the comparison fair. It is a single fixture, though, and fft's first call costs 539 ms of native start-up, against Babel's 255 ms.

**Why tier C:** First-party; harness and raw per-iteration timings committed, Node v24.13.0 stated, but hardware is only "darwin-arm64" and there is one fixture file.

## Use it when

- Your build runs Babel only to strip Flow (React Native or older Meta-style codebases) and that dominates transform time

## Skip it when

- You also need other Babel plugins on the same files, which keeps Babel in the pipeline

## How it is fast

It parses with a native port of the Hermes parser and removes Flow annotations in the same native pass, emitting code and sourcemaps without building Babel's JS AST or running plugin visitors.

## What it costs

- Native binary per platform
- Flow stripping only, no other transforms

## Problems with the evidence

- One fixture, one machine
- Hardware not identified beyond darwin-arm64
- First call pays about half a second of native start-up

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> In the included benchmark against Babel, `fft` delivers roughly 20x faster transforms.
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/README.md)

> Fixture source.flow.js  •  Iterations 1000  •  Platform darwin-arm64  •  Node v24.13.0  •  Generated 2026-03-22T11:51:04.941Z
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 24.797x
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 23.661x
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 25.045x
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 21.099x
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> "meanMs": 0.33219776300000026,
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.json)

> "meanMs": 8.237656095000006,
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.json)

> 0.338 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 7.996 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 0.388 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 8.190 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 0.332 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> 8.238 ms
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/assets/bench-20260322T115104Z.svg)

> "@babel/plugin-transform-flow-strip-types": "^7.27.1"
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/bench/package.json)

> "license": "MIT"
>
> — [github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2…](https://github.com/jbroma/fast-flow-transform/blob/b4e6f2acaec9f33cbd4b63b2cb9ae720f5a8ed74/packages/core/package.json)

</details>
