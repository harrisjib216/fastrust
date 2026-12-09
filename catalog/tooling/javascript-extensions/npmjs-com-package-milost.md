# MiLost (Rust-style collections and utilities for TypeScript with a Rust/WebAssembly core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `TypeScript with a Rust core compiled to WebAssembly (wasm-bindgen)` · `MIT` · ⚪ unknown

> TypeScript library of Rust-style collections with a Wasm core, advertised as 33-96x faster than JavaScript with round, workload-free numbers and an example its own API does not support.

| | |
|---|---|
| **Beats** | Plain JavaScript (Array methods, Map, Array.prototype.sort and hand-written code) |
| **Claimed result** | README, JavaScript vs MiLost (WASM): Vec batch operations 50ms vs 0.8ms (62x); HashMap operations 12ms vs 0.3ms (40x); sorting algorithms 100ms vs 2.1ms (48x); machine learning 500ms vs 15ms (33x); cryptographic operations 200ms vs 5ms (40x); batchMap '96.4x faster than regular map'; '10-100x faster than pure JavaScript' |
| **Workload** | Not described beyond the row labels |
| **Metric** | time (lower is better) |
| **Platforms** | Browsers and Node.js (WebAssembly; SIMD and SharedArrayBuffer threading where available) |
| **Install** | npm install milost |
| **Links** | [documentation](https://www.npmjs.com/package/milost) · [benchmark](https://registry.npmjs.org/milost) |

## Verdict

The 33-62x table is five round-number rows ('Vec batch operations', 'Machine learning', 'Cryptographic operations') with no workload, code, machine or runtime. The one concrete example, 'vec.batchMap((x) => x * 2) // 96.4x faster than regular map', does not match the published API: the shipped type definition is batchMap(multiplier: number), a fixed multiply that 'stays entirely in WASM, no JS callbacks', so it is not a replacement for map with a callback. The linked repository is not public.

**Why tier D:** Round numbers in an npm README with no benchmark code, hardware, runtime or workload description, and no public repository.

## Use it when

- Not recommended for speed: no reproducible measurement is published

## Skip it when

- You expect general map/filter/sort speedups: the batch kernels only take numeric parameters, and per-call boundary crossings usually make small operations slower than plain JavaScript

## How it is fast

Batch operations on Vec run fixed numeric kernels (multiply by a constant, filter by a threshold) inside Wasm memory without per-element JavaScript callbacks; other operations call into the Wasm module, with JavaScript fallbacks.

## What it costs

- Large Wasm payload and async initialisation
- Rust-style API (Vec, Option, Result) instead of plain arrays

## Problems with the evidence

- No benchmark code, workloads, machine or runtime versions
- README example batchMap((x) => x * 2) conflicts with the shipped signature batchMap(multiplier: number)
- The repository named on npm is not public
- About 12 MB unpacked package

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Vec batch operations     | 50ms       | 0.8ms         | **62x faster** | | HashMap operations       | 12ms       | 0.3ms         | **40x faster** | | Sorting algorithms       | 100ms      | 2.1ms         | **48x faster** | | Machine learning         | 500ms      | 15ms          | **33x faster** | | Cryptographic operations | 200ms      | 5ms           | **40x faster** |
>
> — [registry.npmjs.org/milost](https://registry.npmjs.org/milost)

> const doubled = vec.batchMap((x) => x * 2); // 96.4x faster than regular map
>
> — [registry.npmjs.org/milost](https://registry.npmjs.org/milost)

> - **Hot path**: 10-100x faster than pure JavaScript
>
> — [registry.npmjs.org/milost](https://registry.npmjs.org/milost)

>      * Batch map operation - multiply all elements by a factor      * Stays entirely in WASM, no JS callbacks      */     batchMap(multiplier: number): Vec<T>;
>
> — [cdn.jsdelivr.net/npm/milost@3.7.21/dist/types/vec.d.ts](https://cdn.jsdelivr.net/npm/milost@3.7.21/dist/types/vec.d.ts)

</details>
