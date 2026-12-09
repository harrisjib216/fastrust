# Yew (virtual-DOM Rust web framework, WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> The longest-standing Rust web framework, React-like with a virtual DOM; in the independent js-framework-benchmark it is no faster than React 19 and about 1.5x to 1.7x slower than vanilla JS.

| | |
|---|---|
| **Beats** | React 19.2 with hooks, and hand-written vanilla JavaScript, in Stefan Krause's js-framework-benchmark (keyed, Chrome 158 run) |
| **Claimed result** | Claim: high performance by minimizing DOM API calls. Weighted geometric mean of slowdown versus the fastest implementation over nine operations (lower is better): Yew 0.23 1.53 (rank 148 of 213), Yew hooks 1.78 (rank 185), vanilla JS 1.03, React 19.2 hooks 1.55, so Yew is level with React (1.01x faster) and 1.49x slower than vanilla, and Yew hooks 1.15x slower than React and 1.74x slower than vanilla (all values derived from page data). Medians in ms, Yew vs Yew hooks vs vanilla vs React: create 1,000 rows 30.8 vs 30.8 vs 20.2 vs 24.6, replace all 34.2 vs 34.5 vs 21 vs 28.4, partial update 13 vs 19.2 vs 9.4 vs 14.1, select row 4.7 vs 11.9 vs 2.3 vs 5.5, swap rows 13.6 vs 20.4 vs 10.9 vs 87.4, create 10,000 rows 324.6 vs 326.2 vs 205.4 vs 341.6, append 1,000 34.1 vs 35.7 vs 23 vs 28 (all values derived from page data). Memory after adding 1,000 rows 2.26 MB vs 2.19 vs 1.86 vs 4.39; compressed size 56.8 kB vs 57.9 vs 2.5 vs 51.4 and first paint 259.8 ms vs 276.3 vs 49.5 vs 228.9 (all values derived from page data) |
| **Workload** | js-framework-benchmark keyed implementations driving a 1,000- or 10,000-row table: create, replace, update every 10th row, select, swap two rows, remove one row, create 10,000, append 1,000 and clear; durations include rendering, measured from Chrome's trace, with 15 runs per operation. Memory, transferred size and first paint are also recorded. |
| **Metric** | median duration in ms per operation (lower is better), weighted geometric mean of slowdown versus the fastest implementation; memory in MB; size in kB; first paint in ms |
| **Hardware** | MacBook Pro 14, Apple M4, 48 GB RAM |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Chrome 158.0.8127.37 (arm64); yew 0.23.0 with the csr feature, built by wasm-pack with lto = true, codegen-units = 1 and panic = abort; rustc version not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Browsers via WebAssembly (client-side rendering), plus server-side rendering and hydration |
| **Install** | cargo add yew --features csr |
| **Links** | [repository](https://github.com/yewstack/yew) · [documentation](https://docs.rs/yew) · [benchmark](https://krausest.github.io/js-framework-benchmark/2026/chrome158.html) |

## Verdict

The README says Yew achieves high performance by minimizing DOM API calls. In the independent Chrome 158 run, Yew 0.23 is no faster than React 19.2, the JavaScript framework it models itself on: its struct-component implementation scored a weighted geometric mean of 1.53 against React's 1.55, and the function-component (hooks) version, the style Yew's docs recommend, scored 1.78, 1.15x slower than React. Both are about 1.5x to 1.7x slower than vanilla JS and near the bottom third of 213 implementations; creating 1,000 rows took 30.8 ms against React's 24.6. Yew wins only on swap rows, where React is pathologically slow, and on memory.

**Why tier B:** Independent benchmark run by a third party with the browser, machine and OS stated and the implementation's source and Cargo release profile public; medians and geometric means are recomputed from the raw per-run timings in the published results file. The rustc and wasm-pack versions used for the prebuilt bundle are not stated.

## Use it when

- You are already on Yew or want a React-style component model in Rust, and React-level runtime speed is enough.
- Memory per row matters more than speed: both Yew variants used about half React's memory after adding 1,000 rows.

## Skip it when

- You chose Rust for front-end speed: Leptos, Sycamore and Dioxus scored about 1.30 in the same run, 1.18x to 1.37x ahead of Yew.
- Creation and initial load matter: Yew created rows 1.25x slower than React and painted first later, with a slightly larger bundle.

## How it is fast

Components produce a virtual DOM tree that Yew diffs against the previous one and patches into the real DOM through web-sys, so it touches only changed nodes; keyed list reconciliation makes swaps cheap. Each DOM call still crosses the WebAssembly to JavaScript boundary, and creating and diffing virtual nodes costs as much as React's, which is why creation is slower than React here.

## What it costs

- Virtual DOM diffing means each state change re-runs the component and diffs its output, unlike fine-grained Rust frameworks.
- Ships a WebAssembly bundle (202.3 kB uncompressed here) that must download and compile before the page is interactive.

## Problems with the evidence

- results.ts rows are indexed by position in its frameworks array, counting from 0: f 206 is yew-v0.23.0-keyed, 207 yew-hooks-v0.23.0-keyed, 182 vanillajs-keyed and 122 react-hooks-v19.2.0-keyed. The published page computes the same medians and weighted geometric mean in the browser.
- React's large swap-rows time (87.4 ms) is a known weakness of its reconciler and accounts for part of React's score; Yew is ahead there but behind React on create, replace and append.
- The README claim is qualitative and names no comparison; the verdict tests it against React, the default Yew's own docs compare itself to.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> * Achieves high performance by minimizing DOM API calls for each page render and by making it easy to offload processing to background web workers.
>
> — [github.com/yewstack/yew/blob/5ee55894001d8671f10f5019bada02fe544008…](https://github.com/yewstack/yew/blob/5ee55894001d8671f10f5019bada02fe54400861/README.md)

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

</details>
