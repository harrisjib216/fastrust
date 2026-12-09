# SymRank (Rust cosine-similarity top-k ranking for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, SIMD)` · `Apache-2.0` · 🟡 stale

> A Rust cosine top-k scorer for RAG re-ranking that is 2-7x faster than a fair NumPy baseline; its 24.81x real-world figure uses a NumPy function that renormalizes every call.

| | |
|---|---|
| **Beats** | NumPy (normalized candidates, matrix-vector product, top-k) and scikit-learn's cosine_similarity |
| **Claimed result** | Synthetic, k=5, 1536-d: 10,000 candidates 1.976 ms vs NumPy 13.938 ms (7.05x); 1,000: 0.170 vs 0.669 ms (3.95x); 500: 2.32x. Real-world 10,000 embeddings: 1.800 ms vs NumPy 44.665 ms (24.81x, baseline renormalizes every call) |
| **Workload** | Single-query cosine similarity top-5 over 20-10,000 candidate embeddings of 1536 dimensions (float32) |
| **Metric** | mean milliseconds per query |
| **OS** | Windows |
| **Last commit** | 2026-03-12 |
| **Platforms** | CPython wheels |
| **Install** | pip install symrank |
| **Links** | [repository](https://github.com/analyticsinmotion/symrank) · [documentation](https://pypi.org/project/symrank/) · [benchmark](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/benchmarks/speed_comparisons_streaming_10k.py) |

## Verdict

The synthetic table uses a fair NumPy baseline (candidates normalized once, argpartition top-k) and shows 2.3-7x at 20-10,000 candidates of 1536-d float32. The 'real-world' table's 24.81x does not: its NumPy function, commented 'Candidates normalized once', recomputes the norms and normalizes all 10,000 candidates inside every timed call and then fully argsorts the scores, so its NumPy time (44.665 ms) is about three times the synthetic table's 13.938 ms for the same size. SymRank also parallelizes larger inputs automatically, while the NumPy path is a single matrix-vector product. The only machine detail given is 'Windows'.

**Why tier C:** First-party, with public scripts, but hardware is given only as 'Windows' and the real-world baseline does extra work per call.

## Use it when

- You re-rank a few thousand embeddings per query in Python and want a small dependency

## Skip it when

- You can batch queries into a matrix product with BLAS, or use a vector index (faiss, hnswlib) for larger sets

## How it is fast

Fuses dot product, normalization and top-k heap selection in one SIMD pass, switching to parallel scoring for larger candidate sets.

## What it costs

- Single-query API; no index

## Problems with the evidence

- Real-world NumPy baseline normalizes all candidates and fully sorts inside the timed call
- Only 'Windows' is stated as the environment

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> |         10,000 |               1.976 |                13.938 |       42.514 | SymRank | 7.05x |
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> |          1,000 |               0.170 |                 0.669 |        3.588 | SymRank | 3.95x |
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> |            500 |               0.169 |                 0.393 |        1.843 | SymRank | 2.32x |
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> | NumPy normalized |         44.665 |             24.81x |
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> | SymRank matrix   |          1.800 |               1.0x |
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> - NumPy baseline uses candidates normalized once and query normalized per call.
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

> - Times are mean milliseconds per query on Windows.
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

>         # Candidates normalized once, query normalized per call (matches README baseline)         Cn = C         c_norms = np.linalg.norm(Cn, axis=1)
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/benchmarks/speed_comparisons_streaming_10k.py)

>         topk = np.argsort(sims)[-k:][::-1]
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/benchmarks/speed_comparisons_streaming_10k.py)

> - Cosine similarity top k (k=5), embedding dimension 1536, float32.
>
> — [github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ec…](https://github.com/analyticsinmotion/symrank/blob/1090a71489592af2ddff441ecb85f3316e9b1d31/README.md)

</details>
