# vectX, formerly DistX (Qdrant-compatible vector database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Qdrant-API-compatible in-memory vector store; announced as 6.3x faster than Qdrant, but its own performance page shows identical numbers and Redis faster.

| | |
|---|---|
| **Beats** | Qdrant 1.16.2 (the Rust vector database whose API it copies) and Redis Stack, all in Docker |
| **Claimed result** | Forum announcement and release notes: insert 0.05 ms vs Qdrant 0.22 ms and Redis 0.52 ms, search 0.13 ms vs 0.82 ms and 0.65 ms, '6.3x faster search than Qdrant' and '10x faster inserts than Redis'. Project performance page (2025-12-18, 5,000 vectors of 128 dimensions): vectX ~8,000 insert ops/s and ~400-500 search ops/s at ~2ms median and ~5ms tail latency; Qdrant exactly the same; Redis Stack ~5,000 insert and ~1,500 search ops/s at ~0.6ms p50 |
| **Workload** | Insert and k-NN search of 5,000 random 128-dimensional vectors through the Qdrant gRPC/REST API (and Redis Stack's vector search) from a Python script, each server in a Docker container. |
| **Metric** | latency and operations per second |
| **Hardware** | Not stated ('Apple Silicon / x86_64') |
| **OS** | Docker containers |
| **Measured** | 2025-12-18 |
| **Last commit** | 2026-04-19 |
| **Platforms** | Single binary or Docker image; Rust library |
| **Install** | cargo install vectx (the crates.io vectx and distx entries are 0.0.0 placeholders), or the Docker image |
| **Links** | [repository](https://github.com/antonellof/vectX) · [benchmark](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md) |

## Verdict

The December 2025 announcement claimed 6.3x faster search than Qdrant and the v0.2.8 release notes still say so, but the project's own performance page, dated the same day, reports identical figures for vectX and Qdrant (~400-500 search ops/s, ~2 ms p50) and Redis Stack ahead on search (~1,500 ops/s), and calls the performance 'comparable'. With no hardware, a 5,000-vector dataset and two contradictory tables, the speedup is not supported.

**Why tier C:** First-party; benchmark scripts are in the repository, but the platform is given only as 'Apple Silicon / x86_64' in Docker, the results are approximate ranges, and the two published tables disagree.

## Skip it when

- You are choosing it over Qdrant for speed: the project's own measurements show no difference
- You need Qdrant's full feature set: many compatibility request types are accepted but not yet routed, per the v0.2.8 notes

## How it is fast

An in-memory HNSW index with a bit-vector visited set, contiguous vector storage and prefetching, SIMD distance kernels (AVX2/FMA, SSE, NEON), brute-force search below 10K vectors and Rayon parallelism above it, behind a Qdrant-compatible REST and gRPC API.

## What it costs

- In-memory only, with Redis-style persistence; datasets must fit in RAM

## Problems with the evidence

- Two first-party results for the same date disagree: the release notes' 6.3x vs the performance page's identical numbers
- 5,000 vectors is small enough for brute force, which the engine switches to below 10K vectors, so the HNSW index is not exercised
- No hardware; Docker on macOS adds overhead the page itself flags

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> vectX delivers **comparable performance to Qdrant** while providing full API compatibility.
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md)

> - **vectX**: v0.2.3, Docker deployment - **Qdrant**: v1.16.2, Docker deployment - **Redis Stack**: Latest, Docker deployment - **Platform**: Apple Silicon / x86_64 - **Date**: 2025-12-18
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md)

> | **vectX** | ~8,000 | ~400-500 | ~2ms | ~5ms | | **Qdrant** | ~8,000 | ~400-500 | ~2ms | ~5ms | | **Redis Stack** | ~5,000 | ~1,500 | ~0.6ms | ~2ms |
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md)

> ### Typical Performance (5,000 vectors, 128 dimensions)
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md)

> - **Adaptive Search**: Brute-force for small datasets (<10K vectors)
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/documentation/PERFORMANCE.md)

> | Insert (gRPC) | 4.5x faster | 10x faster | | Search (gRPC) | 6.3x faster | 5x faster |
>
> — [github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749d…](https://github.com/antonellof/vectX/blob/3c0560d1d535a3b29a1635a760e3c9749ddab667/RELEASE_NOTES.md)

> Benchmarked against Qdrant and Redis Stack on 5,000 128-dim vectors:
>
> — [users.rust-lang.org/t/distx-high-performance-vector-database-in-rus…](https://users.rust-lang.org/t/distx-high-performance-vector-database-in-rust-6x-faster-search-than-qdrant/137032)

> 6.3x faster search than Qdrant
>
> — [users.rust-lang.org/t/distx-high-performance-vector-database-in-rus…](https://users.rust-lang.org/t/distx-high-performance-vector-database-in-rust-6x-faster-search-than-qdrant/137032)

> 10x faster inserts than Redis
>
> — [users.rust-lang.org/t/distx-high-performance-vector-database-in-rus…](https://users.rust-lang.org/t/distx-high-performance-vector-database-in-rust-6x-faster-search-than-qdrant/137032)

> Insert 0.05ms 0.22ms 0.52ms Search 0.13ms 0.82ms 0.65ms
>
> — [users.rust-lang.org/t/distx-high-performance-vector-database-in-rus…](https://users.rust-lang.org/t/distx-high-performance-vector-database-in-rust-6x-faster-search-than-qdrant/137032)

</details>
