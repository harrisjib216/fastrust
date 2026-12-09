# VecLite

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (WebAssembly), TypeScript` · `MIT` · 🟢 active

> Client-side vector search with a Rust/WASM SIMD flat index: about 4x faster than a plain JavaScript cosine loop at 10k-100k vectors.

| | |
|---|---|
| **Beats** | A hand-written pure-JavaScript brute-force cosine search over Float32Array (the bench's baseline); MeMemo and client-vector-search are in a separate competitor bench with no published results |
| **Claimed result** | dim=1536, topK=10: 10k vectors 8.4ms vs 33ms (3.9×); 50k 43ms vs 166ms (3.9×); 100k 84ms vs 335ms (4.0×) |
| **Workload** | Flat cosine top-10 search over 10k, 50k and 100k random 1,536-dimensional vectors |
| **Metric** | mean ms per query (vitest bench) |
| **Hardware** | Apple M-series (model not stated) |
| **Toolchain** | wasm-pack with SIMD128 enabled; vitest bench |
| **Last commit** | 2026-06-26 |
| **Platforms** | WebAssembly in browsers and Node.js |
| **Install** | npm install veclite |
| **Links** | [repository](https://github.com/thealpha93/VecLite) · [documentation](https://www.npmjs.com/package/veclite) · [benchmark](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/README.md) |

## Verdict

Brute-force top-10 cosine search over 1,536-dimensional vectors is 3.9x-4.0x faster than the same loop in JavaScript from 10k to 100k vectors (84 ms vs 335 ms at 100k). Both sides compute the same three running sums per vector, so the gain is the f32x4 SIMD128 lanes. The project's own HNSW index is no faster than flat search at these sizes.

**Why tier C:** First-party vitest bench in the repository; 'Apple M-series' without model, no Node.js version or date.

## Use it when

- You search thousands to about 100k embeddings in the browser and a JS loop is too slow
- You want metadata filters that shrink the candidate set before scoring

## Skip it when

- You need sub-millisecond search over hundreds of thousands of vectors: use a real ANN index server-side
- You want HNSW speedups: the project measures its HNSW as slower than flat search up to 10k vectors at dim 1536

## How it is fast

The cosine kernel uses wasm32 f32x4 SIMD to accumulate the dot product and both norms four floats at a time over vectors held in linear memory; the JavaScript baseline does the same arithmetic one float at a time.

## What it costs

- Brute-force scan cost grows linearly with the collection
- HNSW upsert about 70x and delete about 11,600x slower than flat

## Problems with the evidence

- The baseline is a hand-written loop, not a published JS library; competitor results are not in the README
- Machine given only as 'Apple M-series'
- Norms are recomputed per comparison on both sides; pre-normalised vectors would speed up both

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 10k vectors, dim=1536 | 8.4ms          | 33ms      | 3.9×    | | 50k vectors, dim=1536 | 43ms           | 166ms     | 3.9×    | | 100k vectors, dim=1536| 84ms           | 335ms     | 4.0×    |
>
> — [github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96…](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/README.md)

> The following benchmarks were measured using 1536-dimensional vectors (standard for most OpenAI models) on an Apple M-series chip with `topK=10`:
>
> — [github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96…](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/README.md)

> unsafe fn cosine_similarity_simd(a: &[f32], b: &[f32]) -> f32 {
>
> — [github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96…](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/rust/src/similarity.rs)

> function jsCosine(a: Float32Array, b: Float32Array): number {   let dot = 0, na = 0, nb = 0
>
> — [github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96…](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/bench/search.bench.ts)

> At dim=1536, flat search outperforms HNSW at every scale. HNSW upsert is ~70x slower and delete (graph rebuild) is ~11,600x slower.
>
> — [github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96…](https://github.com/thealpha93/VecLite/blob/9f2ea25a40b9304b88268de030792e96253e9ef9/README.md)

</details>
