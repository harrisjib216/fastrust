# Sycamore (fine-grained reactive web framework, WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust web framework with fine-grained signals compiled to WebAssembly; about 1.2x faster than React 19 in the independent js-framework-benchmark, with less memory, but 1.26x behind vanilla JS.

| | |
|---|---|
| **Beats** | React 19.2 with hooks, and hand-written vanilla JavaScript, in Stefan Krause's js-framework-benchmark (keyed, Chrome 158 run) |
| **Claimed result** | Claim: Lightning Speed, full control over performance via WebAssembly. Weighted geometric mean of slowdown versus the fastest implementation over nine operations (lower is better): Sycamore 0.9.0-beta.2 1.30 (rank 102 of 213), vanilla JS 1.03, React 19.2 hooks 1.55, so Sycamore is 1.19x faster than React (1.13x without swap rows) and 1.26x slower than vanilla (all values derived from page data). Medians in ms, Sycamore vs vanilla vs React: create 1,000 rows 24.5 vs 20.2 vs 24.6, replace all 28.5 vs 21 vs 28.4, partial update 11.7 vs 9.4 vs 14.1, select row 5.5 vs 2.3 vs 5.5, swap rows 12.2 vs 10.9 vs 87.4, create 10,000 rows 255.5 vs 205.4 vs 341.6, clear 10.9 vs 8.5 vs 16.4 (all values derived from page data). Memory after adding 1,000 rows 2.09 MB vs 1.86 vs 4.39 and after five create/clear cycles 0.81 vs 0.65 vs 1.95; compressed size 47.2 kB vs 2.5 vs 51.4 and first paint 219.3 ms vs 49.5 vs 228.9 (all values derived from page data) |
| **Workload** | js-framework-benchmark keyed implementations driving a 1,000- or 10,000-row table: create, replace, update every 10th row, select, swap two rows, remove one row, create 10,000, append 1,000 and clear; durations include rendering, measured from Chrome's trace, with 15 runs per operation. Memory, transferred size and first paint are also recorded. |
| **Metric** | median duration in ms per operation (lower is better), weighted geometric mean of slowdown versus the fastest implementation; memory in MB; size in kB; first paint in ms |
| **Hardware** | MacBook Pro 14, Apple M4, 48 GB RAM |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Chrome 158.0.8127.37 (arm64); sycamore 0.9.0-beta.2 and wasm-bindgen 0.2.87, built by wasm-pack with lto = true, codegen-units = 1 and panic = abort; rustc version not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Browsers via WebAssembly (client-side rendering), plus server-side rendering and hydration |
| **Install** | cargo add sycamore |
| **Links** | [repository](https://github.com/sycamore-rs/sycamore) · [documentation](https://docs.rs/sycamore) · [benchmark](https://krausest.github.io/js-framework-benchmark/2026/chrome158.html) |

## Verdict

The README promises lightning speed. In the independent Chrome 158 run, Sycamore scored a weighted geometric mean of 1.30 over nine DOM operations against React 19.2's 1.55, about 1.19x faster, with the lowest memory use of the Rust frameworks and a slightly smaller bundle and earlier first paint than React. Lightning is generous, though: it is 1.26x slower than vanilla JS, mid-table at 102nd of 213, and behind JavaScript signal frameworks such as Solid and Svelte.

**Why tier B:** Independent benchmark run by a third party with the browser, machine and OS stated and the implementation's source and Cargo release profile public; medians and geometric means are recomputed from the raw per-run timings in the published results file. The benchmark still pins 0.9.0-beta.2 from 2024, and the rustc version is not stated.

## Use it when

- You want a lightweight Rust front end with React-beating update speed and low memory, and do not need Leptos's full-stack features.
- Your UI frequently updates or reorders parts of large lists.

## Skip it when

- You need the fastest possible DOM work or the smallest first load: vanilla JS and Solid-class JavaScript frameworks were 1.15x to 1.26x faster and shipped bundles a tenth the size or less.
- You need a large ecosystem: Leptos and Dioxus have more libraries and active contributors for similar runtime speed.

## How it is fast

Components run once and subscribe individual DOM nodes to the signals they read, so an update changes only the affected text or attribute with no virtual DOM diff; keyed lists move existing nodes rather than rebuilding them. Static view parts are built from templates, keeping wasm-to-DOM calls down.

## What it costs

- A WebAssembly bundle (157.5 kB uncompressed here) has to download and compile before the page is interactive.
- Fine-grained reactivity means using Sycamore's signal types and view control-flow components rather than plain Rust if and for.

## Problems with the evidence

- The benchmark still uses 0.9.0-beta.2 from 2024; the current release is 0.9.4 and 0.10 is in beta.
- results.ts rows are indexed by position in its frameworks array, counting from 0: f 171 is sycamore-v0.9.0-beta.2-keyed, 182 vanillajs-keyed and 122 react-hooks-v19.2.0-keyed. The published page computes the same medians and weighted geometric mean in the browser.
- React's swap-rows time (87.4 ms vs 12.2) comes from its reconciler moving many nodes; with that operation left out Sycamore's lead over React narrows to 1.13x.
- Select row (5.5 ms) is level with React and 2.4x vanilla's, an outlier among fine-grained frameworks (Leptos 3).

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> - **Lightning Speed**: Sycamore harnesses the full power of [Rust](https://www.rust-lang.org/) via   [WebAssembly](https://webassembly.org/), giving you full control over performance.
>
> — [github.com/sycamore-rs/sycamore/blob/7be98566c6d0cfd34c29758cb8cfa7…](https://github.com/sycamore-rs/sycamore/blob/7be98566c6d0cfd34c29758cb8cfa7cfe45f644d/README.md)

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

> {"name":"sycamore-v0.9.0-beta.2-keyed","dir":"keyed/sycamore","keyed":true,"issues":[1139],"language":"Rust","frameworkHomeURL":"https://sycamore-rs.netlify.app/"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":171,"b":[{"b":0,"v":{"total":[24.5,24.9,24.7,24.7,24.4,24.8,24.7,24.4,24.2,24.6,24.3,24.4,24.4,24.5,24.4],"script":[5.9,6,5.9,6,5.9,6,5.9,5.7,5.7,6,5.8,5.9,5.7,6,5.7],"paint":[18.1,18.4,18.3,18.1,18,18.2,18.2,18.2,18,18,17.9,18,18.2,17.9,18.1]}},{"b":1,"v":{"total":[28.5,28.6,28.5,28.5,28.5,28.1,28.4,28.6,28.5,28.2,28.6,28.6,28.2,28.7,28.3],"script":[10.3,10.3,10.3,10.2,10,10,10.2,10.4,10.2,1…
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
