# vxdb (in-process vector database with a Rust core, for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) with mmap + SQLite storage` · `Apache-2.0` · 🟢 active

> A small, dependency-free embedded vector DB in Rust that beats Chroma, Qdrant Edge and zvec on QPS at matched recall in its own M4 benchmark.

| | |
|---|---|
| **Beats** | Other embedded vector databases: Chroma 1.5.9, Qdrant Edge 0.9.0, zvec 0.8.1, LanceDB 0.42.1 and sqlite-vec 0.1.9 |
| **Claimed result** | Exact top-100, 100k x 768: 203 QPS vs Qdrant Edge 172, zvec 83, sqlite-vec 10. HNSW at matched recall (ef_search=275): 100k 2,545 QPS vs zvec 1,399 (1.8x), Qdrant Edge 1,002, Chroma 538; 10k 5,017 vs 2,470 (2.0x). Insert (exact) 204,784 vec/s vs LanceDB 268,781 |
| **Workload** | Top-100 cosine search over arXiv title embeddings (InstructorXL, 768-d), 10k and 100k vectors, 1,000 held-out queries from one client thread |
| **Metric** | queries per second, p99 latency, insert rate and reopen time; median of 3 runs |
| **Hardware** | Apple M4 Mac mini (each engine alone in a Docker container, linux/arm64) |
| **OS** | Linux (Docker on macOS) |
| **Toolchain** | vxdb 0.6.9, Python 3.12 |
| **Measured** | 2026-12-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels with no Python dependencies |
| **Install** | pip install vxdb |
| **Links** | [repository](https://github.com/getmykhan/vxdb) · [documentation](https://pypi.org/project/vxdb/) · [benchmark](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md#benchmarks) |

## Verdict

The README compares at matched recall and says when it is not ahead. Exact search on 100k 768-d vectors: 203 QPS vs Qdrant Edge 172, zvec 83, sqlite-vec 10, one thread each (LanceDB used 7 cores). For HNSW its default ef_search=150 is fastest but has lower recall (0.913 at 100k); at ef_search=275, where recall matches the others (0.956), it is 2,545 QPS vs zvec 1,399 (1.8x) and Qdrant Edge 1,002. On ARM, vxdb walks the graph on 1-byte copies of the vectors while the others compare full floats. faiss and hnswlib, the usual defaults, were not measured, and the benchmark harness is not in the repository.

**Why tier C:** First-party, with stated hardware (M4 Mac mini, Docker), dataset, versions, medians of 3 runs and dates, but no published harness.

## Use it when

- You want an embedded vector store with zero Python dependencies and fast reopen
- You compare against Chroma or sqlite-vec for local RAG

## Skip it when

- You need quantization, sparse or multi-vector search (not supported)
- You need numbers against faiss or hnswlib (not measured)

## How it is fast

Exact search scans mmap'd vectors with SIMD; the HNSW graph is traversed over 1-byte vector copies on ARM, with persistence through mmap, SQLite and a WAL.

## What it costs

- HNSW graph built on one thread

## Problems with the evidence

- Default ef_search=150 trades recall for speed (0.913 at 100k)
- ARM runs traverse on 1-byte copies; x86 behaves differently
- No published harness

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | vxdb 0.6.9                        | **1,882**  | **203**     | **8.26**       | 204,784              | 0.059            |
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> | Qdrant Edge 0.9.0 (beta)          | 1,493      | 172         | 9.33           | 43,788               | 0.122            | | zvec 0.8.1                        | 1,043      | 83          | 15.97          | 40,184               | **0.021**        | | LanceDB 0.42.1 (no index)         | 213        | 29          | 49.71          | **268,781**          | 0.036            | | sqlite-vec 0.1.9          …
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> | vxdb 0.6.9, ef_search=275         | **0.986**         | 5,017      | **0.956**          | 2,545       | **6,064**            | 0.043            | | zvec 0.8.1                        | 0.985             | 2,470      | 0.955              | 1,399       | 3,760                | **0.007**        | | Qdrant Edge 0.9.0 (beta)          | 0.984             | 1,984      | **0.956**          | 1,002       …
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> | vxdb 0.6.9                        | 0.963             | **7,639**  | 0.913              | **4,085**   | **6,064**            | 0.043            |
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> Each engine ran alone in a Docker container on an M4 Mac mini in December 2026.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> These runs are on ARM, where vxdb walks the graph on 1-byte copies of the vectors. On x86 it compares full floats, as in 0.6.7.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> vxdb ran overnight from December 8 to 9, zvec HNSW on December 8, the rest on December 7.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> There it runs 2.0x as fast as zvec at 10k and 1.8x at 100k, and ahead of Qdrant Edge and Chroma at both sizes.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> At 100k, a LanceDB query used 7 cores. The others used one.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

> The data is arXiv title embeddings (InstructorXL, 768-d, cosine) at 10,000 and 100,000 vectors.
>
> — [github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe2…](https://github.com/getmykhan/vxdb/blob/b7f2bb84044acb632b6309930547a9a57fe29e2b/README.md)

</details>
