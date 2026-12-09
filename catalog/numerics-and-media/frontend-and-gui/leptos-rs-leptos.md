# Leptos (fine-grained reactive web framework, WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust web framework with fine-grained signals compiled to WebAssembly; in the independent js-framework-benchmark it beats React 19 by about 1.2x and Yew by up to 1.4x, but trails vanilla JS by 1.27x.

| | |
|---|---|
| **Beats** | React 19.2 with hooks, and hand-written vanilla JavaScript, in Stefan Krause's js-framework-benchmark (keyed, Chrome 158 run) |
| **Claimed result** | Claim: extremely performant with minimal overhead, and much faster at both creating and updating the UI than Yew. Weighted geometric mean of slowdown versus the fastest implementation over nine operations (lower is better): Leptos 0.7.0 1.30, vanilla JS 1.03, React 19.2 hooks 1.55, Yew 0.23 1.53, Yew hooks 1.78, so Leptos is 1.27x slower than vanilla, 1.19x faster than React (1.12x without swap rows) and 1.18x to 1.37x faster than Yew (all values derived from page data). Medians in ms, Leptos vs vanilla vs React: create 1,000 rows 24.8 vs 20.2 vs 24.6, replace all 28.6 vs 21 vs 28.4, partial update 11.3 vs 9.4 vs 14.1, select row 3 vs 2.3 vs 5.5, swap rows 12.2 vs 10.9 vs 87.4, create 10,000 rows 261.9 vs 205.4 vs 341.6, clear 14.9 vs 8.5 vs 16.4; Yew creates 1,000 rows in 30.8 and 10,000 in 324.6 (all values derived from page data). Memory after adding 1,000 rows 2.63 MB vs 1.86 vs 4.39; compressed size 48.8 kB vs 2.5 vs 51.4 and first paint 232.6 ms vs 49.5 vs 228.9 (all values derived from page data) |
| **Workload** | js-framework-benchmark keyed implementations driving a 1,000- or 10,000-row table: create, replace, update every 10th row, select, swap two rows, remove one row, create 10,000, append 1,000 and clear; durations include rendering, measured from Chrome's trace, with 15 runs per operation and CPU throttling on some. Memory after load and after operations, transferred size and first paint are also recorded. |
| **Metric** | median duration in ms per operation (lower is better), weighted geometric mean of slowdown versus the fastest implementation; memory in MB; size in kB |
| **Hardware** | MacBook Pro 14, Apple M4, 48 GB RAM |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Chrome 158.0.8127.37 (arm64); Leptos 0.7.0 with features csr, nightly and delegation, built by wasm-pack with lto = true, codegen-units = 1 and panic = abort; rustc version not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Browsers via WebAssembly (client-side rendering), plus server-side rendering and hydration on any Rust server target |
| **Install** | cargo add leptos --features csr |
| **Links** | [repository](https://github.com/leptos-rs/leptos) · [documentation](https://docs.rs/leptos) · [benchmark](https://krausest.github.io/js-framework-benchmark/2026/chrome158.html) |

## Verdict

The README claims extremely performant code and that Leptos is much faster than Yew at creating and updating the UI. In the independent js-framework-benchmark Chrome 158 run, Leptos 0.7.0 scored 1.30 on the weighted geometric mean of nine DOM operations against 1.53 for Yew 0.23 and 1.78 for Yew's hooks variant, and 1.55 for React 19.2: about 1.19x faster than React overall and 1.12x with React's pathological swap-rows case left out. It is still 1.27x slower than vanilla JS, mid-table (104th of 213), and level with React on creating 1,000 rows and on bundle size and first paint.

**Why tier B:** Independent benchmark run by a third party with the browser, machine and OS stated and every implementation's source and Cargo release profile public; medians and geometric means here are recomputed from the raw per-run timings in the published results file. The rustc and wasm-bindgen versions used for the prebuilt bundle are not stated.

## Use it when

- You want to write a browser UI in Rust and share types and server functions with a Rust backend, and you need performance at least as good as React's.
- Your UI updates small parts of large lists or tables often: Leptos's partial update, select and swap times are well ahead of React's.

## Skip it when

- Page-load time on slow networks matters most: its WebAssembly bundle and first paint are on par with React and about 20x and 5x those of vanilla JS or Solid-class JavaScript frameworks.
- Raw DOM speed is the goal: Solid, Svelte and Vue Vapor (1.11 to 1.18) scored better than every Rust framework in the same run.

## How it is fast

Components run once and wire signals straight to the DOM nodes they affect, so an update touches only the text node or attribute that changed instead of re-running a component and diffing a virtual DOM; that is where it pulls ahead of React and Yew on partial update, select and swap. Creation goes through wasm-bindgen calls into the DOM, which is why creating rows costs about the same as React and more than vanilla JS.

## What it costs

- A WebAssembly bundle (189.6 kB uncompressed here) has to download and compile before the page is interactive; server-side rendering with hydration mitigates this.
- Fine-grained reactivity requires using Leptos's own control-flow components and signal accessors; plain Rust if and for in views lose reactivity.

## Problems with the evidence

- The benchmark tests Leptos 0.7.0; the current release is 0.8.23 and 0.9 is in release candidates, so the numbers may not reflect today's Leptos.
- results.ts rows are indexed by position in its frameworks array, counting from 0: f 67 is leptos-v0.7.0-keyed, 182 vanillajs-keyed, 122 react-hooks-v19.2.0-keyed, 206 yew and 207 yew-hooks. The published page is an interactive app that computes the same medians and weighted geometric mean in the browser; the figures here were recomputed from that file and match its method (median, weights from Common.ts).
- React's large swap-rows time (87.4 ms vs 12.2) comes from its list reconciliation moving many nodes; without that row React's geometric mean is 1.47 against Leptos's 1.31.
- The Rust implementations carry the benchmark's note that they don't pass a strict Content Security Policy (issue 1139).
- A hand-written wasm-bindgen implementation scored 1.09 in the same run, so most of the gap to vanilla JS is framework overhead rather than WebAssembly itself.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> This allows for extremely performant code with minimal overhead: when a reactive signal’s value changes, it can update a single text node, toggle a single class, or remove an element from the DOM without any other code running. (So, no virtual DOM overhead!)
>
> — [github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab46…](https://github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab4677ef7c/README.md)

> - **Performance:** This has huge performance implications: Leptos is simply much faster at both creating and updating the UI than Yew is.
>
> — [github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab46…](https://github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab4677ef7c/README.md)

> Leptos tends to prioritize holistic web performance (streaming HTML rendering, smaller WASM binary sizes, etc.)
>
> — [github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab46…](https://github.com/leptos-rs/leptos/blob/2dfaea9056f7d7267083d6b8a0f077ab4677ef7c/README.md)

>   const version = "Chrome 158.0.8127.37";
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/App.tsx)

> <dt>Hardware</dt>                   <dd>MacBook Pro 14 · M4, 14/20 cores · 48 GB RAM</dd>
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/App.tsx)

> <dt>Operating system</dt>                   <dd>OSX 26.6.2</dd>
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/App.tsx)

> {"id":"01_run1k","label":"create rows","description":"creating 1,000 rows. (5 warmup runs).","type":0},{"id":"02_replace1k","label":"replace all rows","description":"updating all 1,000 rows. (5 warmup runs).","type":0},{"id":"03_update10th1k_x16","label":"partial update","description":"updating every 10th row for 1,000 row. (3 warmup runs). 4 x CPU slowdown.","type":0},{"id":"04_select1k","label":…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> benchmarkWeights = [         0.64280248137063, 0.5607178150466176, 0.5643800750716564, 0.1925635870170522, 0.13200612879341714,         0.5277091212292658, 0.5644449600965534, 0.5508359820582848, 0.4225836631419211,       ];
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/Common.ts)

> {"name":"leptos-v0.7.0-keyed","dir":"keyed/leptos","keyed":true,"issues":[1139],"language":"Rust","frameworkHomeURL":"https://github.com/leptos-rs/leptos"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":67,"b":[{"b":0,"v":{"total":[24.9,25.8,24.8,25,24.7,24.8,24.6,25.1,24.7,24.8,24.7,24.9,24.6,24.9,24.7],"script":[6.3,6.8,6.4,6.4,6.3,6.2,6.3,6.5,6.3,6.3,6.4,6.3,6.3,6.3,6.2],"paint":[18,18.5,17.9,18,17.9,18.1,17.8,18,17.8,17.9,17.8,18.1,17.8,18.1,18]}},{"b":1,"v":{"total":[28.5,28.3,28.7,28.7,28.6,28.8,28.8,29,28.5,28.7,28.6,28.2,28.4,28.6,28.6],"script":[10,10.1,10.2,10.3,10.3,10.3,10.2,10.4…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"name":"vanillajs-keyed","dir":"keyed/vanillajs","keyed":true,"issues":[772],"language":"JavaScript","frameworkHomeURL":""}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":182,"b":[{"b":0,"v":{"total":[20.3,20.4,20.5,20.2,20,19.9,19.9,20,20.3,19.9,20.2,20.4,20.4,20.1,20.1],"script":[1.6,1.7,1.6,1.6,1.6,1.6,1.6,1.6,1.7,1.6,1.6,1.6,1.6,1.6,1.6],"paint":[18.3,18.4,18.5,18.2,18,17.9,17.9,18,18.3,18,18.2,18.4,18.4,18.1,18.1]}},{"b":1,"v":{"total":[21.1,21.4,20.9,21.2,21.4,21.1,20.9,20.8,21.3,21,21,21,20.8,20.9,21.6],"script":[3.1,3.1,3.1,3.1,3.2,3.1,3,3.1,3.2,3.1,3.…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"name":"react-hooks-v19.2.0-keyed","dir":"keyed/react-hooks","keyed":true,"language":"JavaScript","frameworkHomeURL":"https://reactjs.org/"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":122,"b":[{"b":0,"v":{"total":[24.5,22.9,24.9,25,24.9,24.6,22.7,24.7,22.9,24.8,23.2,23,24.9,22.9,24.6],"script":[6.3,5.8,6.6,6.3,6.6,6.2,5.6,6.3,5.6,6.5,6.1,6,6.5,5.8,6.4],"paint":[17.6,16.6,17.7,18.1,17.8,17.9,16.6,17.8,16.7,17.8,16.6,16.4,17.8,16.5,17.7]}},{"b":1,"v":{"total":[29.7,28.3,29.1,29.3,28.9,27.2,28.4,29.3,28.8,29.5,28.4,28.2,28.1,28.4,28.3],"script":[11.2,10.3,11.2,11.4,11.1,10,10…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"name":"yew-v0.23.0-keyed","dir":"keyed/yew","keyed":true,"issues":[1139],"language":"Rust","frameworkHomeURL":"https://yew.rs/"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":206,"b":[{"b":0,"v":{"total":[30.8,31.1,31,30.5,30.2,30.8,30.6,30.3,30.7,30.6,30.7,30.9,30.9,30.9,30.8],"script":[12.2,12,12.3,12,11.7,12.1,12,12,12.3,12.1,12,12.4,12.4,12.2,12.3],"paint":[18,18.5,18.1,17.9,17.9,18.1,18,17.8,17.9,18,18.1,18,18,18.1,17.9]}},{"b":1,"v":{"total":[34.9,34.2,34.7,34.5,33.8,34.4,34.2,33.5,34.2,34.2,34.4,34.1,34,34.4,34.8],"script":[16.7,16.2,16.5,16.6,16.1,16.6,16.…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"name":"yew-hooks-v0.23.0-keyed","dir":"keyed/yew-hooks","keyed":true,"issues":[1139],"language":"Rust","frameworkHomeURL":"https://yew.rs/"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":207,"b":[{"b":0,"v":{"total":[31.1,31.2,30.6,31,30.6,30.7,31.1,30.7,30.8,31.1,30.8,31.1,30.6,30.8,30.7],"script":[12.5,12,12.2,12.4,12,12.1,12.5,12.1,12.2,12.5,12.2,12.2,12.2,12.2,12.2],"paint":[18,18.5,17.8,18.1,18,18,18,18,18,18,18,18.3,17.8,18,17.9]}},{"b":1,"v":{"total":[34.6,34.5,34.3,36.1,34.1,34.8,34.6,34.6,34.3,34.1,34.6,34.2,34.5,34.4,34.2],"script":[16.5,16.4,16.2,17.3,16.2,16.4,16.…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

</details>
