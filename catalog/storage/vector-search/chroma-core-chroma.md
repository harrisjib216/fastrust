# Chroma 1.0 (Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (core), with Python and JavaScript clients` · `Apache-2.0` · 🟢 active

> Open-source embedding database whose 1.0 release moved the core from Python to Rust; the vendor reports 3-5x faster local writes and queries.

| | |
|---|---|
| **Beats** | Chroma before 1.0, the same chromadb package with its earlier Python core, run locally with default settings |
| **Claimed result** | "4× faster for common write and query workflows": 3-5x faster writes and 3-5x faster queries on 1M OpenAI 1536 dimensional embeddings with default local settings on a 12 core M2 MacBook |
| **Workload** | Local (embedded) Chroma ingesting and querying 1M OpenAI 1536-dimensional embeddings with default settings. |
| **Metric** | throughput (writes and queries) |
| **Hardware** | 12-core Apple M2 MacBook |
| **OS** | macOS |
| **Measured** | 2025-03 |
| **Last commit** | 2026-11-28 |
| **Platforms** | macOS, Linux, Windows (Python and JavaScript packages) |
| **Install** | pip install chromadb |
| **Links** | [repository](https://github.com/chroma-core/chroma) · [benchmark](https://www.trychroma.com/project/1.0.0) |

## Verdict

Chroma reports local writes and queries 3-5x faster after moving its core to Rust, on 1M 1536-dimensional embeddings on an M2 MacBook, but the per-operation figures are only in a chart and no benchmark code, versions or run counts are given.

**Why tier D:** Vendor announcement with the dataset and laptop stated; the measurements themselves are in an image, with no published method or code.

## Use it when

- You already use local Chroma from Python: 1.0 is API-compatible and needs only an upgrade
- Multi-threaded ingestion or query sweeps from Python

## Skip it when

- You need verified numbers for your workload: measure against faiss, hnswlib or pgvector yourself

## How it is fast

The storage, indexing and query paths run in a Rust core shared with distributed Chroma, and requests from many Python threads run in parallel instead of serializing on the GIL.

## What it costs

- Minor behaviour changes from earlier versions, listed in the migration guide

## Problems with the evidence

- Vendor claim with figures only in a chart image and no published benchmark
- Single laptop, default settings, one dataset

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> local Chroma is 4× faster for common write and query workflows, thanks to a new core written in Rust.
>
> — [trychroma.com/project/1.0.0](https://www.trychroma.com/project/1.0.0)

> Write speed - 3-5x faster writes.
>
> — [trychroma.com/project/1.0.0](https://www.trychroma.com/project/1.0.0)

> Query speed - 3-5x faster queries.
>
> — [trychroma.com/project/1.0.0](https://www.trychroma.com/project/1.0.0)

> Dataset of 1M OpenAI 1536 dimensional embeddings. Using default local Chroma settings on a 12 core M2 Macbook.
>
> — [trychroma.com/project/1.0.0](https://www.trychroma.com/project/1.0.0)

</details>
