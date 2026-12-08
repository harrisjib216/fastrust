# Lightning CSS (CSS parser, transformer and minifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> CSS parser, transformer and minifier in Rust (formerly @parcel/css); an independent 2022 run minified 12 stylesheets 44x faster than cssnano and 4.4x faster than esbuild.

| | |
|---|---|
| **Beats** | cssnano 5.0.15 on PostCSS (the default CSS minifier in the JavaScript ecosystem); also esbuild 0.14.11, csso 5.0.2 and clean-css 5.2.2 |
| **Claimed result** | GoalSmashers benchmark, totals over 12 stylesheets: @parcel/css 1.0.1 2580316 bytes in 119.58 ms; cssnano 2559221 bytes in 5229.28 ms; esbuild 2602326 bytes in 522.96 ms; csso 2278555 bytes in 1325.77 ms; clean-css 2588172 bytes in 1464.79 ms. tailwind.css (2380419 bytes): 86.56 ms vs cssnano 3136.25 ms and esbuild 371.86 ms; bootstrap-4.css: 8.78 ms vs 503.11 ms and 17.49 ms. That is 44x faster than cssnano and 4.4x faster than esbuild overall (derived from page data). README (one run each): bootstrap-4.css lightningcss 4.16ms, esbuild 17.199ms, cssnano 544.809ms; tailwind.css 43.368ms, 107.668ms, 2.198s |
| **Workload** | Minifying real stylesheets (960.css, animate, blueprint, bootstrap 4 and 5, font-awesome, foundation, inuit, normalize, pure, reset, tailwind) from Node.js, each tool through its JavaScript API |
| **Metric** | time per stylesheet; minified size in bytes |
| **Hardware** | Intel Core i7-7700K @ 4.20GHz |
| **OS** | Linux x64 4.4.0-19041-Microsoft (Windows Subsystem for Linux) |
| **Toolchain** | Node.js v16.13.2; @parcel/css 1.0.1 prebuilt binary |
| **Measured** | 2022-01-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; npm package with prebuilt binaries and a WASM build; CLI |
| **Install** | cargo add lightningcss |
| **Links** | [repository](https://github.com/parcel-bundler/lightningcss) · [documentation](https://docs.rs/lightningcss) · [benchmark](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html) |

## Verdict

An independent run of the GoalSmashers CSS minification benchmark (January 2022, i7-7700K) minified 12 stylesheets in 119.58 ms with @parcel/css 1.0.1 (Lightning CSS's earlier name) against 5229.28 ms for cssnano and 522.96 ms for esbuild, 44x and 4.4x faster (derived from page data), with total output 0.8% larger than cssnano's. The README's own numbers agree but are single console.time runs from February 2022. Both are nearly five years old, from version 1.0.1, and nothing newer has been published.

**Why tier B:** The GoalSmashers benchmark is run by clean-css's authors, independent of Parcel, with public code and the CPU, OS, Node.js and every tool's version stated; the README's numbers are first-party with no hardware.

## Use it when

- Minifying or transpiling CSS in a Rust build tool, or replacing cssnano/PostCSS in a JavaScript build
- You also want vendor prefixing and syntax lowering for browser targets in the same pass

## Skip it when

- Smallest output is the goal and restructuring is acceptable: csso's total was 12% smaller in the same run
- You depend on PostCSS plugins with no Lightning CSS equivalent

## How it is fast

It parses CSS with Mozilla's cssparser tokenizer into typed values for each property instead of PostCSS's generic string-based nodes, so minification works on parsed values in one pass, while cssnano is a pipeline of PostCSS plugins, each walking a tree of string-valued nodes and re-parsing the values it cares about. Output is printed once from the typed AST.

## What it costs

- Strict parser: invalid or non-standard CSS can error out where PostCSS passes it through
- Plugin system (visitor API) is younger and smaller than PostCSS's ecosystem
- MPL-2.0 license

## Problems with the evidence

- Both sources are from early 2022 (version 1.0.1 under the @parcel/css name); the crate is now at 1.0.0-alpha.72 on crates.io and nothing newer has been published
- The independent run was on Windows Subsystem for Linux (kernel 4.4.0-19041-Microsoft)
- The README numbers are one console.time call per tool, and its bench.js passes Chrome 95 targets to Lightning CSS only, which drops vendor prefixes; that is why its animate.css output is a third of the others' size
- The README says some tools in the GoalSmashers benchmark make unsafe optimisations; size comparisons are not like for like

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> clean-css - 5.2.2 clean-css (level 2) - 5.2.2 cssnano - 5.0.15 cssnano (advanced) - 5.0.15 csso - 5.0.2 csso (restructure off) - 5.0.2 esbuild - 0.14.11 @parcel/css - 1.0.1
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html)

> bootstrap-4.css - 200078 bytes 161971 bytes 111.84 ms 159896 bytes 228.21 ms 160380 bytes 503.11 ms 147131 bytes 385.31 ms 160157 bytes 167.38 ms 161962 bytes 62.29 ms 160913 bytes 17.49 ms 154436 bytes 8.78 ms
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html)

