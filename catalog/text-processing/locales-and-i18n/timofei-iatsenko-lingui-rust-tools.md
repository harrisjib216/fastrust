# lingui-swc (native Lingui macro transformer and message extractor in Rust via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Locales and internationalization](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A native Lingui macro transformer that processes 1,000 files 29x faster than Babel and 2.7x faster than Lingui's SWC wasm plugin, by doing only the macro step.

| | |
|---|---|
| **Beats** | Lingui's Babel macro transform (the default @lingui/macro path); the existing Lingui SWC wasm plugin is also measured |
| **Claimed result** | 1000 files, 10.0k messages, Apple M3 Max: native transformer 54ms vs Babel 1.57s (29.3x) and vs the SWC plugin 143ms (2.7x) |
| **Workload** | Transforming Lingui macros in a generated medium preset of 1,000 files with 10,000 messages |
| **Metric** | total transform time |
| **Hardware** | Apple M3 Max (16 cores) |
| **OS** | macOS (darwin arm64) |
| **Toolchain** | Node v24.13.1; napi-rs; SWC crates |
| **Last commit** | 2026-09-14 |
| **Platforms** | Prebuilt napi-rs binaries plus a WASI build |
| **Install** | npm install lingui-swc |
| **Links** | [repository](https://github.com/timofei-iatsenko/lingui-rust-tools) · [documentation](https://www.npmjs.com/package/lingui-swc) · [benchmark](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/README.md) |

## Verdict

The README's benchmark output gives 54 ms against Babel's 1.57 s for 1,000 files with 10k messages (29.3x), and 2.7x against Lingui's own SWC wasm plugin (143 ms). The README says the native transformer handles only Lingui macros and emits everything else as-is, so part of the gap is doing less work than a Babel pass. That is the use case it is meant for, but the 29.3x is not a like-for-like compiler comparison. The benchmark harness is not in this repository.

**Why tier C:** First-party output with hardware (Apple M3 Max), Node v24.13.1 and corpus size stated; the generating harness is not committed here and the run count is not given.

## Use it when

- Your build (esbuild, Rollup, a dev server) only needs Lingui macros transformed
- Message extraction with lingui extract is slow on a large codebase

## Skip it when

- You already run Babel or SWC for other transforms on the same files and would not remove that pass

## How it is fast

The Lingui macro transform from the SWC plugin is compiled into one native napi binary. It skips SWC's wasm plugin boundary, which costs AST serialization, and runs no other transforms, where Babel builds a JS AST and runs its full plugin pipeline.

## What it costs

- Another native dependency alongside your bundler

## Problems with the evidence

- Harness not in the repository
- The native transformer does less work than the Babel and SWC baselines
- One machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

>   Lingui Benchmark — Preset: medium   1000 files · 10.0k messages · 5 locales   Node v24.13.1 · darwin arm64   Apple M3 Max (16 cores)
>
> — [github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659…](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/README.md)

> Babel               █████████████████████████  1.57s  636 files/s ±10.9% SWC                 ██░░░░░░░░░░░░░░░░░░░░░░░  143ms  6996 files/s native transformer  █░░░░░░░░░░░░░░░░░░░░░░░░   54ms  18.6k files/s ⚡
>
> — [github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659…](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/README.md)

> native transformer is 29.3x faster than Babel native transformer is 2.7x faster than SWC
>
> — [github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659…](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/README.md)

> It skips the SWC plugin system overhead and omits all other SWC transforms — only Lingui macros are processed, everything else is emitted as-is.
>
> — [github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659…](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/README.md)

> "license": "MIT"
>
> — [github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659…](https://github.com/timofei-iatsenko/lingui-rust-tools/blob/dff10118bfe86659f5c608a61f0522686c501293/packages/lingui-swc/package.json)

</details>
