# @solidjs/compiler (Solid 2.0's Oxc-based JSX compiler, against @solidjs/babel-plugin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Solid 2.0's native JSX compiler on Oxc, 23x faster than the Babel plugin on a mixed corpus and hundreds of times faster on very large modules.

| | |
|---|---|
| **Beats** | @solidjs/babel-plugin (the Babel JSX transform that replaced babel-preset-solid and remains the JavaScript fallback) |
| **Claimed result** | Apple M5, Node 26, release build, median of 7 iterations: fixture corpus of 88 files (175 KB) 19 ms against the Babel plugin's 440 ms (23x); 129 KB single module 9.4 ms against 545 ms (58x); 1 MB single module 70 ms against 24,975 ms (355x) |
| **Workload** | In-process transform() of the compiler's fixture corpus in all 10 modes, and of single 129 KB and 1 MB modules, with identical options for both compilers |
| **Metric** | wall time (median of 7 after warmup) |
| **Hardware** | Apple M5 (10 cores), 32 GB RAM |
| **OS** | macOS |
| **Toolchain** | Node.js 26; release build of the napi-rs addon (crate rust-version 1.95) |
| **Measured** | 2026-08-25 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Prebuilt for darwin-arm64, darwin-x64, linux-x64-gnu, linux-arm64-gnu and win32-x64-msvc, with a wasm32-wasi fallback |
| **Install** | npm install @solidjs/compiler |
| **Links** | [repository](https://github.com/solidjs/solid) · [documentation](https://www.npmjs.com/package/@solidjs/compiler) · [benchmark](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md) |

## Verdict

Compiling the same sources with the same options, the native compiler was 23x faster than the Babel plugin on an 88-file fixture corpus and 58x to 355x faster on single large modules, where Babel's cost grows super-linearly.

**Why tier A:** Reproducible with `pnpm bench` in the package, with machine, Node.js version, release build and iteration count stated; first-party, and no rustc version beyond the crate's 1.95 minimum.

## Use it when

- You build Solid 2.0 apps and the JSX transform shows up in build or dev-server time
- You have large generated or bundled JSX modules

## Skip it when

- You are on Solid 1.x, which uses babel-preset-solid
- You depend on Babel-only plugins in the same pass (the compiler rejects unsupported features rather than ignoring them)

## How it is fast

It parses with Oxc, transforms JSX with a single mutable visitor, builds replacements with Oxc's AstBuilder and generates code once, all in Rust inside the Node process. The Babel plugin walks a JavaScript AST and, per the README, its per-file cost grows super-linearly with input size, which is what turns 23x into 355x on a 1 MB module.

## What it costs

- A native addon per platform (WASI fallback elsewhere)
- Integrations must call transform() themselves; it is not a Vite, Rollup or Babel plugin on its own

## Problems with the evidence

- First-party numbers on one Apple M5 machine
- The 355x figure comes from a 1 MB single module, larger than typical hand-written components
- The Rust API is unstable while the compiler is pre-1.0; only the Node transform() interface is a supported contract

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Solid 2.0's native Oxc JSX compiler. Integrations call `transform()` once per source module; this package is not a Vite, Rollup, or Babel plugin by itself. The JavaScript fallback is `@solidjs/babel-plugin`.
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md)

> Compared against `@solidjs/babel-plugin` compiling identical sources under identical options (Apple M5, 10 cores, 32 GB RAM, Node 26, release build, in-process, median of 7 iterations after warmup — run `pnpm bench` in this package to reproduce):
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md)

> | Fixture corpus (88 files, 175 KB, all 10 modes) |       440 ms |    19 ms |     23x | | 129 KB single module                            |       545 ms |   9.4 ms |     58x | | 1 MB single module                              |    24,975 ms |    70 ms |    355x |
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md)

> Native throughput stays roughly flat as input grows, while Babel's per-file cost grows super-linearly.
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md)

> Parse with Oxc, transform JSX with `VisitMut`, build replacements with `AstBuilder`, codegen once. Unsupported features are rejected rather than silently ignored.
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/README.md)

> rust-version = "1.95"
>
> — [github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436a…](https://github.com/solidjs/solid/blob/c6b68980dfd19825eb7e5a072a4fd91ce436ace1/packages/compiler/Cargo.toml)

</details>
