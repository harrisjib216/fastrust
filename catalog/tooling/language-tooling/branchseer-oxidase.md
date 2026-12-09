# Oxidase (TypeScript to JavaScript transpiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, shipped to Node.js as WebAssembly` · `MIT` · 🟡 stale

> TypeScript transpiler that edits the source in place while streaming parse events; reported at a quarter of swc_fast_ts_strip's time and a thirtieth of its memory.

| | |
|---|---|
| **Beats** | swc_fast_ts_strip 9.0.0, the type stripper built into Node.js v22.6.0+ |
| **Claimed result** | Time relative to Oxidase: oxc_parser 1x, swc_fast_ts_strip 4x. Memory: oxc_parser 2x ~ 11x, swc_fast_ts_strip 30x |
| **Workload** | Transpile two TypeScript files from the TypeScript compiler's own sources (checker.ts, render.ts) in a criterion loop |
| **Metric** | wall time and peak memory, relative to Oxidase |
| **OS** | Linux x64 and macOS arm64 mentioned |
| **Toolchain** | rustc 1.84.1 (rust-toolchain.toml), mimalloc as global allocator in the bench |
| **Last commit** | 2025-02-09 |
| **Platforms** | Node.js (WebAssembly package); Rust crate in the repository only |
| **Install** | npm install -D oxidase (the oxidase crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/branchseer/oxidase) · [documentation](https://www.npmjs.com/package/oxidase) · [benchmark](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md) |

## Verdict

The README reports only relative figures: swc_fast_ts_strip takes 4x Oxidase's time and 30x its memory, and Oxidase matches plain oxc_parser parsing time. The absolute timings live in a GitHub Actions run, so the page gives no milliseconds, input sizes or hardware. The criterion bench and pinned toolchain are public, so the claim is checkable, but as published it is a ratio without data. Oxidase also transforms enums, namespaces and parameter properties, which swc's stripper rejects, so the two do not do identical work.

**Why tier C:** First-party; criterion bench code and rust-toolchain (1.84.1) in the repository, but only ratios on the page and no hardware.

## Use it when

- You want type stripping that also handles enums, namespaces and parameter properties
- Transpile-on-load in Node where the transform cost shows

## Skip it when

- You need type checking or downlevelling: it only removes or rewrites TypeScript syntax
- You need a maintained, versioned tool: the last commit was February 2025

## How it is fast

It drives a fork of oxc_parser that emits AST nodes through a SAX-style handler instead of allocating a tree, blanks out type syntax directly in the input buffer so erasable-only files are never re-emitted, and skips ambient declarations by scanning to the matching brace.

## What it costs

- Experimental (npm 0.0.3)

## Problems with the evidence

- Ratios only; absolute numbers are in a CI run, not on the page
- Two input files
- Depends on a personal fork of oxc_parser

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> |   | Oxidase  | oxc_parser | swc_fast_ts_strip | | - | - | - | - | | Time | 1 | 1x[^1]  | 4x | | Memory  | 1 | 2x ~ 11x[^2]  | 30x |
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md)

> - [swc_fast_ts_strip](https://github.com/swc-project/swc/tree/main/crates/swc_fast_ts_strip), the built-in TypeScript transpiler in Node.js v22.6.0+
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md)

> [^1]: Oxidase is slightly slower that oxc_parser on Linux x64, and slightly faster on macOS arm64.
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md)

> Check the [action run](https://github.com/branchseer/oxidase/actions/runs/13226071637/) for the detailed results.
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md)

> Oxidase uses a [modified version of oxc_parser](https://github.com/branchseer/oxc/tree/ast_alloc), which does not allocate AST but exposes a [SAX](https://en.wikipedia.org/wiki/Simple_API_for_XML)-style API that streams AST nodes
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/README.md)

> swc_fast_ts_strip = "9.0.0"
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/Cargo.toml)

> channel = "1.84.1"
>
> — [github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc…](https://github.com/branchseer/oxidase/blob/045ea46b604cee97c65f1eeac05dcdbc5eb0be25/rust-toolchain.toml)

</details>
