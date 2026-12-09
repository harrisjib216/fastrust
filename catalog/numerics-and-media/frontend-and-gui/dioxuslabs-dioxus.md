# Dioxus (React-like Rust UI framework, web renderer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> React-like Rust UI framework; on the web it is level with Leptos and about 1.2x faster than React 19 on DOM updates, but in the benchmark app its bundle is 2.2x React's and first paint 2.3x slower.

| | |
|---|---|
| **Beats** | React 19.2 with hooks, and hand-written vanilla JavaScript, in Stefan Krause's js-framework-benchmark (keyed, Chrome 158 run) |
| **Claimed result** | Claims: actually faster than Leptos, and a hello world at about 50kb, comparable to React. Weighted geometric mean of slowdown versus the fastest implementation over nine operations (lower is better): Dioxus 0.7.2 1.297, Leptos 0.7.0 1.303, vanilla JS 1.03, React 19.2 hooks 1.55, so Dioxus is level with Leptos (0.5% ahead), 1.20x faster than React and 1.26x slower than vanilla (all values derived from page data). Medians in ms, Dioxus vs vanilla vs React: create 1,000 rows 23.4 vs 20.2 vs 24.6, partial update 11.6 vs 9.4 vs 14.1, select row 3 vs 2.3 vs 5.5, swap rows 14.3 vs 10.9 vs 87.4, create 10,000 rows 259.3 vs 205.4 vs 341.6, clear 15.2 vs 8.5 vs 16.4 (all values derived from page data). Memory after adding 1,000 rows 2.08 MB vs 1.86 vs 4.39 but after five create/clear cycles 1.98 vs 0.65 vs 1.95; compressed size 114.9 kB vs 2.5 vs 51.4 (Leptos 48.8) and first paint 535.5 ms vs 49.5 vs 228.9 (all values derived from page data) |
| **Workload** | js-framework-benchmark keyed implementations driving a 1,000- or 10,000-row table: create, replace, update every 10th row, select, swap two rows, remove one row, create 10,000, append 1,000 and clear; durations include rendering, measured from Chrome's trace, with 15 runs per operation. Memory, transferred size and first paint are also recorded. |
| **Metric** | median duration in ms per operation (lower is better), weighted geometric mean of slowdown versus the fastest implementation; memory in MB; size in kB; first paint in ms |
| **Hardware** | MacBook Pro 14, Apple M4, 48 GB RAM |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Chrome 158.0.8127.37 (arm64); dioxus and dioxus-web 0.7.2 built with trunk, opt-level = 3, lto = true, codegen-units = 1, panic = abort; rustc version not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Web (WebAssembly), desktop and mobile through a system webview, experimental native renderers; server-side rendering |
| **Install** | cargo add dioxus --features web (and cargo install dioxus-cli for dx serve and dx bundle) |
| **Links** | [repository](https://github.com/DioxusLabs/dioxus) · [documentation](https://docs.rs/dioxus) · [benchmark](https://krausest.github.io/js-framework-benchmark/2026/chrome158.html) |

## Verdict

From March to December 2024 the README said Dioxus's virtual DOM was actually faster than Leptos, citing the Chrome 123 run; the English README dropped that, but the Japanese and other translations still carry it. In the independent Chrome 158 run, Dioxus 0.7.2 and Leptos 0.7.0 are level (weighted geometric mean 1.30 each), and Dioxus is about 1.20x faster than React 19.2 on DOM operations while 1.26x slower than vanilla JS. Its other web claim, a hello world of about 50 kB comparable to React, does not carry over to this small table app: 114.9 kB compressed against React's 51.4 kB, with first paint 2.3x slower.

**Why tier B:** Independent benchmark run by a third party with the browser, machine and OS stated and the implementation's source and Cargo release profile public; medians and geometric means are recomputed from the raw per-run timings in the published results file. The rustc and dioxus-cli versions used for the prebuilt bundle are not stated.

## Use it when

- You want one Rust codebase for web, desktop and mobile with a React-style component model, and DOM update speed at or above React's.
- Your app does frequent list reorders or partial updates, where Dioxus's times are far ahead of React's.

## Skip it when

- Bundle size and first paint matter: in this app Dioxus shipped 114.9 kB compressed and painted first at 535.5 ms, against 48.8 kB and 232.6 ms for Leptos and 51.4 kB and 228.9 ms for React.
- You need the fastest DOM updates: JavaScript frameworks such as Solid, Svelte and Vue Vapor scored 1.11 to 1.18 in the same run against Dioxus's 1.30.

## How it is fast

rsx! templates are compiled so the static parts of each element tree are created once and cloned, and the virtual DOM only diffs the dynamic slots; keyed list diffing then avoids React's costly node moves on swaps. Edits are batched into a compact mutation stream applied by a small JavaScript interpreter, which keeps wasm-to-DOM call overhead down.

## What it costs

- A larger WebAssembly payload than Leptos or Sycamore for the same app.
- Re-rendering whole components and diffing costs more than fine-grained signals in theory, though in this benchmark the difference with Leptos is within noise.

## Problems with the evidence

- The Chrome 123 table the old claim linked is a client-rendered page whose numbers can't be read without running it; the Chrome 158 results recomputed here test newer versions of both frameworks.
- results.ts rows are indexed by position in its frameworks array, counting from 0: f 24 is dioxus-v0.7.2-keyed, 67 leptos-v0.7.0-keyed, 182 vanillajs-keyed and 122 react-hooks-v19.2.0-keyed. The published page computes the same medians and weighted geometric mean in the browser.
- The README's 50 kB figure is for a minimal hello world built with size-focused settings (the tiny-dioxus project), not for an app like this one; the gap here may shrink with wasm-opt and size-oriented profiles.
- The benchmark tests Dioxus 0.7.2; the current release is 0.7.10 and 0.8 is in alpha.
- Dioxus's memory after five create/clear cycles (1.98 MB) is about twice Leptos's (0.99 MB) and Sycamore's (0.81 MB) and level with React's (1.95 MB).

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> While in theory signals are more efficient, in practice, Dioxus' VirtualDom performs little-to-no actual diffing (thanks to our [block-dom inspired templates](https://dioxuslabs.com/blog/templates-diffing)) and is [actually faster than Leptos](https://krausest.github.io/js-framework-benchmark/2024/table_chrome_123.0.6312.59.html).
>
> — [github.com/DioxusLabs/dioxus/blob/5bfdc039db0c603430f9837d7d1c419e1…](https://github.com/DioxusLabs/dioxus/blob/5bfdc039db0c603430f9837d7d1c419e18bcf44c/README.md)

> 実際にはLeptosよりも高速です](https://krausest.github.io/js-framework-benchmark/2024/table_chrome_123.0.6312.59.html)
>
> — [github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1…](https://github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1b25b10a/notes/translations/ja-jp/README.md)

> <li>Simple "hello world" at about 50kb, comparable to React</li>
>
> — [github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1…](https://github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1b25b10a/README.md)

> Build WebApps weighing [less than 50kb](https://github.com/ealmloff/tiny-dioxus/) and desktop/mobile apps less than 5mb.
>
> — [github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1…](https://github.com/DioxusLabs/dioxus/blob/db54dff31d768eb3af007cdd50a3380f1b25b10a/README.md)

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

> {"name":"dioxus-v0.7.2-keyed","dir":"keyed/dioxus","keyed":true,"issues":[1139],"language":"Rust","frameworkHomeURL":"https://dioxuslabs.com/"}
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

> {"f":24,"b":[{"b":0,"v":{"total":[23.5,23.8,23.4,23.2,23.8,23.6,23.2,23.5,23.3,23.4,23.2,23.1,23.2,23.2,23.4],"script":[4.9,4.9,4.9,5,5,5.2,4.9,5,4.9,4.9,4.9,4.9,4.9,4.9,5],"paint":[18.2,18.4,18.1,17.9,18.4,17.8,17.9,18.1,18,18.2,17.9,17.9,17.9,18,18.1]}},{"b":1,"v":{"total":[26.7,27.1,26.8,27,26.8,26.9,26.9,26.9,26.7,27.4,27,27,26.9,26.9,26.7],"script":[8.4,8.6,8.6,8.5,8.5,8.5,8.4,8.5,8.5,8.6,8.4…
>
> — [github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee772…](https://github.com/krausest/js-framework-benchmark/blob/e18468299ade0fee7724ca2bc807faf7a191084e/webdriver-ts-results/src/results.ts)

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

</details>
