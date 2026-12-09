# FastPlaid (multi-vector late-interaction search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (tch-rs/libtorch) with PyO3 Python bindings` · `MIT` · 🟢 active

> Rust/libtorch rewrite of the PLAID multi-vector (ColBERT) search engine, serving 1.7-6.5x the queries per second of the original on an H100.

| | |
|---|---|
| **Beats** | The original PLAID engine (the ColBERT reference implementation in PyTorch), version not stated |
| **Claimed result** | QPS vs PLAID: arguana 155.25 vs 56.73 (+174%), quora 281.51 vs 43.06 (+554%), trec-covid 54.11 vs 32.09 (+69%), webis-touche2020 70.15 vs 31.94 (+120%). Indexing time: quora 11.23 s vs 40.01 s, trec-covid 45.19 s vs 69.46 s, arguana 4.72 s vs 4.30 s (slower). NDCG@10 equal or within 0.01 (derived from page data) |
| **Workload** | Index and query BEIR datasets (3.6k to 523k documents) with ColBERT-style multi-vector embeddings on GPU |
| **Metric** | queries per second, indexing time (s), NDCG@10 |
| **Hardware** | NVIDIA H100 GPU |
| **Last commit** | 2026-09-10 |
| **Platforms** | Linux, macOS and Windows wheels; CUDA GPU for the benchmarked speeds; needs a matching PyTorch |
| **Install** | pip install fast-plaid |
| **Links** | [repository](https://github.com/lightonai/fast-plaid) · [documentation](https://pypi.org/project/fast-plaid/) · [benchmark](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md) |

## Verdict

On all eight BEIR datasets in the authors' H100 table FastPlaid serves more queries per second than PLAID, from +69% on trec-covid to +554% on quora, with NDCG@10 equal or 0.01 lower. Indexing is faster on seven of eight datasets (up to 3.6x on quora, derived from page data) and slightly slower on arguana. The numbers are first-party, PLAID's first JIT-affected runs were dropped, and query batch size is not stated, so treat the magnitudes as indicative.

**Why tier C:** First-party table with the GPU named; no software versions, batch sizes or run counts.

## Use it when

- You serve ColBERT or ColPali style multi-vector retrieval and PLAID's query throughput is the bottleneck
- GPU inference where first-query latency matters: no JIT warm-up

## Skip it when

- Single-vector embeddings: use an ANN index such as faiss or hnswlib instead
- Pinned to a PyTorch version without a matching fast-plaid wheel

## How it is fast

The PLAID pipeline (centroid probing, residual decompression, late-interaction scoring) runs as compiled Rust driving libtorch kernels through tch-rs, so there is no per-query Python overhead and no JIT warm-up.

## What it costs

- Tied to specific PyTorch/libtorch versions
- Recall can drop by about 0.01 NDCG@10 on some datasets

## Problems with the evidence

- Author-run comparison; PLAID version and query batching not stated
- Only GPU numbers; no CPU comparison
- PLAID's JIT warm-up runs were excluded from its timings

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> FastPlaid significantly outperforms the original PLAID engine across various datasets, delivering comparable accuracy with faster indexing and query speeds.
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> arguana          8674   PLAID         0.46               4.30                     56.73                         FastPlaid     0.46               4.72            155.25 (+174%)
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> quora            522931 PLAID         0.88              40.01                     43.06                         FastPlaid     0.87              11.23            281.51 (+554%)
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> trec-covid       171332 PLAID         0.84              69.46                     32.09                         FastPlaid     0.83              45.19              54.11 (+69%)
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> webis-touche2020 382545 PLAID         0.25             128.11                     31.94                         FastPlaid     0.24              74.50             70.15 (+120%)
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> _All benchmarks were performed on an H100 GPU. It's important to note that PLAID relies on Just-In-Time (JIT) compilation.
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

> we've excluded these initial JIT-affected runs from the reported results.
>
> — [github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cf…](https://github.com/lightonai/fast-plaid/blob/df2be46ee930d066507a813208e4cfd1117eac74/README.md)

</details>
