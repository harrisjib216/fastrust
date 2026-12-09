# ox-jsdoc (JSDoc comment parser in Rust with NAPI and wasm bindings and a binary AST)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust JSDoc parser that is about 1.9x faster than comment-parser when batched, and makes no real difference inside ESLint.

| | |
|---|---|
| **Beats** | comment-parser and @es-joy/jsdoccomment (the JS JSDoc parsers behind eslint-plugin-jsdoc), and upstream eslint-plugin-jsdoc for linting |
| **Claimed result** | Parser only, 226 comments: ox-jsdoc NAPI parseBatch 300.720 us vs comment-parser 559.584 us (1.86x slower) and jsdoccomment 847.494 us (2.82x slower). Linting: eslint-ox-jsdoc-batch 1.03x (JS) and 1.01x (TS) vs upstream ESLint; oxlint-ox-jsdoc-batch 5.19x on TS (7.766 s vs 40.316 s) |
| **Workload** | Parsing the 226 JSDoc comments of TypeScript's checker.ts; linting eslint-plugin-jsdoc's source (86 files) and VS Code's source (5,996 files) with three JSDoc rules |
| **Metric** | mean of trimmed p50s (parser); Hyperfine mean wall time (linting) |
| **Hardware** | Apple M1 Max, 10 cores, 64 GB |
| **OS** | macOS 15.5 |
| **Toolchain** | Node.js v24.15.0; Rust 1.94.1; Hyperfine 1.19.0; mitata 1.0.34 |
| **Measured** | 2026-05-15 |
| **Last commit** | 2026-11-01 |
| **Platforms** | NAPI binaries and a WebAssembly build |
| **Install** | npm install ox-jsdoc |
| **Links** | [repository](https://github.com/kazupon/ox-jsdoc) · [documentation](https://www.npmjs.com/package/ox-jsdoc) · [benchmark](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md) |

## Verdict

The README makes modest claims, and its own data shows where the gain disappears. Parsing a file's 226 comments in one batch takes 300.720 µs against comment-parser's 559.584 µs (1.86x) and jsdoccomment's 2.82x. Swapping the parser inside ESLint changes almost nothing end to end (1.03x on JS, 1.01x on TS), because ESLint and @typescript-eslint dominate. The big ratios (5.19x, and 93.76x for Oxlint's native rules) come from moving the rules onto Oxlint, not from this parser.

**Why tier A:** Benchmark scripts and full Hyperfine results are committed; machine (M1 Max, 64 GB), macOS 15.5, Node v24.15.0, Rust 1.94.1 and the mitata trimming method are stated. First-party.

## Use it when

- You parse JSDoc in bulk from tooling (doc generators, Oxlint JS plugins)

## Skip it when

- You hope to speed up ESLint with eslint-plugin-jsdoc: the README measures 1.01-1.03x

## How it is fast

All comments of a file are parsed in one native call into a compact binary AST that JS decodes lazily, avoiding a JS-to-native crossing and parser setup per comment.

## What it costs

- A binary AST format instead of plain JS objects

## Problems with the evidence

- First-party, one machine
- Per-comment (non-batch) use is slower than batch and close to the JS parsers

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> In the full-file parser-only benchmark, `ox-jsdoc` NAPI `parseBatch` parses 226 comments in 300.720 us (1.331 us/comment), while `comment-parser` loop is 1.86x slower and `jsdoccomment` loop is 2.82x slower.
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> | `comment-parser (loop)` | 559.584 us | 2.476 us | 1.86x slower | | `jsdoccomment (loop)` | 847.494 us | 3.750 us | 2.82x slower |
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> | `eslint-jsdoc-upstream`  | 721.6 ms |     1.00x (baseline) | 40.316 s |     1.00x (baseline) |
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> | `eslint-ox-jsdoc-batch`  | 701.3 ms |         1.03x faster | 39.994 s |         1.01x faster | | `oxlint-ox-jsdoc-batch`  | 592.6 ms |         1.22x faster |  7.766 s |         5.19x faster |
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> | CPU          | Apple M1 Max, 10 cores (8 performance + 2 efficiency) |
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> Benchmarks were run on 2026-05-15
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/README.md)

> license = "MIT"
>
> — [github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac…](https://github.com/kazupon/ox-jsdoc/blob/419c4259f47bb7026354e83eb90f24aeac647387/Cargo.toml)

</details>
