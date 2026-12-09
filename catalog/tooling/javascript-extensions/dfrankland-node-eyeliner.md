# eyeliner for Node (Neon binding of the eyeliner CSS inliner, against Juice)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2018 Neon binding of the eyeliner CSS inliner, 3x to 5x faster than Juice 5 on two pages; unmaintained since 2019.

| | |
|---|---|
| **Beats** | Juice 5 (Automattic's JavaScript CSS inliner for HTML email) |
| **Claimed result** | Small HTML + CSS: Eyeliner 13,996 vs Juice 2,676 ops/sec; large HTML + CSS (Bootstrap 4 navbars example + bootstrap.min.css): 13.80 vs 4.57 ops/sec. That is 5.2x and 3.0x (derived from page data); README: '~300% faster' |
| **Workload** | Inlining CSS into a one-rule HTML page, and into Bootstrap 4's navbars example page with bootstrap.min.css |
| **Metric** | operations per second (Benchmark.js) |
| **Toolchain** | Neon 0.3.1, eyeliner from git; juice ^5.2.0; Node.js version not stated |
| **Measured** | 2018-01-29 |
| **Last commit** | 2019-09-02 |
| **Platforms** | Node.js addon (Neon 0.3) compiled on install |
| **Install** | npm install eyeliner (needs a Rust toolchain) |
| **Links** | [repository](https://github.com/dfrankland/node-eyeliner) · [documentation](https://www.npmjs.com/package/eyeliner) · [benchmark](https://github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d83b19ccccf197e/benchmark/README.md) |

## Verdict

In January 2018 eyeliner inlined a one-rule page 5.2x as fast as Juice (13,996 against 2,676 ops/sec) and Bootstrap 4's navbars example with bootstrap.min.css 3.0x as fast (13.80 against 4.57 ops/sec). The measurement is nearly nine years old, against Juice 5.2 (Juice is now on 11), and both the binding (Neon 0.3, built from source on install) and the eyeliner crate have been untouched since 2019.

**Why tier C:** First-party Benchmark.js run with the script and fixtures in the repository; no hardware, OS or Node.js version, and the numbers are from 2018.

## Use it when

- You inline CSS for large email batches and can maintain an old native build

## Skip it when

- You need a maintained inliner: css-inline (Rust, with Node and Wasm packages) covers the same job
- You cannot build Rust on npm install

## How it is fast

eyeliner parses the HTML into a kuchiki DOM (built on html5ever) and the stylesheet with a fork of Servo's CSS parser, then matches selectors and writes style attributes in Rust, while Juice builds a cheerio DOM and matches selectors in JavaScript.

## What it costs

- Source build with Neon 0.3 on every install

## Problems with the evidence

- Juice 5.2 from 2018; current Juice not measured
- No machine or Node.js version
- The README's '~300% faster' undersells the small case and roughly matches the large one

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> `eyeliner` is ~300% faster than [`juice`][juice].
>
> — [github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d…](https://github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d83b19ccccf197e/benchmark/README.md)

> Juice x 2,676 ops/sec ±3.46% (75 runs sampled) - small HTML + CSS Eyeliner x 13,996 ops/sec ±1.32% (83 runs sampled) - small HTML + CSS Fastest is Eyeliner - small HTML + CSS Juice x 4.57 ops/sec ±5.05% (16 runs sampled) - large HTML + CSS Eyeliner x 13.80 ops/sec ±1.56% (37 runs sampled) - large HTML + CSS
>
> — [github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d…](https://github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d83b19ccccf197e/benchmark/README.md)

> const largeHtml = readFileSync(resolvePath(__dirname, '../src/bootstrap/docs/4.0/examples/navbars/index.html'), { encoding: 'utf8' });
>
> — [github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d…](https://github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d83b19ccccf197e/benchmark/src/index.js)

> "juice": "^5.2.0"
>
> — [github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d…](https://github.com/dfrankland/node-eyeliner/blob/bcdbd751e13926af1e1e71b44d83b19ccccf197e/benchmark/package.json)

</details>
