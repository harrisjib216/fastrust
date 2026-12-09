# Temporal Hypergraph Engine (hypergraph-engine-native, Rust temporal knowledge graph for RAG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) with Python, gRPC, LangChain and LlamaIndex clients` · `SSPL-1.0` · 🟢 active

> A Rust temporal hypergraph store for RAG that answers multi-hop as-of queries about 8x faster than the same filter in NetworkX, in its own committed benchmark.

| | |
|---|---|
| **Beats** | An in-process NetworkX 3.4.2 property graph with the same temporal validity filter (and a naive-BFS variant), plus exact FAISS vector search |
| **Claimed result** | 12k entities / 60k facts, Apple M3: p50 0.530 ms vs 4.126 ms for temporal NetworkX (7.8x) and 5.082 ms for naive BFS (9.6x); exact FAISS k=5 0.598 ms (1.1x). 100k entities (sweep): 8.670 ms vs 52.1 ms for NetworkX temporal; FAISS k=5 6.155 ms is faster. Kaggle 100k (Xeon): 2.95 ms vs 23.7 ms (8.0x) |
| **Workload** | 1,000 three-hop temporal questions over 12,000 entities and 60,000 synthetic temporal facts, retrieved from Python through PyO3; sweep over 10k, 50k and 100k entities |
| **Metric** | p50 retrieval latency per query (embedding outside the timed region), plus recall and stale-fact rate |
| **Hardware** | Apple M3 (Phase 7 and sweep); 4-vCPU Intel Xeon @ 2.0 GHz for the Kaggle run |
| **OS** | macOS (Darwin arm64); Linux for the Kaggle run |
| **Toolchain** | Rust stable, Python 3.10.13, networkx 3.4.2, faiss 1.15.1, engine 0.1.0 (efd737f-dirty) |
| **Measured** | 2026-10-30 |
| **Last commit** | 2026-11-14 |
| **Platforms** | CPython wheels (in-process) or a gRPC server |
| **Install** | pip install hypergraph-engine-native |
| **Links** | [repository](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine) · [documentation](https://pypi.org/project/hypergraph-engine-native/) · [benchmark](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md) |

## Verdict

The README table matches the committed results/phase7/competitor.json (p50 0.530 ms vs 4.126 ms for temporal NetworkX, 5.082 ms for naive BFS: 7.8x and 9.6x). The temporal NetworkX contender returns the same facts (mean Jaccard 0.983), so the row isolates engine speed, and query embedding is outside the timed region for every contender. The committed scaling sweep also matches the README (100k entities: 8.670 ms vs 52.1 ms, about 6.0x (derived from page data)), but there exact FAISS (6.155 ms) is faster than the hypergraph. The baseline is pure-Python NetworkX, and the measured engine was version 0.1.0 from a dirty tree (git_sha efd737f-dirty), not the 2.0.1 release. The README links raw output for the 100K-entity Kaggle run (2.95 ms vs 23.7 ms, 8.0x), but results/extreme_scale/ is not committed.

**Why tier C:** First-party. The harness and result JSON are committed and the hardware is stated (Apple M3), but the Rust toolchain is just 'stable', the build was from a dirty tree, and the Kaggle run's raw output is missing.

## Use it when

- You keep a temporal knowledge graph in NetworkX and run multi-hop as-of queries from Python
- You need retrieval that drops superseded facts

## Skip it when

- You only need vector similarity: exact FAISS was as fast or faster at 100k entities
- SSPL licensing is a problem for your deployment

## How it is fast

Native adjacency over hyperedges with validity windows, traversed in Rust behind ArcSwap snapshots so reads take no lock; only the final facts cross into Python.

## What it costs

- SSPL-1.0 license
- p99 well above p50 because of snapshot reclamation and copy-on-write publish

## Problems with the evidence

- Baseline is pure-Python NetworkX
- Measured engine was 0.1.0 from a dirty tree
- Kaggle raw output (results/extreme_scale/) is not committed
- Sweep ran NetworkX on 100 queries per size
- Data is synthetic and template-generated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | ⚡ **Temporal Hypergraph (PyO3)** | **0.530 ms** | **11.1 ms** | 666 | **62.2%** | **36.2%** | **0.162** | **0.0%** |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> | NetworkX property graph, temporal filter | 4.126 ms | 79.1 ms | 666 | 62.3% | 36.3% | 0.162 | 0.0% | | NetworkX property graph, naive BFS (Graph RAG) | 5.082 ms | 78.8 ms | 689 | 49.0% | 11.8% | 0.118 | 45.1% | | FAISS exact, k=5 (Vector RAG) | 0.598 ms | 3.25 ms | 403 | 6.9% | 0.7% | 0.015 | 52.9% |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> | Property graph, naive BFS | **9.6×** | +13.2 pts | 1.3× | −45.1 pts | | Property graph, temporal filter | **7.8×** | −0.1 pts | 1.0× | — | | FAISS exact, k=5 | 1.1× | +55.3 pts | **9.1×** | −52.9 pts |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> 12,000 entities, 60,000 temporal facts (25,572 superseded or closed), 1,000 multi-hop questions about past dates where an outdated fact is usually a live distractor. Embedder: `all-MiniLM-L6-v2`. Hardware: Apple M3.
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> The temporal property graph applies the same validity filter and returns the same facts (mean Jaccard 0.983), so accuracy is identical by construction; that row isolates **engine speed**.
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> | 100,000 | 500,000 | **8.670 ms** | 76.7 ms | 52.1 ms | 6.155 ms | 5.207 ms |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> | **Temporal retrieval** | 100K entities, 500K facts, 1,000 three-hop questions | **2.95 ms p50**, **8.0×** faster than temporal NetworkX, **9.4×** faster than naive BFS, **0% stale facts** |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> | NetworkX, temporal filter | 23.7 ms | 583 ms | 51.4% | 0.125 | 0.0% |
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> 4-vCPU Intel Xeon @ 2.0 GHz, 32 GB RAM, Tesla T4 16 GB. Ingest and retrieval run on the CPU; the soak test runs vLLM on the T4. Raw output: `results/extreme_scale/`.
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/README.md)

> "git_sha": "efd737f-dirty"
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/results/phase7/competitor.json)

> "networkx_queries": 100
>
> — [github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cc…](https://github.com/Divyansh151005/Temporal-Hypergraph-Engine/blob/457ccc6cca18c1155ee0275c03b1f71c3f34d550/results/phase7/competitor_sweep.json)

</details>
