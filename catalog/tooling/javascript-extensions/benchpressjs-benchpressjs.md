# Benchpress (NodeBB template compiler in Rust/WASM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly, with a small JavaScript runtime` · `MIT` · 🟡 stale

> NodeBB's template compiler, rewritten in Rust and shipped as WASM; claimed 30x faster than its old JS compiler, but only Rust-vs-Rust runs were published.

| | |
|---|---|
| **Beats** | Benchpress's original JavaScript template compiler, built on regular expressions (removed in November 2020) |
| **Claimed result** | benchpress-rs 'about 30x faster than the JS version' (no measurement published); nom rewrite vs benchpress-rs compiling categories.tpl and topic.tpl: 327 vs 74.70 compilations/sec (4.4x); cargo bench 111,440 ns vs 329,287 ns (categories) and 944,981 ns vs 4,402,767 ns (topic) |
| **Workload** | Compiling two large NodeBB templates (categories.tpl, topic.tpl) repeatedly, through cargo bench and a Node grunt benchmark |
| **Metric** | throughput (compilations per second) and latency (ns per compile) |
| **Toolchain** | cargo +nightly bench (version not stated) |
| **Measured** | 2020-11 |
| **Last commit** | 2025-03-31 |
| **Platforms** | Node.js (WASM compiler); compiled templates run in Node and browsers |
| **Install** | npm install benchpressjs |
| **Links** | [repository](https://github.com/benchpressjs/benchpressjs) · [documentation](https://www.npmjs.com/package/benchpressjs) · [benchmark](https://nodebb.org/blog/optimizing-benchpress) |

## Verdict

The post says the first Rust compiler, benchpress-rs, was 'about 30x faster' than the JavaScript compiler, but publishes no measurement of the JavaScript version. The numbers it does publish compare Rust with Rust: the November 2020 nom rewrite compiled NodeBB's benchmark templates at 327 ops/sec against 74.70 for benchpress-rs (4.4x). The JavaScript compiler was removed when the WASM build shipped, so there is no slower default left to choose.

**Why tier D:** First-party; the 30x figure is a bare statement, and the measured runs give no hardware, Node or rustc versions.

## Use it when

- You use NodeBB or Benchpress templates; the Rust compiler is now the only one

## Skip it when

- You are choosing a template engine on speed: there is no published comparison with other JavaScript template engines

## How it is fast

Templates are compiled ahead of time to JavaScript functions. The Rust compiler parses with nom and uses aho-corasick to jump straight to the opening { or <!-- of each token instead of trying every parser at every byte, and it removed a regex-based prefixer pass by handling legacy syntax in the parser.

## What it costs

- Needs WebAssembly support in Node.js for compiling templates

## Problems with the evidence

- The 30x claim over the JavaScript compiler has no published measurement
- Measured numbers compare two Rust compilers on unstated hardware

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> This version of the compiler, named benchpress-rs, uses Neon to interface with Node, and is about 30x faster than the JS version.
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> Nov 7, 2020: Realizing WASM module support is available on all supported version of Node, the JS compiler is removed, and the Rust compiler is shipped solo as a WASM module.
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> test bench_compile_categories ... bench: 329,287 ns/iter (+/- 120,222)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> test bench_compile_topic ... bench: 4,402,767 ns/iter (+/- 63,216)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> compilation x 74.70 ops/sec ±0.32% (167 runs sampled)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> test bench_compile_categories ... bench: 111,440 ns/iter (+/- 4,479)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> test bench_compile_topic ... bench: 944,981 ns/iter (+/- 6,062)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> compilation x 327 ops/sec ±0.53% (180 runs sampled)
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

> We're 10x faster than we started, and 4.4x faster than benchpress-rs.
>
> — [nodebb.org/blog/optimizing-benchpress](https://nodebb.org/blog/optimizing-benchpress)

</details>
