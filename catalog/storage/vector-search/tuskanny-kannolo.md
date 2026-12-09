# kANNolo (approximate nearest neighbor search library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with Python bindings` · `MIT` · 🟢 active

> Modular Rust ANN library (HNSW, IVF, PQ, RaBitQ); in its authors' 2026 paper 2.2-2.8x hnswlib's throughput at 99% accuracy with half-size indexes, and IVF 1.2-4.1x faster than FAISS.

| | |
|---|---|
| **Beats** | hnswlib 0.8.0 (the reference HNSW implementation) and FAISS 1.14.3 IVF indexes; also glass, SymphonyQG, SVS-LeanVec, HNSW-RaBitQ and LoRANN |
| **Claimed result** | At 99% accuracy, kANNolo HNSW throughput vs hnswlib: 2.84x (AGNews), 2.70x (MS MARCO-Qwen), 2.17x (DPR); two-stage index 3.04, 3.26 and 2.47x; indexes 1.9 to 2.2x smaller. IVF vs FAISS on SIFT1M: f32 1.24-1.37x faster, f16 1.6-1.9x, residual PQ 2.0x to 4.1x; on DRAGON 1.3-1.5x. Plain HNSW build on SIFT1M: kANNolo 25.56 s, hnswlib 25.63 s. Earlier ECIR paper: up to 11.1x faster than FAISS on MS MARCO with product quantization |
| **Workload** | Single-query, single-threaded top-10 search on dense embedding collections (SIFT1M, DRAGON, AGNews, MS MARCO-Qwen, DPR, LAION; 0.8M-21M vectors) at fixed accuracy targets, plus sparse collections; build time and peak resident memory. |
| **Metric** | throughput (queries per second at fixed accuracy) |
| **Hardware** | Dual-socket Intel Xeon Silver 4314 (Ice Lake-SP, 2.40 GHz, 64 threads); the 2025 paper used an Intel i9-9900K |
| **Toolchain** | rustc 1.98.0-nightly (2026-06-19), release mode, target-cpu=native; kANNolo 0.15.1, hnswlib 0.8.0/0.9.0, FAISS 1.14.3/1.15.0 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-30 |
| **Platforms** | x86-64 (AVX-512/AVX2) and AArch64 NEON; Python wheels |
| **Install** | cargo add kannolo (Python: pip install kannolo) |
| **Links** | [repository](https://github.com/TusKANNy/kannolo) · [documentation](https://docs.rs/kannolo) · [benchmark](https://arxiv.org/html/2611.03927v1) |

## Verdict

The authors' 2026 paper, with matched parameters and single-threaded queries, shows kANNolo's HNSW at 2.84x, 2.70x and 2.17x hnswlib's throughput at 99% accuracy on three dense collections (2.47x-3.26x for its two-stage index), with indexes 1.9-2.2x smaller. Its IVF answers queries 1.24-1.37x faster than FAISS with f32 storage on SIFT1M and 2.0-4.1x with residual PQ, but only 1.3-1.5x on inner-product data. On plain f32 HNSW it is on par with hnswlib (25.6 s build on SIFT1M for both), so the gains come from f16 storage, early termination and graph permutation. It does not lead on build time, and SymphonyQG was faster on the two large collections.

**Why tier A:** First-party (the kANNolo authors), but the code is public with a reproduction section, and the paper states the CPU, the exact rustc nightly, target-cpu=native and every competitor's version.

## Use it when

- You serve dense or learned-sparse embeddings and want more QPS per GiB than hnswlib or FAISS
- You prototype new ANN components and want them to combine with existing indexes

## Skip it when

- Index build time dominates: it ranked mid-pack on construction
- You need GPU search or FAISS's breadth of index types
- Plain f32 HNSW with no f16 or early termination, where it only ties hnswlib

## How it is fast

Indexes are generic over vector representation and encoding but specialized at compile time, so modularity costs nothing at run time; f16 storage halves memory traffic, distance kernels are batched six candidates at a time, search stops early on a distance-adaptive rule, and the graph is permuted for locality. Its IVF folds residual PQ into a single lookup table where FAISS combines per cluster.

## What it costs

- The fastest builds need a nightly toolchain (portable SIMD) and target-cpu=native
- f16 storage and early termination trade a small amount of accuracy for speed

## Problems with the evidence

- Both papers are by the kANNolo authors
- The 11.1x figure in the 2025 paper comes from FAISS building HNSW over quantized vectors, a configuration difference rather than raw speed, and is read off a chart
- Speedups over hnswlib combine several algorithmic choices (f16, early termination, permutation), not only the implementation

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Against hnswlib at 99 % 99\% , kANNolo - Hnsw reaches 2.84 × 2.84\times its throughput on AgNews , 2.70 × 2.70\times on MsMarco - Qwen and 2.17 × 2.17\times on Dpr . kANNolo - Rerank reaches 3.04 3.04 , 3.26 3.26 and 2.47 × 2.47\times . In every case our indexes are 1.9 1.9 to 2.2 × 2.2\times smaller.
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> On Sift1M , f32 cluster storage is 1.24 1.24 – 1.37 × 1.37\times faster and f16 storage 1.6 1.6 – 1.9 × 1.9\times faster. The margin grows with nprobe as the scan becomes memory-bandwidth-bound. In the residual-PQ configuration the gap widens further, from 2.0 × 2.0\times to 4.1 × 4.1\times as nprobe grows.
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> On the inner-product Dragon configurations, Faiss ’s own residual formulation is already single-table, and the gap is a flatter 1.3 1.3 – 1.5 × 1.5\times .
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> On Sift1M , kANNolo and hnswlib in file order build in the same time, 25.56 25.56 and 25.63 25.63 seconds
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> Construction. We do not lead on construction time
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> All measurements run on a dual-socket Intel Xeon Silver 4314 (Ice Lake-SP, 2.40 2.40 GHz)
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> Vectorium and kANNolo are built with the Rust nightly toolchain of 2026-06-19 ( rustc 1.98.0-nightly), which is required for the portable-SIMD and algebraic floating-point intrinsics of Section 4.3 . They are compiled in release mode with target-cpu=native .
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> We use kANNolo 0.15.1 with Vectorium 0.11.1, hnswlib 0.8.0, Glass 2.1.0, SymphonyQG 0.1.0, Svs - LeanVec 0.4.0, Hnsw - RaBitQ 0.1.1 and LoRANN 0.4.6.
>
> — [arxiv.org/html/2611.03927v1](https://arxiv.org/html/2611.03927v1)

> In particular, kANN olo is up to 11.1 × 11.1\times faster than Faiss as it builds the HNSW graph on the original representations of the vectors rather than on the quantized ones.
>
> — [arxiv.org/html/2501.06121v2](https://arxiv.org/html/2501.06121v2)

> Our HNSW is **1.6–2.8× faster than [hnswlib](https://github.com/nmslib/hnswlib)**, with an **index 2.0–2.2× smaller** and comparable build times
>
> — [github.com/TusKANNy/kannolo/blob/8757ca3a0b9f739c993629f1c3849d1538…](https://github.com/TusKANNy/kannolo/blob/8757ca3a0b9f739c993629f1c3849d15388144fa/README.md)

</details>
