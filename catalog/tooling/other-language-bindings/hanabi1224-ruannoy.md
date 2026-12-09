# RuAnnoy (Annoy index reader for the JVM over JNI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (JNI binding for Java/Kotlin; also .NET, Dart and WebAssembly bindings)` · `MIT` · 🟡 stale

> A Rust port of Annoy's index reader with a JNI binding; about 6x faster per query than spotify's pure-Java annoy-java in the author's sample.

| | |
|---|---|
| **Beats** | spotify/annoy-java, the pure-Java Annoy index reader (com.spotify:annoy) |
| **Claimed result** | Sample run, average query time: angular 0.811 ms (RuAnnoy over JNI) vs 4.803 ms (com.spotify:annoy), euclidean 0.803 vs 4.878 ms; about 5.9x and 6.1x (derived from page data). README: ~5-10x. Same sample: Python annoy (C++) 0.356 ms angular |
| **Workload** | Nearest-neighbour queries against a randomly generated Annoy index (bench/builder.py), run from each language binding and from the reference libraries. |
| **Metric** | time per query |
| **Toolchain** | Rust annoy-rs crate loaded over JNI (prebuilt with AVX); spotify annoy-java on the JVM |
| **Last commit** | 2025-08-19 |
| **Platforms** | JVM on x86_64 with AVX (prebuilt native libraries); index serving only |
| **Install** | implementation 'com.github.hanabi1224:RuAnnoy:<tag>' from jitpack.io |
| **Links** | [repository](https://github.com/hanabi1224/RuAnnoy) · [documentation](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/README.md) · [benchmark](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md) |

## Verdict

In the sample run the JNI binding averages 0.811 ms per angular query against 4.803 ms for spotify's annoy-java and 0.803 vs 4.878 ms for euclidean, about 5.9x and 6.1x (derived from page data), inside the README's ~5-10x. In the same sample the original C++ Annoy through Python is faster than the Rust port (0.356 ms angular).

**Why tier C:** First-party; the multi-language harness and index builder are in the repository, but the published output is a sample with no hardware, date or query parameters.

## Use it when

- A JVM or Kotlin service serving nearest-neighbour lookups from Annoy indexes built elsewhere
- You are on spotify's annoy-java today and want a drop-in reader

## Skip it when

- You need to build indexes: only serving is supported
- CPUs without AVX, which the prebuilt libraries require

## How it is fast

Queries run in Rust over the memory-mapped index (memmap2), with distance loops compiled for SIMD (the prebuilt libraries require AVX), and the JVM pays one JNI call per query instead of walking the trees and computing distances in Java.

## What it costs

- Ships per-platform native libraries through jitpack
- Annoy itself is a dated ANN method compared with HNSW-based libraries

## Problems with the evidence

- A single sample output with no hardware, date or query count
- The original C++ Annoy (through Python) is about 2.3x faster than this port in the same sample (derived from page data)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It uses JNI bindings to rust crate and is ~5-10x faster than [pure java implementation](https://github.com/spotify/annoy-java) in [benchmark scenario](https://github.com/hanabi1224/RuAnnoy/tree/master/bench)
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/README.md)

> Note that the prebuilt dynamically linked libraries are built with simd support, avx cpu feature is required.
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/README.md)

> ## Results (sample)
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

> [Python]annoy angular Total time elapsed: 0.356s angular Avg time elapsed: 0.356ms
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

> [Java]com.github.hanabi1224:RuAnnoy [angular] Total time elapsed: 0.811s287s [angular] Avg time elapsed: 0.811ms875ms
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

> [Java]com.spotify:annoy [angular] Total time elapsed: 4.803s [angular] Avg time elapsed: 4.803ms
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

> [Java]com.github.hanabi1224:RuAnnoy [euclidean] Total time elapsed: 0.803s [euclidean] Avg time elapsed: 0.803ms
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

> [Java]com.spotify:annoy [euclidean] Total time elapsed: 4.878s [euclidean] Avg time elapsed: 4.878ms
>
> — [github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0…](https://github.com/hanabi1224/RuAnnoy/blob/136cf4e65d88ae6d8d4f81b0501d08a0121d1b59/bench/README.md)

</details>
