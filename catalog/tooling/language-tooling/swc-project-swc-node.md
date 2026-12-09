# @swc-node/core and @swc-node/register (SWC-based TypeScript transform for Node.js, against TypeScript's transpileModule, Babel and ts-jest)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SWC-powered TypeScript transform and require hook for Node.js: about 15x TypeScript's transpileModule and 18x Babel on one file in a 2021 run, though esbuild was faster synchronously.

| | |
|---|---|
| **Beats** | TypeScript's ts.transpileModule and Babel with preset-typescript and preset-env (the usual JavaScript transpilers; ts-node/register/transpile-only and ts-jest for the register and Jest packages); esbuild is also in the table |
| **Claimed result** | MacBookPro15,1 (6-Core Intel Core i7, 2.6 GHz): transformSync of an RxJS file at 438 ops/sec against typescript 28.83 and babel 24.21 (esbuild 510); parallel transform 1,253 ops/sec against esbuild's 914; a Jest suite in 10.511 s with @swc-node/jest against 54.631 s with ts-jest |
| **Workload** | Transforming one RxJS TypeScript source file (ajax/AjaxObservable.ts) to ES2015 CommonJS with source maps, synchronously and in parallel; and a 49-suite, 254-test TypeScript project under Jest |
| **Metric** | operations per second (benchmark.js); Jest wall time |
| **Hardware** | MacBook Pro (MacBookPro15,1), 6-core Intel Core i7 2.6 GHz, 16 GB |
| **OS** | macOS |
| **Toolchain** | not stated (benchmark.js; @babel/core with preset-typescript and preset-env; ts.transpileModule with isolatedModules) |
| **Measured** | 2021-09-18 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Any platform @swc/core ships prebuilt binaries for (macOS, Linux, Windows, and others) |
| **Install** | npm i -D @swc-node/register |
| **Links** | [repository](https://github.com/swc-project/swc-node) · [documentation](https://www.npmjs.com/package/@swc-node/core) · [benchmark](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md) |

## Verdict

Against the JavaScript transpilers the README's benchmark is lopsided in its favour: 438 ops/s against 28.83 for TypeScript and 24.21 for Babel (about 15x and 18x, derived from page data). But the heading 'Fastest TypeScript transformer' is not what its own synchronous run shows (esbuild 510 ops/s against 438), only the parallel async runs put it ahead of esbuild, and the numbers date from September 2021 on a 2018 Intel MacBook Pro.

**Why tier C:** First-party benchmark.js output with the hardware listed and the benchmark file in the repository, but no Node.js or package versions, and the committed bench now transforms a different file (ajax.ts) than the README describes (AjaxObservable.ts).

## Use it when

- You run TypeScript directly in Node.js (node -r @swc-node/register) without type checking
- Your Jest suite spends most of its time in ts-jest transpilation

## Skip it when

- You need type checking during the run: it only strips types
- You already use esbuild-based runners (tsx) and are happy with them; the README's own sync numbers put esbuild ahead

## How it is fast

The transform runs in SWC's Rust parser and code generator through @swc/core's native binding, instead of TypeScript's or Babel's JavaScript compilers; the async API runs on libuv's thread pool, which is where it overtakes esbuild in the parallel table.

## What it costs

- Depends on @swc/core's native binaries
- Type-only transform: no type checking

## Problems with the evidence

- Numbers are from September 2021 on a 2018 Intel MacBook Pro, with no Node.js or package versions
- Only one source file is benchmarked
- The two README files disagree: the package README shows 151 ops/s for @swc-node/core and 52.89 for esbuild, a different run
- The committed bench script now reads ajax.ts, not the AjaxObservable.ts named in the README

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> **_Fast `TypeScript/JavaScript` transformer without `node-gyp` and postinstall script_**.
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> Fastest `TypeScript` transformer.
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> > transform RxJS `AjaxObservable.ts` to ES2015 & CommonJS `JavaScript`. Benchmark code: bench
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> Model Identifier: MacBookPro15,1 Processor Name: 6-Core Intel Core i7 Processor Speed: 2.6 GHz
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> esbuild x 510 ops/sec ±1.28% (88 runs sampled) @swc-node/core x 438 ops/sec ±1.00% (88 runs sampled) typescript x 28.83 ops/sec ±10.20% (52 runs sampled) babel x 24.21 ops/sec ±10.66% (46 runs sampled) Transform rxjs/AjaxObservable.ts benchmark bench suite: Fastest is esbuild
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> @swc-node/core x 1,253 ops/sec ±0.90% (75 runs sampled) esbuild x 914 ops/sec ±1.31% (77 runs sampled)
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> Time:        54.631 s
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> Time:        10.511 s
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> Faster `ts-node/register/transpile-only` alternative.
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/README.md)

> const SOURCE_PATH = join(__dirname, '..', 'node_modules', 'rxjs', 'src', 'internal', 'ajax', 'ajax.ts')
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/bench/index.ts)

> @swc-node/core x 151 ops/sec ±3.74% (77 runs sampled)
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/packages/core/README.md)

> esbuild x 52.89 ops/sec ±1.58% (67 runs sampled)
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/packages/core/README.md)

> "license": "MIT",
>
> — [github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2e…](https://github.com/swc-project/swc-node/blob/92e2751b8b47d1c607e331a7f69c2ecb009e68d4/packages/core/package.json)

</details>
