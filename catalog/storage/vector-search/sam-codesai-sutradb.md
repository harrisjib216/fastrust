# SutraDB (embedded hybrid vector search engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust with Python (PyO3) and Node.js (napi-rs) bindings` · `MIT` · 🟢 active

> An embedded Rust vector database (HNSW, BM25, sparse and ColBERT) that built 1.9x faster than ChromaDB and answered queries about 5x faster, filtered ones over 200x, on the same host.

| | |
|---|---|
| **Beats** | ChromaDB 1.5.9 (PersistentClient), the common embedded vector store for Python RAG applications, with the same HNSW settings |
| **Claimed result** | 100,000 × 768d, HNSW M=16, ef_construction=100, ef_search=128: ingest + build 41.71 s vs 77.80 s (1.87x); unfiltered p50 0.398 ms vs 1.961 ms (4.9x), recall@10 100.00% vs 99.90%; 1%-filtered p50 0.183 ms vs 48.018 ms (263x); cold open + first query 96.6 ms vs 511.7 ms (5.3x); cold RSS 274.2 vs 437.7 MiB; build peak RSS 1,179.6 vs 961.0 MiB (higher); disk 334.8 vs 383.8 MiB. 1-bit BQ: build 5.14 s, recall@10 92.10% |
| **Workload** | Insert 100,000 normalized 768-dimensional vectors in 250 clusters (seed 42) with a tenant_id field, build HNSW, then run 100 unfiltered and 100 filtered (1% selectivity) top-10 queries against exact NumPy ground truth; build/query and cold-restart phases each in a fresh Python subprocess. |
| **Metric** | build time, query latency (p50/p99), recall@10, memory and disk |
| **Hardware** | AMD EPYC 7763 (2 vCPUs, AVX2/FMA), 7.8 GiB RAM |
| **OS** | Linux x86_64 |
| **Toolchain** | Release profile opt-level 3, lto = "thin"; Python 3.12.3, numpy 2.5.5; rustc not stated |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux x86_64 and aarch64, macOS ARM64, Windows x64 |
| **Install** | pip install sutradb-core or npm install sutradb-core; a standalone sutradb-server binary |
| **Links** | [repository](https://github.com/Sam-CodesAI/SutraDB) · [benchmark](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md) |

## Verdict

With matched HNSW parameters on 100,000 768-d vectors and the same 2-vCPU host, SutraDB 5.6.0 built the index 1.87x faster, answered unfiltered queries at 0.398 ms vs 1.961 ms p50 at equal or better recall, filtered queries at 1% selectivity at 0.183 ms vs 48.018 ms, and reopened in 96.6 ms vs 511.7 ms; build-time peak memory was higher and the 1-bit quantized mode gives up recall (92.10%).

**Why tier A:** First-party, but the comparison script is in benches/, the report states the CPU, RAM, library versions, dataset generator and seed, the HNSW settings and the recall against exact ground truth, and lists the cases where SutraDB loses; rustc is not stated.

## Use it when

- Embedded RAG or search in Python or Node.js where ChromaDB's filtered queries or restart time are a bottleneck
- Selective metadata filters on top of vector search

## Skip it when

- Memory-tight bulk ingestion: its one-shot insert peaked about 219 MiB higher than ChromaDB's batched inserts
- You need ChromaDB's client-server ecosystem and integrations

## How it is fast

SIMD distance kernels over a contiguous vector arena, roaring-bitmap metadata indexes that filter before the graph search instead of after, and an mmap-able persisted index (SUTRAIDX v2) that reopens without deserializing every document.

## What it costs

- Higher transient peak memory during one-shot ingest
- A younger project with frequent major versions

## Problems with the evidence

- One small host (2 vCPUs) and one synthetic clustered dataset of 100,000 vectors
- The comparison used SutraDB 5.6.0 and gives no date; the repository is now at 6.x
- The 263x filtered result reflects how ChromaDB applies filters at 1% selectivity, not raw distance speed
- 1-bit BQ mode trades about 8 points of recall for its fast build

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> - **Host:** `AMD EPYC 7763 64-Core Processor` (2 vCPUs), `7.8 GiB` RAM, Linux `x86_64`
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> - **Versions Tested:** `chromadb==1.5.9`, `sutradb-core==5.5.0` (baseline from `ecd5998`), and `sutradb-core` `v5.6.0` (branch `v5.6-coldstart-ram-hnsw`, `numpy==2.5.5`, Python `3.12.3`)
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> - **Dataset:** `100,000 × 768d` normalized Cosine clustered vectors (`250` clusters, `seed=42`, `noise_std=0.035`, raw FP32 size = `293.0 MiB`)
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> - **Matched HNSW Config:** Cosine space, `M=16`, `ef_construction=100`, `ef_search=128`, ChromaDB batch insert = `5,000` docs/batch
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> | **ChromaDB 1.5.9** (`PersistentClient`) | 77.80 | 77.80 | 1,285 | 1.961 / 2.468 | 504.2 | 99.90% | 48.018 / 71.781 | 20.4 | 99.20% | 933.6 steady / 961.0 peak | 437.7 | 383.8 | 511.7 (75.9 + 435.8) | PASS (exact) |
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> | **SutraDB v5.6.0** (`HNSW`) | **41.71** | **43.47** | **2,397** | **0.398** / 0.809 | **2,269.5** | **100.00%** | **0.183** / **0.231** | **5,320.6** | **100.00%** | **900.4 steady** (293.0 vec + 32.7 HNSW) / 1,179.6 peak | **274.2** | 334.8 | **96.6** (92.2 + 4.4) | PASS (exact) |
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> but unfiltered recall (`92.10%`) trades `7.8–7.9%` accuracy vs. FP32 HNSW
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> * **Clean Sweep on HNSW:** `1.87x` faster ingest+HNSW build (`41.71 s` vs. `77.80 s`), `4.9x` lower unfiltered P50 (`0.398 ms` vs. `1.961 ms`, `100.00%` Recall@10), `263x` faster 1%-filtered P50 (`0.183 ms` vs. `48.018 ms`), `5.3x` faster cold restart (`96.6 ms` vs. `511.7 ms`)
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/README.md)

> | **SutraDB v5.6.0** (`1-Bit BQ`, heap index + mmap FP32) | **5.14** |
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/README.md)

> giving a `218.6 MiB` higher transient build peak
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/benches/CHROMA_COMPARISON.md)

> lto = "thin"
>
> — [github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87…](https://github.com/Sam-CodesAI/SutraDB/blob/0654f5a946cf72e90cb5e5a56751e87f0ad939e7/Cargo.toml)

</details>
