# konan (Rust text chunkers for RAG with a Python API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, rayon, bpe-openai)` · `MIT` · 🟢 active

> Rust RAG chunkers for Python, about 13x faster than langchain-text-splitters for recursive splitting on one thread and about 3x for token chunking per core.

| | |
|---|---|
| **Beats** | langchain-text-splitters, chonkie, semchunk and semantic-text-splitter |
| **Claimed result** | 1 MB document: recursive 337 MB/s vs langchain-text-splitters 25 MB/s, semantic-text-splitter 185 MB/s, chonkie 89 MB/s; token 140 MB/s (all cores) / 72 MB/s (one thread) vs langchain 22 MB/s, semchunk 24 MB/s; sentence 1,119 MB/s all cores / 342 MB/s one thread vs chonkie 3 MB/s (configs differ) |
| **Workload** | Chunk the same 1 MB prose document (and a mixed-script Unicode document) with recursive (1000 chars / 200 overlap), token (cl100k, 512 / 64) and sentence strategies |
| **Metric** | decimal MB/s measured from Python, median of 5 runs |
| **Hardware** | Apple M3 Pro (12 cores) |
| **OS** | macOS |
| **Toolchain** | Python 3.12.10 |
| **Last commit** | 2026-07-29 |
| **Platforms** | CPython wheels |
| **Install** | pip install konan |
| **Links** | [repository](https://github.com/4thel00z/konan) · [documentation](https://pypi.org/project/konan/) · [benchmark](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md#benchmarks) |

## Verdict

The README states its own fairness caveats, and the committed benchmarks/bench.py matches them. Recursive splitting runs on one thread with identical configs: 337 MB/s vs langchain-text-splitters 25 MB/s and semantic-text-splitter 185 MB/s (the latter itself Rust). The token and sentence rows use all 12 cores; pinned to one thread, the README gives 72 MB/s token (vs langchain 22 MB/s, same 438 chunks) and 342 MB/s sentence. The sentence comparison with chonkie uses different configs, and the README says to read it as per-library cost, not head to head. Token encoding uses the bpe-openai crate rather than tiktoken, with tiktoken-equivalent output.

**Why tier A:** Public harness, stated hardware (Apple M3 Pro) and Python 3.12.10, median of 5 runs from the most typical of 17, with chunk counts shown for parity; first-party.

## Use it when

- You chunk large corpora for embedding with langchain or chonkie splitters

## Skip it when

- You need chonkie-style token-budget sentence grouping (konan groups by characters)

## How it is fast

Byte-level splitting with an ASCII fast path, a fast BPE encoder (bpe-openai), and paragraph-boundary fan-out across cores for large documents, with the GIL released.

## What it costs

- Recursive chunk boundaries differ slightly from langchain's (1298 vs 1468 chunks)

## Problems with the evidence

- Token and sentence headline rows use all 12 cores
- Sentence comparison uses different configs
- Laptop runs vary by ±10% (token up to 1.4×)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | recursive | **konan** | 337 MB/s | 1298 | | recursive | semantic-text-splitter | 185 MB/s | 1368 | | recursive | chonkie | 89 MB/s | 1413 | | recursive | langchain-text-splitters | 25 MB/s | 1468 | | token | **konan** | 140 MB/s | 438 | | token | semchunk | 24 MB/s | 616 | | token | langchain-text-splitters | 22 MB/s | 438 |
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> | sentence | **konan** | 1,119 MB/s | 1042 | | sentence | chonkie | 3 MB/s | 2124 |
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> Pinned to one   thread with `RAYON_NUM_THREADS=1` the same 1 MB document gives **342 MB/s   sentence** and **72 MB/s token**, with identical chunk counts.
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> - **The sentence and token rows are multi-core; the other libraries are   not.**
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> Sentence configs are not   directly comparable (konan groups by chars, chonkie by tokens)
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> _Benchmarked on Apple M3 Pro (arm64), Python 3.12.10. Decimal MB/s, median of 5 runs, measured from Python (the numbers you actually get).
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

> Read the   table rows as wall-clock on a 12-core laptop
>
> — [github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb25885…](https://github.com/4thel00z/konan/blob/e56fbd8b478eb910e9f312f4a2a58fb258850afc/README.md)

</details>
