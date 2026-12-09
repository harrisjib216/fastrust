# Krira Chunker (Rust streaming text chunker for RAG, PyPI: krira-augment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, rayon)` · `MIT` · 🟡 stale

> A Rust streaming chunker for RAG whose '40x faster than LangChain' compares its own run with an unmeasured LangChain estimate.

| | |
|---|---|
| **Beats** | LangChain text splitters (claimed, not measured) |
| **Claimed result** | Krira 47.51 MB/s (42,448,765 chunks in 113.79 seconds) vs LangChain '~1-3 MB/s' (not measured); '40x' |
| **Workload** | Chunk a large CSV file into JSONL chunks |
| **Metric** | MB/s |
| **Last commit** | 2026-02-28 |
| **Platforms** | CPython wheels |
| **Install** | pip install krira-augment |
| **Links** | [repository](https://github.com/krira-labs/krira-chunker) · [documentation](https://pypi.org/project/krira-augment/) · [benchmark](https://github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab994e630c06d3dca/README.md#performance-benchmark) |

## Verdict

The '40x faster than LangChain' rests on a table in PROBLEMS_SOLVED.md that gives LangChain as '~1-3 MB/s', LlamaIndex '~2-4 MB/s' and Unstructured '~2-8 MB/s'. These are approximate figures with no harness, dataset or hardware, set against Krira's own 47-51 MB/s run. The only measured result is Krira alone: 42,448,765 chunks of a CSV in 113.79 seconds (47.51 MB/s), on unstated hardware, with rayon parallelism. No script runs LangChain on the same input. For scale, another project's published harness (konan, Apple M3 Pro) measured langchain-text-splitters' recursive splitter at 25 MB/s on prose, so the ~1-3 MB/s baseline is doubtful.

**Why tier D:** First-party; the baseline numbers are estimates, and only Krira's own run is shown.

## Use it when

- You need constant-memory chunking of very large files

## Skip it when

- You need a measured comparison with LangChain or chonkie (see konan or chonkie's own benchmarks)

## How it is fast

Streams the input file through rayon workers and a bounded channel to a JSONL writer, without holding the file in memory.

## What it costs

- Streaming output to JSONL rather than in-memory lists

## Problems with the evidence

- Baseline speeds are estimates
- Hardware not stated
- Multi-threaded

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Processing Speed** | ~1-3 MB/s | ~2-4 MB/s | ~2-8 MB/s | **47-51 MB/s** | | **Relative Speed** | 1x | 1.5x | 3x | **40x** |
>
> — [github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab9…](https://github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab994e630c06d3dca/PROBLEMS_SOLVED.md)

> Process gigabytes of text in seconds. **40x faster than LangChain** with **O(1) memory usage**.
>
> — [github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab9…](https://github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab994e630c06d3dca/README.md)

> Processing **42.4 million chunks** in **113.79 seconds** (47.51 MB/s).
>
> — [github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab9…](https://github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab994e630c06d3dca/README.md)

> 📊 Chunks Created:  42,448,765
>
> — [github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab9…](https://github.com/krira-labs/krira-chunker/blob/429b73141d0fe9a8484ea68ab994e630c06d3dca/README.md)

> | recursive | langchain-text-splitters | 25 MB/s | 1468 |
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

</details>
