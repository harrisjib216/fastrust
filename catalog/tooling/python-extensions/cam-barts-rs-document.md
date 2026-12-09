# rs_document (Rust LangChain Document, text splitter and Unstructured cleaners)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, Rayon)` · `MIT` · 🟡 stale

> Rust port of LangChain's Document splitter and Unstructured's cleaners; its 20-25x and 23,000 docs/s claims conflict with its own tables.

| | |
|---|---|
| **Beats** | LangChain's Document and RecursiveCharacterTextSplitter with Unstructured.io's cleaners (pure Python) |
| **Claimed result** | README: 20-25x speedup and ~23,000 documents/second. Docs: clean + split 203ms vs 9.0ms (22.6x); 10,000 documents 34m 12s vs 1m 31s (22.5x); 1 core 22.8 docs/s, 8 cores 109.9 docs/s. Single-core rs_document vs Python about 4.7x (derived from page data) |
| **Workload** | Cleaning and recursive character splitting of ~10KB text documents at 1000 characters |
| **Metric** | Time per document and documents per second |
| **Hardware** | AWS c5.2xlarge (8 vCPU, 16GB RAM), as stated |
| **Last commit** | 2025-12-04 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install rs-document |
| **Links** | [repository](https://github.com/cam-barts/rs_document) · [documentation](https://cam-barts.github.io/rs_document) · [benchmark](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md#benchmark-details) |

## Verdict

The performance page's figures contradict each other and no benchmark code is in the repository. It gives 9.0 ms per document for clean plus split (about 111 documents/s on one core) but 22.8 docs/s on 1 core and 109.9 docs/s on 8 cores for the same work, while the README and the same page claim ~23,000 documents/second, about 200 times the table's 8-core rate. The 22.6x batch speedup sets 8 cores against single-threaded Python: at the table's 1-core rate (7m 18s for 10,000 documents) the gain over Python's 34m 12s is about 4.7x (derived from page data). None of the numbers can be taken as measured.

**Why tier D:** First-party documentation with no benchmark script, inputs or versions; the tables are mutually inconsistent.

## Skip it when

- You need measured numbers: benchmark yourself against LangChain's splitter on your corpus

## How it is fast

Cleaners and the recursive splitter are reimplemented in Rust with in-place string edits, and clean_and_split_docs spreads documents across cores with Rayon.

## What it costs

- Reimplemented cleaners may not match Unstructured.io's behaviour on every input

## Problems with the evidence

- Batch speedups compare 8 Rust threads to single-threaded Python
- No benchmark code in the repository

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - **20-25x speedup** over pure Python (LangChain + Unstructured.io) - **~23,000 documents per second** processing speed
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/README.md)

> | **Clean + Split** | **203ms** | **9.0ms** | **22.6x** |
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

> | 10,000 | 34m 12s | 1m 31s | 22.5x |
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

> | 1 | 7m 18s | 22.8 docs/s | 100% |
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

> | 8 | 1m 31s | 109.9 docs/s | 60% |
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

> - Throughput: ~23,000 docs/second (8 cores)
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

> These benchmarks were run on typical cloud hardware: 8-core CPU (AWS c5.2xlarge), 16GB RAM.
>
> — [github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e…](https://github.com/cam-barts/rs_document/blob/2f96498bf1a9634526cf03a9f887e6ba7ff489a7/docs/explanation/performance.md)

</details>
