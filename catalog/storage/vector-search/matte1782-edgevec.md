# EdgeVec (HNSW vector search in WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly, with a TypeScript API` · `MIT OR Apache-2.0` · 🟢 active

> Browser-side HNSW vector database in Rust/WASM; by its own table native hnswlib searches about 4x faster, and the 24x win is over a k-d tree library.

| | |
|---|---|
| **Beats** | hnswlib (hnswlib-node, the C++ library's Node binding); voy as the other WASM option |
| **Claimed result** | Search P50, 10k vectors, 128D, k=10: hnswlib-node 0.05 ms, EdgeVec 0.20 ms, voy 4.78 ms ('Native C++ is ~4x faster than WASM'; voy '24x slower than EdgeVec'). Insert P50: voy 0.03 ms, EdgeVec 0.83 ms, hnswlib-node 1.56 ms |
| **Workload** | Top-10 search and incremental insert on 10,000 random 128-dimension vectors |
| **Metric** | P50/P99 latency per query or insert |
| **Measured** | 2025-12-19 |
| **Last commit** | 2026-10-20 |
| **Platforms** | Browsers and Node.js via WASM; native Rust |
| **Install** | npm install edgevec (or cargo add edgevec) |
| **Links** | [repository](https://github.com/matte1782/edgevec) · [documentation](https://docs.rs/edgevec) · [benchmark](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md) |

## Verdict

EdgeVec's own comparison says the native hnswlib-node is about 4x faster at search (0.05 ms vs 0.20 ms P50 on 10,000 128-dimension vectors). The '24x faster' figure is against voy, a k-d tree library that degrades at this dimensionality, and hnswlib-wasm, the like-for-like WASM HNSW, was not measured. EdgeVec's real advantage is features in the browser (filtering, persistence, quantization), not speed over the default.

**Why tier C:** First-party comparison table with no hardware, browser, recall or methodology given for the competitor numbers; the memory figures for EdgeVec and hnswlib-node are identical to the hundredth.

## Use it when

- Vector search must run client-side in a browser, with metadata filtering or persistence in IndexedDB

## Skip it when

- You can run native code: hnswlib or FAISS are faster
- You need more than about a million vectors

## How it is fast

HNSW graph search compiled to WASM with SIMD distance kernels, plus optional 8-bit and binary quantization to shrink vectors.

## What it costs

- WASM overhead relative to native C++

## Problems with the evidence

- No hardware, browser or recall for the comparison
- hnswlib-wasm not benchmarked
- Competitor numbers come from the author's table only

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> **Last Updated:** 2025-12-19
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> ### Search Latency (10k vectors, 128D, k=10)
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | hnswlib-node (C++) | 0.05 ms | 0.07 ms | Fastest, requires compilation | | **EdgeVec (WASM)** | **0.20 ms** | **0.22 ms** | Fastest WASM solution |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | voy (WASM) | 4.78 ms | 4.88 ms | k-d tree degrades at high D |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | Solution | P50 | P99 | Notes |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> - **Maximum search speed** — Native C++ is ~4x faster than WASM
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> - **Search speed not critical** — 24x slower than EdgeVec
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> *hnswlib-wasm benchmarks not available; hnswlib-node (native) is ~4x faster than EdgeVec.
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | voy | 0.03 ms | Batch-optimized | | **EdgeVec** | 0.83 ms | Incremental HNSW | | hnswlib-node | 1.56 ms | Incremental HNSW |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | **EdgeVec (Float32)** | 2.76 MB | Comparable to native |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

> | hnswlib-node | 2.76 MB | Native memory |
>
> — [github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5…](https://github.com/matte1782/edgevec/blob/a1fe2491fa9fe49514f670702276117d5302b588/docs/COMPARISON.md)

</details>
