# SWC (JavaScript/TypeScript compiler, against Babel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust JavaScript/TypeScript compiler used by Next.js, Rspack, Parcel and Deno; an independent run had it 6x-12x faster than Babel on one thread, not the 20x swc.rs claims.

| | |
|---|---|
| **Beats** | Babel 7.26.0 (@babel/core with preset-typescript and preset-react, plus react-refresh/babel for development builds), the default JavaScript transpiler |
| **Claimed result** | vitest bench on GitHub Actions ubuntu-latest (oxc-transform 0.38.0, @swc/core 1.9.3, Babel 7.26.0), oxc's speed relative to swc and to Babel: UserSettings.tsx 4.18x and 49.04x (esnext), 5.71x and 46.49x (es2015), 4.23x and 40.18x (source maps), 5.41x and 64.39x (React dev + refresh), 5.17x and 53.43x (dev + source maps); parser.ts 3.13x and 34.59x, 3.51x and 31.86x, 3.03x and 26.98x; renderer.ts 3.21x and 23.76x, 3.62x and 22.93x, 3.11x and 18.77x; table.tsx 3.74x and 30.57x, 4.32x and 30.96x, 3.59x and 26.30x, 4.71x and 46.03x, 4.45x and 37.05x. Dividing each pair, SWC is 11.7x, 8.1x, 9.5x, 11.9x, 10.3x, 11.1x, 9.1x, 8.9x, 7.4x, 6.3x, 6.0x, 8.2x, 7.2x, 7.3x, 9.8x and 8.3x faster than Babel (derived from page data). Peak RSS transforming parser.ts: swc 74 MB, babel 180 MB. swc.rs: 20x faster than Babel on a single thread and 70x faster on four cores |
| **Workload** | Synchronous single-file transform (transformSync) of four real files: cal.com UserSettings.tsx (124 lines), AFFiNE table.tsx (1,118 lines), Vue's renderer.ts (2,550 lines) and TypeScript's parser.ts (10,777 lines), stripping TypeScript and compiling JSX with the automatic runtime, with and without source maps, React development + refresh on the TSX files, and target esnext or es2015 |
| **Metric** | time per transform (vitest bench mean, reported as ratios to oxc); peak RSS |
| **Hardware** | GitHub Actions ubuntu-latest runner |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest) |
| **Toolchain** | Node.js 22.9.0; @swc/core 1.9.3; @babel/core 7.26.0 with preset-typescript and preset-react; oxc-transform 0.38.0 |
| **Measured** | 2024-11-26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js package @swc/core with prebuilt binaries for Linux, macOS, Windows and FreeBSD, @swc/wasm for other targets; Rust crates (swc_core) for any Rust target |
| **Install** | npm install -D @swc/core (or swc-loader, @swc/jest); cargo add swc_core --features ecma_parser,ecma_transforms |
| **Links** | [repository](https://github.com/swc-project/swc) · [documentation](https://swc.rs/) · [benchmark](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md) |

## Verdict

swc.rs says SWC is 20x faster than Babel on one thread and 70x on four cores, from a benchmark published only as charts. In oxc's independent November 2024 run, which timed oxc, @swc/core 1.9.3 and Babel 7.26.0 in one process on four real files, SWC was 6.0x to 11.9x faster than Babel on one thread across 16 cases (derived from the per-case ratios to oxc). That is still a large win, but half or less of the 20x headline, and the run never compares four cores.

**Why tier B:** Independent of both SWC and Babel (run by the oxc project, a competitor of both), with public vitest bench code, a lockfile pinning @swc/core 1.9.3 and Babel 7.26.0, and Node.js 22.9.0; hardware is only 'GitHub Actions ubuntu-latest', and the SWC-to-Babel ratios are derived from two ratios against oxc rather than printed. SWC's own numbers are chart images.

## Use it when

- Replacing babel-loader, babel-jest or @babel/register in builds and test runners where transpiling is a large share of the time
- You need a mature Rust JavaScript compiler with a broad plugin and minifier story

## Skip it when

- You rely on Babel plugins with no SWC equivalent (SWC's Wasm plugins are a different API)
- Raw transform speed is the goal: oxc's transformer was 3x to 5.7x faster than SWC in the same run

## How it is fast

SWC parses, transforms and prints in native Rust code with a typed AST, so a transform pass is a tree walk over compact structs instead of Babel's JavaScript visitor dispatch over plain objects, and it avoids Babel's plugin-resolution and per-file config overhead. Through the Node.js bindings it can also run transforms on worker threads in parallel, which is where swc.rs's 70x-on-four-cores figure comes from; Babel runs on the calling thread only.

## What it costs

- A 37 MB native binary per platform for @swc/core, against Babel's pure JavaScript
- Not every Babel plugin or option has an SWC equivalent, and SWC's output can differ in edge cases

## Problems with the evidence

- The SWC-to-Babel ratios are computed by dividing two ratios against oxc from the same run, not printed directly
- Babel was configured without preset-env, so in the es2015 cases SWC lowered syntax and Babel did not; SWC's ratios there understate its lead
- Numbers are from November 2024 with Babel 7.26.0 and @swc/core 1.9.3; the repository has since moved to Babel 8 without re-publishing the table
- Only single-threaded synchronous calls are measured, so swc.rs's four-core 70x is untested here
- swc.rs's own benchmark page shows charts only (kdy1/benchmark-done-right), with no numbers in text

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> SWC is 20x faster than Babel on a single thread and 70x faster on four cores.
>
> — [swc.rs/](https://swc.rs/)

> Note the performance of Babel and tsx is identical for parallel and synchronous benchmarks.
>
> — [swc.rs/docs/benchmark-transform](https://swc.rs/docs/benchmark-transform)

> ### GitHub Actions `ubuntu-latest`
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: false, reactDev: false, target: esnext)     4.18x faster than swc     49.04x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: false, reactDev: false, target: es2015)     5.71x faster than swc     46.49x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: true, reactDev: false, target: esnext)     4.23x faster than swc     40.18x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: false, reactDev: true, target: esnext)     5.41x faster than swc     64.39x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: true, reactDev: true, target: esnext)     5.17x faster than swc     53.43x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > parser.ts (sourceMap: false, reactDev: false, target: esnext)     3.13x faster than swc     34.59x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > parser.ts (sourceMap: false, reactDev: false, target: es2015)     3.51x faster than swc     31.86x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > parser.ts (sourceMap: true, reactDev: false, target: esnext)     3.03x faster than swc     26.98x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > renderer.ts (sourceMap: false, reactDev: false, target: esnext)     3.21x faster than swc     23.76x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > renderer.ts (sourceMap: false, reactDev: false, target: es2015)     3.62x faster than swc     22.93x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > renderer.ts (sourceMap: true, reactDev: false, target: esnext)     3.11x faster than swc     18.77x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > table.tsx (sourceMap: false, reactDev: false, target: esnext)     3.74x faster than swc     30.57x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > table.tsx (sourceMap: false, reactDev: false, target: es2015)     4.32x faster than swc     30.96x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > table.tsx (sourceMap: true, reactDev: false, target: esnext)     3.59x faster than swc     26.30x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > table.tsx (sourceMap: false, reactDev: true, target: esnext)     4.71x faster than swc     46.03x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>   oxc - src/transform.bench.ts > table.tsx (sourceMap: true, reactDev: true, target: esnext)     4.45x faster than swc     37.05x faster than babel
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

> |       | Max RSS | | ---   | ------- | | oxc   | 57 MB   | | swc   | 74 MB   | | babel | 180 MB  |
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/README.md)

>       '@babel/core':         specifier: ^7.26.0         version: 7.26.0
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/pnpm-lock.yaml)

>       '@swc/core':         specifier: ^1.9.3         version: 1.9.3
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/pnpm-lock.yaml)

> 22.9.0
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/.node-version)

>     presets: [       "@babel/preset-typescript",       [         "@babel/preset-react",
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/src/transform.bench.ts)

> import { transformSync as swcTransform } from "@swc/core"; import { transformSync as babelTransform } from "@babel/core";
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/src/transform.bench.ts)

</details>
