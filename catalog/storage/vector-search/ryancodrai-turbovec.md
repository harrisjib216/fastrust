# turbovec (TurboQuant vector index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> In-process 2- and 4-bit quantized vector index (Google's TurboQuant); 3.8x-5.1x faster search than FAISS FastScan at 100K vectors, with no training step.

| | |
|---|---|
| **Beats** | FAISS IndexPQFastScan at a matched bit rate for search speed, and FAISS IndexPQ for recall |
| **Claimed result** | 100K OpenAI embeddings and GloVe, k=64: search 3.8–5.1× faster than FAISS IndexPQFastScan at 4-bit (ARM 4.0×, x86 4.9×) and 1.8–2.5× at 2-bit (ARM 2.05×, x86 2.35×). Recall@1 OpenAI 0.959 / 0.981 at 4-bit vs FAISS IndexPQ 0.966 / 0.971. Memory d=1536: 75 MB at 4-bit vs 586 MB float32. remove(id) 1.4–5.8 µs vs FAISS 0.19–1.03 s. Headline: 4.4× faster than FAISS for ten million 768-dimensional embeddings |
| **Workload** | Top-64 inner-product search with 1K queries over 100K OpenAI (d=1536 and d=3072) and GloVe (d=200) embeddings, median of 5 runs, single- and multi-threaded |
| **Metric** | search throughput, recall@1, memory, per-operation latency |
| **Hardware** | GCP c4a-standard-8 (ARM) and c3-standard-8 (x86) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-06 |
| **Platforms** | x86-64 and AArch64 SIMD kernels; Python bindings |
| **Install** | cargo add turbovec |
| **Links** | [repository](https://github.com/RyanCodrai/turbovec) · [documentation](https://docs.rs/turbovec) · [benchmark](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md) |

## Verdict

On 100K-vector corpora the measured search speedup over FAISS FastScan is 3.8x to 5.1x at 4-bit and 1.8x to 2.5x at 2-bit, with recall close to FAISS PQ (0.959 against 0.966 at d=1536 4-bit). The headline "ten million 768-dimensional embeddings ... 4.4x faster" is not what was benchmarked: every measurement uses 100K vectors, recall is compared against IndexPQ rather than the FastScan index timed for speed, and the scan is brute force, so cost grows linearly with the corpus.

**Why tier C:** First-party benchmark with public scripts, raw JSON and named GCP machine types, but no toolchain or FAISS version on the README and no independent run.

## Use it when

- You need an embedded index for up to millions of vectors with low memory
- Vectors are added and removed online, where FAISS PQ needs training or repacking

## Skip it when

- You need sub-millisecond search over hundreds of millions of vectors; it scans everything, so put an HNSW or IVF index in front
- Exact float results are required

## How it is fast

Vectors are rotated by one random orthogonal matrix and each coordinate is quantized with a fixed Lloyd-Max codebook, so there is no training. Search scores the packed codes with SIMD lookup tables, first on one bit plane, then rescoring a shortlist exactly.

## What it costs

- Lossy: top-1 matches the float result 96-98% of the time at 4-bit on OpenAI vectors, less on low-dimensional embeddings
- Dimensions must be multiples of 8 and at most 16,384

## Problems with the evidence

- All benchmarks use 100K vectors; the ten-million headline extrapolates the memory arithmetic and the speed ratio
- Recall is compared against FAISS IndexPQ while speed is compared against IndexPQFastScan
- Timed loops go through the Python bindings

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> **Ten million 768-dimensional embeddings take 31 GB of RAM as float32. turbovec holds them in 4 GB and searches them 4.4× faster than FAISS, at matching recall.**
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

> All figures: 100K OpenAI embeddings (d=1536 and d=3072) and GloVe (d=200), k=64, 1K queries, median of 5 runs, on a GCP c4a-standard-8 (ARM) and c3-standard-8 (x86), against FAISS at a matched bit rate.
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

> | Search, 4-bit | 3.8–5.1× faster across the eight cells (ARM 4.0×, x86 4.9×) | `IndexPQFastScan` | every cell | | Search, 2-bit | 1.8–2.5× faster (ARM 2.05×, x86 2.35×) | `IndexPQFastScan` | every cell | | Recall@1, OpenAI | 0.959 / 0.981 at 4-bit, 0.901 / 0.931 at 2-bit (d=1536 / d=3072) | 0.966 / 0.971, 0.876 / 0.911 | `IndexPQ`, m matched to bit rate |
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

> | Memory, d=1536 | 75 MB at 4-bit, 38 MB at 2-bit | 586 MB float32 | 7.8× / 15.5× |
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

> | `remove(id)` | 1.4–5.8 µs | 0.19–1.03 **s** | FAISS repacks all codes per call |
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

> turbovec scans every vector.
>
> — [github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f66…](https://github.com/RyanCodrai/turbovec/blob/c3b043b992290ff223b903046af7f6683768241c/README.md)

</details>
