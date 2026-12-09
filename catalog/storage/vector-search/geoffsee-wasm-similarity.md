# wasm-similarity (Rust/WebAssembly vector distance functions for JavaScript)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust compiled to WebAssembly with wasm-bindgen` · `AGPL-3.0` · 🟢 active

> Rust/WebAssembly cosine, Euclidean and Jaccard functions for JavaScript that run 1.3-2.1x faster than plain TypeScript or ml-distance on 3072-dimension Float64Arrays, and slower at 256.

| | |
|---|---|
| **Beats** | Hand-written TypeScript distance loops and the ml-distance npm package (pure JavaScript), on Float64Array inputs |
| **Claimed result** | Node.js, Float64Array inputs, dim=3072, ops/s TypeScript vs wasm-similarity: cosine_similarity 509.3K vs 659.8K (1.30x); cosine_distance 508.6K vs 672.5K (1.32x); euclidean_distance 548.5K vs 1.02M (1.85x); jaccard_index 4.1K vs 8.5K (2.10x); ranking 200 vectors 2.5K vs 3.6K (1.45x). At dim 256 TypeScript wins (1.12x cosine, 1.52x cosine distance). Against ml-distance at dim=3072: cosine 483.7K vs 953.0K (1.97x, zero-copy context), euclidean 531.4K vs 1.01M (1.91x), squared euclidean 522.7K vs 1.02M (1.94x), dataspace 2.5K vs 3.7K (1.48x) |
| **Workload** | Pairwise cosine, Euclidean and Jaccard computations on 256- to 3072-dimension vectors, and ranking 200 stored vectors against a query |
| **Metric** | operations per second (higher is better) |
| **Toolchain** | Node.js (version not stated); wasm-bindgen 0.2, release profile with opt-level 3 and LTO |
| **Last commit** | 2026-12-08 |
| **Platforms** | WebAssembly; Node.js and browsers |
| **Install** | npm install wasm-similarity |
| **Links** | [repository](https://github.com/geoffsee/wasm-similarity) · [documentation](https://www.npmjs.com/package/wasm-similarity) · [benchmark](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md) |

## Verdict

The claims are modest and reported with their losses: at 3072 dimensions the Wasm functions run 1.30-2.10x the operations per second of plain TypeScript and 1.48-1.97x those of ml-distance, while TypeScript still wins at 256 dimensions for cosine. That matches what compiled loops over Wasm linear memory should gain over JIT-compiled JavaScript, but the benchmark code lives in a GitHub issue rather than the repository and no machine or Node version is given.

**Why tier C:** First-party; the README tables have no hardware, Node version or iteration counts, and the methodology is in an issue rather than in committed benchmark code.

## Use it when

- You compute many brute-force similarities over high-dimension embeddings (768+) in Node or the browser and already hold them in Float64Arrays

## Skip it when

- Vectors are small (around 256 dimensions), where TypeScript was as fast or faster
- You need approximate nearest-neighbour search over large collections: use an index
- The AGPL-3.0 license is a problem for your distribution

## How it is fast

The distance loops run as compiled Wasm over vectors in linear memory; the zero-copy SimilarityContext and the dataspace functions keep data in Wasm memory so repeated queries avoid copying vectors across the JS/Wasm boundary.

## What it costs

- AGPL-3.0 license
- Wasm module load and async init in the browser

## Problems with the evidence

- No benchmark code in the repository (methodology is in issue #3); no hardware or Node version
- Inputs are Float64Array on both sides; callers holding number[] pay a conversion
- The best ml-distance cosine figure uses the zero-copy context path

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured on Node.js with `Float64Array` inputs on both sides for a fair comparison. All vectors are dim=3072 (OpenAI embedding size). See [issue #3](https://github.com/geoffsee/wasm-similarity/issues/3) for full methodology and analysis.
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md)

> | cosine_similarity | 509.3K ops/s | 659.8K ops/s | **WASM 1.30x** | | cosine_distance | 508.6K ops/s | 672.5K ops/s | **WASM 1.32x** | | euclidean_distance | 548.5K ops/s | 1.02M ops/s | **WASM 1.85x** | | jaccard_index (size=3072) | 4.1K ops/s | 8.5K ops/s | **WASM 2.10x** | | cosine_similarity_dataspace (200 vectors) | 2.5K ops/s | 3.6K ops/s | **WASM 1.45x** |
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md)

> | 256 | TS 1.12x | TS 1.52x | ~parity |
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md)

> | cosine_similarity | 483.7K ops/s | 953.0K ops/s¹ | **WASM 1.97x** | | euclidean_distance | 531.4K ops/s | 1.01M ops/s | **WASM 1.91x** | | squared_euclidean | 522.7K ops/s | 1.02M ops/s | **WASM 1.94x** | | cosine_similarity_dataspace (200 vectors) | 2.5K ops/s | 3.7K ops/s | **WASM 1.48x** |
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md)

> ¹ Using `SimilarityContext` zero-copy path.
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/README.md)

> license = "AGPL-3.0"
>
> — [github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46…](https://github.com/geoffsee/wasm-similarity/blob/df4d282659036506d95f084e46b09888de5266c0/Cargo.toml)

</details>
