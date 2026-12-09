# Rensa (MinHash and LSH deduplication, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Similarity (fuzzy) hashes (TLSH, ssdeep)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust MinHash/LSH for Python; its sampling rho pipeline is 608x faster than Datasketch on average, a comparison against full-set MinHash rather than like for like.

| | |
|---|---|
| **Beats** | datasketch (MinHash and MinHashLSH, Python with NumPy); FastSketchLSH |
| **Claimed result** | Average over seven datasets, sketch construction plus LSH duplicate detection (rho batch pipeline, 128 slots, eight bands, 0.8 threshold, one and eight threads): 608.52x faster than Datasketch, 11.92x faster than FastSketch |
| **Workload** | Build MinHash signatures and find near-duplicates with LSH on seven Hugging Face text datasets (FineFineWeb, CodeFeedback, AG News, Pinecone dedup, and others), in one-thread and eight-thread runs. |
| **Metric** | time |
| **Last commit** | 2026-11-30 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; runtime dispatch to NEON, AVX2 or AVX-512 |
| **Install** | pip install rensa |
| **Links** | [repository](https://github.com/beowolx/rensa) · [documentation](https://pypi.org/project/rensa/) · [benchmark](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/benchmarks/full_benchmark.py) |

## Verdict

The headline '600x faster than Datasketch' (608.52x on average, 11.92x over FastSketch) is measured with Rensa's rho pipeline, which samples token positions, against Datasketch's full-set MinHash, so the two sides do not compute the same signatures; the README itself says rho's results depend on document length and token order. No figure is published for Rensa's full-set R-MinHash against Datasketch, the like-for-like comparison, and the per-dataset numbers are only in a chart.

**Why tier C:** First-party; the benchmark script and its datasets are public, but no CPU, OS or versions are given and per-dataset results are only in an image.

## Use it when

- You deduplicate large text corpora by token overlap and want a fast approximate filter before exact checks
- You want compact 32-bit-slot signatures and batch APIs that avoid a Python object per document

## Skip it when

- Token order or document length must not affect results: use full-set R-MinHash, which has no published comparison against Datasketch
- You need Weighted MinHash or HyperLogLog, which Datasketch has and Rensa does not

## How it is fast

R-MinHash adapts Fast Similarity Sketching so most tokens hash once into a slot rather than once per slot, skips updates that cannot change the signature, uses SIMD kernels chosen at run time, reads CPython strings directly and processes whole batches and LSH banding in Rust (with Rayon for large batches). The headline pipeline additionally samples token positions instead of hashing every token.

## What it costs

- Signatures are not interchangeable with Datasketch's
- Rho trades recall for throughput

## Problems with the evidence

- The 608.52x average compares Rensa's sampling rho pipeline with Datasketch's full MinHash, not the same algorithm
- No hardware, OS or library versions are stated; per-dataset times are only in a chart (bench_time_full_suite.png)
- Signatures from Rensa 0.4.x and earlier are incompatible with 0.5.0 and later

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Rensa's rho batch pipeline averaged **600× faster than Datasketch** and **12× faster than FastSketch**.
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/README.md)

> | Rensa vs. [Datasketch](https://ekzhu.com/datasketch/) | **608.52× faster** |
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/README.md)

> | Rensa vs. [FastSketch](https://github.com/pzcddm/FastSketchLSH) | **11.92× faster** |
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/README.md)

> measures sketch construction and duplicate detection together across seven datasets, using 128 signature slots, eight LSH bands, a 0.8 threshold, and both one-thread and eight-thread runs. It uses Rensa's rho pipeline, which samples token positions to increase throughput.
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/README.md)

> Rho samples token positions, so document length and token order affect which duplicates it finds.
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/README.md)

> ENGINE_KEYS = ("datasketch", "fastsketch", "rensa")
>
> — [github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c254…](https://github.com/beowolx/rensa/blob/86b9c4c9e71ac383cb1d7fbb3dc50b473c25430e/benchmarks/full_benchmark.py)

</details>
