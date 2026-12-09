# imesde (in-memory streaming vector search, against Qdrant)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3 bindings for Python)` · `MIT` · 🟢 active

> RAM-only, sharded brute-force vector search with ONNX embedding; its 8.8x over 'Qdrant' was measured against qdrant-client's Python local mode, not the Rust server.

| | |
|---|---|
| **Beats** | Qdrant, as run by the benchmark: qdrant-client's Python local mode, QdrantClient(':memory:') |
| **Claimed result** | Qdrant (In-Memory) ingestion 2.0567 s, search 11.28 ms vs imesde 0.0608 s and 1.28 ms: 8.8x Faster |
| **Workload** | Random 384-dimension vectors with a text payload, ingested in one batch, then 5,000 top-5 searches with one fixed query vector |
| **Metric** | mean search latency and ingestion time |
| **Hardware** | Apple M4, 16 GB |
| **OS** | macOS (Darwin 24.6.0) |
| **Last commit** | 2025-12-29 |
| **Platforms** | CPython via PyPI |
| **Install** | pip install imesde |
| **Links** | [repository](https://github.com/imesde/imesde) · [benchmark](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/README.md) |

## Verdict

The README presents an engine-to-engine comparison that 'measures the raw speed of the underlying Rust search kernels', but the script never starts a Qdrant server: QdrantClient(':memory:') is the Python client's local mode, which qdrant-client describes as running 'without running Qdrant server' and as being for development, prototyping and testing. The 8.8x is a Rayon linear scan against a Python reimplementation, and the README's setup (20,000 records) does not match the committed script (NUM_RECORDS = 5000).

**Why tier C:** First-party; the script is in the repository and the machine is named (Apple M4), but the baseline is not the product it is named after.

## Skip it when

- You are choosing between vector databases: benchmark a real Qdrant server, or FAISS/hnswlib for in-process search
- Data must persist or exceed RAM

## How it is fast

Vectors sit in fixed-size circular buffers split into shards that are scanned in parallel with Rayon; there is no index to update, so ingestion is an append.

## What it costs

- Exact linear scan: latency grows with the number of stored vectors

## Problems with the evidence

- Baseline is the Python client's local mode
- README says 20,000 records; script uses 5,000
- One query vector repeated; recall not reported

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> A pure engine-to-engine comparison (excluding AI embedding time) between **imesde** and **Qdrant (In-Memory mode)**. This benchmark measures the raw speed of the underlying Rust search kernels.
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/README.md)

> **Test Setup:** 20,000 records, 384 dimensions, Apple M4 (Darwin 24.6.0).
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/README.md)

> | **Qdrant** (In-Memory) | 2.0567 s | 11.28 ms | 1x | | **imesde** (Rust Engine) | **0.0608 s** | **1.28 ms** | **8.8x Faster** |
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/README.md)

> | **Data Scale** | < 500,000 records (Linear Scan) | > 1,000,000 records (HNSW Index) |
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/README.md)

> NUM_RECORDS = 5000
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/bindings/python/examples/benchmark_vs_qdrant.py)

> q_client = QdrantClient(":memory:")
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/bindings/python/examples/benchmark_vs_qdrant.py)

> q_client.query_points(collection_name="bench", query=query_vec, limit=5, with_payload=True).points
>
> — [github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c438888645…](https://github.com/imesde/imesde/blob/887b2bac2be7be3ce2e6ebc5d62c4388886455d6/bindings/python/examples/benchmark_vs_qdrant.py)

> Python client allows you to run same code in local mode without running Qdrant server.
>
> — [github.com/qdrant/qdrant-client/blob/1b5bb8589e5a8c124bcf80164736c7…](https://github.com/qdrant/qdrant-client/blob/1b5bb8589e5a8c124bcf80164736c7c92370c871/README.md)

> Local mode is useful for development, prototyping and testing.
>
> — [github.com/qdrant/qdrant-client/blob/1b5bb8589e5a8c124bcf80164736c7…](https://github.com/qdrant/qdrant-client/blob/1b5bb8589e5a8c124bcf80164736c7c92370c871/README.md)

</details>
