# oxc_minifier (JavaScript minifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Oxc's JavaScript minifier; an independent benchmark ran it 3.4x-4.7x faster than swc's minifier on 12 real bundles with output within about 1.7% of swc's size.

| | |
|---|---|
| **Beats** | SWC's minifier (swc_ecma_minifier), called through @swc/core 1.16.22 with compress and mangle on; terser 5.51.2 as the JavaScript-ecosystem default |
| **Claimed result** | Minification time (average of 5 runs), oxc-minify vs @swc/core: react 3 ms vs 11 ms, moment 7 ms vs 30 ms, jquery 11 ms vs 46 ms, vue 14 ms vs 60 ms, lodash 11 ms vs 52 ms, d3 38 ms vs 158 ms, terser 35 ms vs 138 ms, three 63 ms vs 224 ms, victory 74 ms vs 324 ms, echarts 141 ms vs 643 ms, antd 197 ms vs 756 ms, typescript 459 ms vs 1,543 ms; 3.4x to 4.7x faster (derived from page data). Minzipped size: 8.29 KB vs 8.19 KB on react, 121.88 KB vs 123.28 KB on terser, 846.30 KB vs 859.03 KB on typescript. terser took 252 ms on react and 5,999 ms on echarts |
| **Workload** | Minifying 12 published npm bundles from react 17 (72 KB) to typescript 4.9.5 (10.95 MB) with default compress and mangle, sourcemaps and comments off; each minifier in its own Node.js process, output validated by running the artifact's test before and after. |
| **Metric** | time (mean of 5 runs); minified and minzipped size |
| **Hardware** | GitHub Actions ubuntu-latest runner (CPU not stated) |
| **OS** | Linux (ubuntu-latest) |
| **Toolchain** | Node.js v26.13.0; oxc-minify 0.159.0 and @swc/core 1.16.22 prebuilt npm binaries |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; also published to npm as oxc-minify and used by default in Rolldown |
| **Install** | cargo add oxc --features minifier,codegen |
| **Links** | [repository](https://github.com/oxc-project/oxc) · [documentation](https://docs.rs/oxc_minifier) · [benchmark](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md) |

## Verdict

In privatenumber's independent minification benchmark (November 2026), oxc-minify 0.159.0 was faster than @swc/core on all 12 artifacts, 3.4x to 4.7x (derived from page data), with minzipped output within about 1.7% of swc's either way. oxc was also the fastest of all minifiers on the five smallest artifacts; on larger ones cminify, bun or @tdewolff/minify were faster, but with larger output.

**Why tier B:** Independent of both oxc and swc: a third-party benchmark that runs every minifier in CI on GitHub Actions ubuntu-latest with public code and pinned versions; the runner's CPU is not stated.

## Use it when

- Production builds of large JavaScript bundles where minification time dominates, particularly with Rolldown, which uses it by default
- You want swc-class output size at a fraction of the time

## Skip it when

- Every last byte matters: swc, terser or uglify-js produced slightly smaller minzipped output on several artifacts (react, moment, jquery, vue, three)
- Your code breaks the assumptions Oxc's minifier documents for its optimisations; check the Assumptions page on oxc.rs before switching

## How it is fast

The minifier runs on the same arena-allocated AST the Oxc parser produces and reuses the scope tree from Oxc's semantic pass for name mangling, so no separate analysis structures are built; compression is a set of peephole and dead-code passes over that AST, and the result is printed by oxc_codegen. Comparatively little of this is documented as a performance design, so the benchmark is the evidence rather than a known mechanism.

## What it costs

- The minifier makes assumptions about the input (documented on oxc.rs) to enable more optimisations; code that violates them can change behaviour
- oxc crates are at 0.x with frequent breaking API changes

## Problems with the evidence

- Measured through the npm packages in Node.js, so NAPI call and string-copy overhead is included for both; the Rust crates were not timed directly
- The harness calls oxc-minify's minifySync but @swc/core's async minify, which runs on a worker thread and may add some overhead to swc's times
- One shared CI runner with unstated CPU; times are means of 5 runs, so the 3 ms and 7 ms results for small files have coarse resolution
- Faster native minifiers exist for large files: cminify, bun and @tdewolff/minify beat oxc on time for the larger artifacts, with larger output

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> | [oxc-minify](https://github.com/oxc-project/oxc) | [0.159.0](https://www.npmjs.com/package/oxc-minify/v/0.159.0) | 2026-11-16 | | [@swc/core](https://github.com/swc-project/swc) | [1.16.22](https://www.npmjs.com/package/@swc/core/v/1.16.22) | 2026-11-05 |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> on Nov 20, 2026
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> - Each minifier is executed in its own process with a 10s timeout for the whole run, including validation - Artifact integrity is verified by a test before and after minification - Each minifier is minimally configured (sourcemaps & comments disabled), comparing out-of-the-box experience
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> How long minification took (average of 5 runs).
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-68% </sup>`22.82 KB` | <sup>-58% </sup>`8.19 KB` | <sup>*4.4x* </sup>`11 ms` | | 2. oxc-minify | <sup>-68% </sup>`23.07 KB` | <sup>-57% </sup>`8.29 KB` | __<sup>🏆 </sup>`3 ms`__ | | 3. terser | <sup>-68% </sup>`23.05 KB` | <sup>-57% </sup>`8.26 KB` |…
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-66% </sup>`58.36 KB` | <sup>-48% </sup>`18.74 KB` | <sup>*4.3x* </sup>`30 ms` | | 2. oxc-minify | <sup>-66% </sup>`58.70 KB` | <sup>-48% </sup>`18.80 KB` | __<sup>🏆 </sup>`7 ms`__ |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-69% </sup>`89.16 KB` | __<sup>🏆-63% </sup>`30.86 KB`__ | <sup>*4.2x* </sup>`46 ms` | | 2. oxc-minify | <sup>-69% </sup>`89.11 KB` | <sup>-63% </sup>`30.89 KB` | __<sup>🏆 </sup>`11 ms`__ |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-66% </sup>`115.53 KB` | __<sup>🏆-52% </sup>`42.72 KB`__ | <sup>*4.2x* </sup>`60 ms` | | 2. oxc-minify | <sup>-66% </sup>`116.83 KB` | <sup>-52% </sup>`43.19 KB` | __<sup>🏆 </sup>`14 ms`__ |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. oxc-minify | <sup>-87% </sup>`69.88 KB` | <sup>-74% </sup>`25.21 KB` | __<sup>🏆 </sup>`11 ms`__ | | 2. @swc/core | <sup>-87% </sup>`69.83 KB` | <sup>-74% </sup>`25.26 KB` | <sup>*4.6x* </sup>`52 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-52% </sup>`265.02 KB` | <sup>-33% </sup>`87.39 KB` | <sup>*6.2x* </sup>`158 ms` | | 2. oxc-minify | <sup>-52% </sup>`266.22 KB` | <sup>-32% </sup>`88.75 KB` | <sup>*1.5x* </sup>`38 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. oxc-minify | __<sup>🏆-57% </sup>`438.88 KB`__ | __<sup>🏆-37% </sup>`121.88 KB`__ | <sup>*1.3x* </sup>`35 ms` | | 2. @swc/core | <sup>-55% </sup>`455.42 KB` | <sup>-36% </sup>`123.28 KB` | <sup>*5.3x* </sup>`138 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-48% </sup>`642.66 KB` | __<sup>🏆-36% </sup>`158.70 KB`__ | <sup>*7.1x* </sup>`224 ms` | | 2. oxc-minify | <sup>-49% </sup>`641.73 KB` | <sup>-36% </sup>`159.37 KB` | <sup>*2.0x* </sup>`63 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. @swc/core | <sup>-67% </sup>`705.89 KB` | <sup>-49% </sup>`157.70 KB` | <sup>*7.3x* </sup>`324 ms` | | 2. oxc-minify | <sup>-67% </sup>`710.05 KB` | <sup>-48% </sup>`160.35 KB` | <sup>*1.7x* </sup>`74 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. oxc-minify | <sup>-69% </sup>`1.00 MB` | <sup>-53% </sup>`322.69 KB` | <sup>*2.2x* </sup>`141 ms` | | 2. @swc/core | __<sup>🏆-69% </sup>`993.61 KB`__ | __<sup>🏆-53% </sup>`321.03 KB`__ | <sup>*9.9x* </sup>`643 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 8. terser | <sup>-69% </sup>`998.45 KB` | <sup>-53% </sup>`321.56 KB` | <sup>*92x* </sup>`5,999 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. oxc-minify | __<sup>🏆-68% </sup>`2.12 MB`__ | __<sup>🏆-45% </sup>`450.94 KB`__ | <sup>*2.5x* </sup>`197 ms` | | 2. @swc/core | <sup>-68% </sup>`2.15 MB` | <sup>-45% </sup>`452.47 KB` | <sup>*9.6x* </sup>`756 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 1. oxc-minify | <sup>-70% </sup>`3.32 MB` | __<sup>🏆-55% </sup>`846.30 KB`__ | <sup>*3.8x* </sup>`459 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> | 3. @swc/core | __<sup>🏆-70% </sup>`3.31 MB`__ | <sup>-54% </sup>`859.03 KB` | <sup>*13x* </sup>`1,543 ms` |
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/README.md)

> // async version spawns a thread, which can be slower 			const minified = minifySync(filePath, code);
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/packages/minifiers/minifiers/oxc-minify.ts)

> const minified = await minify(code, { 				compress: true, 				mangle: true, 				sourceMap: false, 			});
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/packages/minifiers/minifiers/swc.ts)

> runs-on: ubuntu-latest
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/.github/workflows/benchmark.yml)

> v26.13.0
>
> — [github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8…](https://github.com/privatenumber/minification-benchmarks/blob/141209bf2ccc8a146265f8b7e4b2f2104b063e6b/.nvmrc)

</details>