> tailwind.css - 2380419 bytes 1941795 bytes 974.56 ms 1941490 bytes 931.06 ms 1925626 bytes 3136.25 ms 1787893 bytes 3146.95 ms 1652840 bytes 719.28 ms 1944385 bytes 346.11 ms 1961295 bytes 371.86 ms 1960722 bytes 86.56 ms
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html)

> Total - 3239017 bytes 2588172 bytes 1464.79 ms 2574409 bytes 1653.3 ms 2559221 bytes 5229.28 ms 2360798 bytes 4739.16 ms 2278555 bytes 1325.77 ms 2584552 bytes 585.65 ms 2602326 bytes 522.96 ms 2580316 bytes 119.58 ms
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html)

> Date: Thu, 13 Jan 2022 19:46:58 GMT CPU: Intel(R) Core(TM) i7-7700K CPU @ 4.20GHz OS: Linux x64 4.4.0-19041-Microsoft Node.js: v16.13.2
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/docs/index.html)

> return parcelCss.transform({ filename: '', code: Buffer.from(source), minify: true }).code;
>
> — [github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42…](https://github.com/GoalSmashers/css-minification-benchmark/blob/d6c72992f42ec81f2a9d70e93a701f61ea7484b7/lib/minify.js)

> $ node bench.js bootstrap-4.css cssnano: 544.809ms 159636 bytes  esbuild: 17.199ms 160332 bytes  lightningcss: 4.16ms 143091 bytes
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/README.md)

> $ node bench.js animate.css cssnano: 283.105ms 71723 bytes  esbuild: 11.858ms 72183 bytes  lightningcss: 1.973ms 23666 bytes
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/README.md)

> $ node bench.js tailwind.css cssnano: 2.198s 1925626 bytes  esbuild: 107.668ms 1961642 bytes  lightningcss: 43.368ms 1824130 bytes
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/README.md)

> Note that some of the tools shown perform unsafe optimizations that may change the behavior of the original CSS in favor of smaller file size. Lightning CSS does not do this – the output CSS should always behave identically to the input.
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/README.md)

> targets: {     chrome: 95 << 16   }
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/bench.js)

> console.time('lightningcss');   let res = css.transform(opts);   console.timeEnd('lightningcss');
>
> — [github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492…](https://github.com/parcel-bundler/lightningcss/blob/6c0df7c432e27c7b0109492936a5798b6f30fde7/bench.js)

> parcel-css: 4.16ms
>
> — [github.com/parcel-bundler/lightningcss/blob/dcb79c3f9818857a425c64f…](https://github.com/parcel-bundler/lightningcss/blob/dcb79c3f9818857a425c64f3fe3045cd309429d9/README.md)

</details>
