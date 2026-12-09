# fervid (Vue SFC compiler in Rust, @fervid/napi)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (SWC-based) with napi-rs bindings` · `Apache-2.0` · 🟢 active

> Alpha Vue single-file-component compiler in Rust; about 6.8x faster than @vue/compiler-sfc single-threaded in its own 2023 benchmark, with the 63x headline coming from 23 threads.

| | |
|---|---|
| **Beats** | @vue/compiler-sfc 3.3.8 (Vue's official JavaScript single-file-component compiler: parse plus compileScript with inlineTemplate) |
| **Claimed result** | One test component, AMD Ryzen 9 7900X: @vue/compiler-sfc 954 ops/s; @fervid/napi sync 6 464 ops/s (about 6.8x, derived from page data); async with 4 threads 11 624 ops/s; async with 23 threads 60 329 ops/s (the README's '98.42% slower' for the official compiler, about 63x, derived from page data) |
| **Workload** | Compiling crates/fervid/benches/fixtures/input.vue (a single Vue SFC with <script setup>) from source to JavaScript in Node.js, with benny |
| **Metric** | Compilations per second (ops/s); threaded cases scaled by thread count |
| **Hardware** | AMD Ryzen 9 7900X |
| **OS** | Fedora 38, Linux 6.5.9 |
| **Measured** | 2023-11-21 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Node.js through the @fervid/napi npm package (prebuilt binaries, WASI build for browsers) |
| **Install** | npm install @fervid/napi |
| **Links** | [repository](https://github.com/phoenix-ru/fervid) · [documentation](https://phoenix-ru.github.io/fervid/) · [benchmark](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md) |

## Verdict

Single-threaded, the napi binding compiled the test component at 6,464 ops/s against 954 for @vue/compiler-sfc, about 6.8x. The headline 60,329 ops/s comes from 23 libuv threads, and the benchmark's own cycle function multiplies each threaded case's ops/s by its thread count before comparing it with the single-threaded JavaScript compiler. The numbers are from November 2023 against Vue 3.3.8, on one component, and the project is still alpha: the README lists patch flags and some context-variable cases as not yet matching the official output.

**Why tier C:** First-party benny benchmark in the repository with the CPU and OS stated, but no Node.js or Rust versions and no saved raw output beyond the README excerpt.

## Use it when

- Build tools that compile many .vue files and can tolerate output that is not yet byte-for-byte the official compiler's
- Experimenting with a native Vue compiler inside Rust-based bundlers (Farm, Rspack, unplugin)

## Skip it when

- You need output identical to @vue/compiler-sfc, including patch flags
- Production builds that can't take an alpha dependency

## How it is fast

Parsing uses swc_html_parser and script/TypeScript transforms run on SWC's AST in native code, instead of Vue's JavaScript parser plus Babel-based script analysis; the async API also fans compilations out over the libuv thread pool.

## What it costs

- Native binary dependency per platform
- Behaviour tracks one Vue version and can drift from the official compiler

## Problems with the evidence

- The 60,329 ops/s figure multiplies each threaded case by its thread count (bench.mts) and compares 23 threads with single-threaded JavaScript
- Measured in November 2023 against @vue/compiler-sfc 3.3.8; neither compiler has been re-measured since
- One fixture component; no Node.js or Rust versions recorded
- The README still describes the compiler as alpha with output differences in patch flags and context variables

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> @vue/compiler-sfc:     954 ops/s, ±1.15%     | slowest, 98.42% slower
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> @fervid/napi sync:     6 464 ops/s, ±0.08%   | 89.29% slower
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> @fervid/napi async (4 threads):     11 624 ops/s, ±2.12%  | 80.73% slower
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> @fervid/napi async CPUS (23 threads):     60 329 ops/s, ±0.67%  | fastest
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> > Note: results are for AMD Ryzen 9 7900X running on Fedora 38 with kernel version 6.5.9
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> As of November 2023, fervid is capable of producing the DEV and PROD code almost identical to the official compiler, with some differences in:
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/README.md)

> result.ops *= +match[1]
>
> — [github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c28…](https://github.com/phoenix-ru/fervid/blob/1a7d2dc4aebd474081bcf357366815c2873cc2cc/crates/fervid_napi/benchmark/bench.mts)

</details>
