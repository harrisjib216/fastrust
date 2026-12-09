# HaystackDB (binary-quantized, disk-backed vector database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Rust vector database that brute-forces binary embeddings from disk; claims ~10x over a FAISS flat index, but the FAISS setup is unpublished.

| | |
|---|---|
| **Beats** | FAISS with a flat (brute-force) in-memory index; index type and FAISS version not stated |
| **Claimed result** | Query time, Haystack vs FAISS flat: 100,000 vectors 3.44ms vs 29.67ms; 500,000 vectors 11.98ms vs 146.50ms; 1,000,000 vectors 22.65ms vs 293.91ms. README summary: ~10x faster despite being stored on disk |
| **Workload** | Brute-force nearest-neighbour search over 100,000, 500,000 and 1,000,000 binary-quantized 1024-dimension vectors. |
| **Metric** | latency per query |
| **Hardware** | MacBook with Apple M2 |
| **OS** | macOS |
| **Measured** | 2024-04 |
| **Last commit** | 2024-04-30 |
| **Platforms** | Server binary (Dockerfile provided) |
| **Install** | Build from source (cargo build --release) or the Dockerfile |
| **Links** | [repository](https://github.com/carsonpo/haystackdb) · [benchmark](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md) |

## Verdict

The README reports brute-force queries over 100,000 to 1,000,000 binary-quantized 1024-dimension vectors in 3.44 to 22.65 ms on an M2 MacBook against 29.67 to 293.91 ms for a FAISS flat index, about 9x to 13x (derived from page data). But the FAISS side is unpublished: the repository has no FAISS script, and the README does not say whether FAISS searched the same binary codes (IndexBinaryFlat) or float vectors, which would explain much of the gap. There is no recall or quality comparison, and the project stopped in April 2024 at 0.1.0.

**Why tier C:** First-party; the machine and vector setup are named, but there is no benchmark code for the FAISS side and no stated FAISS index type, version or query count.

## Use it when

- Experimenting with binary-quantized embeddings and JSON metadata filters in a small self-hosted service

## Skip it when

- Production vector search: the project is an unmaintained 0.1.0
- You need recall numbers, approximate indexes or float-precision ranking

## How it is fast

Embeddings are stored as binary codes and compared by Hamming distance with popcount over memory-mapped data, which moves far fewer bytes per vector than float32 distance computations.

## What it costs

- Binary quantization loses ranking precision unless reranked (int8 reranking was only on the roadmap)

## Problems with the evidence

- No FAISS benchmark code; FAISS index type unstated (binary or float)
- No recall or quality comparison
- Single first-party run on a laptop

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> > On a MacBook with an M2, 1024 dimension, binary quantized.
>
> — [github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a…](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md)

> > FAISS is using a flat index, so brute force, but it's in memory. Haystack is storing the data on disk, and also brute forces.
>
> — [github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a…](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md)

> TLDR is Haystack is ~10x faster despite being stored on disk.
>
> — [github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a…](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md)

> 100,000 Vectors Haystack — 3.44ms FAISS    — 29.67ms  500,000 Vectors Haystack — 11.98ms FAISS    - 146.50ms  1,000,000 Vectors Haystack — 22.65ms FAISS    — 293.91ms
>
> — [github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a…](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md)

> - **Quality benchmarks** (this is in progress)
>
> — [github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a…](https://github.com/carsonpo/haystackdb/blob/147f8f28238f4b2720fa3bf9c3aef6a2021c31e0/README.md)

</details>
