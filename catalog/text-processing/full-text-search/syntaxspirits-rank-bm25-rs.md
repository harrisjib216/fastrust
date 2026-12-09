# rank-bm25-rs (bit-identical Rust replacement for rank_bm25, PyPI: rank-bm25-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, rayon for batch scoring)` · `Apache-2.0` · 🟢 active

> A drop-in Rust rank_bm25 with bit-identical scores, 635-952x faster per query through an inverted index and 4-6x faster indexing.

| | |
|---|---|
| **Beats** | rank_bm25 0.2.2 (BM25Okapi) |
| **Claimed result** | get_scores 16.05 vs 0.025 ms (635×) at 10,000 docs, 58.27 vs 0.065 ms (904×) at 29,482, 187.58 vs 0.197 ms (952×) at 100,000; build 1.84 vs 0.32 s (5.9×) to 20.79 vs 4.86 s (4.3×) |
| **Workload** | Index tokenised news and PubMed documents; score 6-token queries with BM25Okapi |
| **Metric** | ms per query (median), s per index build |
| **Hardware** | Apple M1 Pro, 8 cores |
| **OS** | macOS 14.5 |
| **Toolchain** | CPython 3.13.9, rank-bm25-rs 0.1.0 |
| **Last commit** | 2026-11-15 |
| **Platforms** | CPython wheels; Rust crate rank-bm25 |
| **Install** | pip install rank-bm25-rs |
| **Links** | [repository](https://github.com/SyntaxSpirits/rank-bm25-rs) · [documentation](https://pypi.org/project/rank-bm25-rs/) · [benchmark](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md) |

## Verdict

BENCHMARKS.md matches the committed m1-pro.json. Single-query get_scores takes 16.05 vs 0.025 ms on 10,000 documents (635×) and 187.58 vs 0.197 ms on 100,000 (952×). Index builds are 5.9× to 4.3× faster. The corpus is real text from three pinned Hugging Face test splits, and every timed query's scores were checked identical to rank_bm25's; a separate parity run shows 0/200 differing on every split and variant. The query speedup is algorithmic: an inverted index visits only matching documents, where rank_bm25 loops over every document in Python. The multi-threaded get_scores_many is reported in a separate column, not in the headline. Caveats: rank_bm25's build is a single run against a median of three; the 100,000-document corpus repeats the 29,482 real documents; and faster Python BM25 libraries such as bm25s are not compared.

**Why tier A:** Public harness, pinned datasets, committed raw JSON, stated hardware and Python version; first-party.

## Use it when

- You use rank_bm25 (directly or via LangChain's BM25Retriever) and want the same scores faster

## Skip it when

- You can change scores or libraries freely (bm25s and full-text engines were not compared)

## How it is fast

Keeps an inverted index so a query visits only documents containing its terms, while repeating NumPy's floating-point order for identical scores.

## What it costs

- get_scores_many returns a dense matrix of 8 bytes per query and document

## Problems with the evidence

- 100,000-document corpus repeats documents
- Baseline build is a single run
- bm25s not compared

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> ## Apple M1 Pro, 8 cores, macOS 14.5, CPython 3.13.9, rank-bm25-rs 0.1.0
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> | 10,000 | 6.7M | 1.84 s | 0.32 s | 5.9× |
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> | 100,000 | 106.0M | 20.79 s | 4.86 s | 4.3× |
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> | 10,000 | 16.05 ms | 0.025 ms | 635× | 0.017 ms |
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> | 29,482 | 58.27 ms | 0.065 ms | 904× | 0.045 ms |
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> | 100,000 | 187.58 ms | 0.197 ms | 952× | 0.111 ms |
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> Index building is one run for `rank_bm25` and the median of three for `rank-bm25-rs`.
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> the 100,000-document corpus repeats them
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/BENCHMARKS.md)

> "query_speedup": 951.9
>
> — [github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2…](https://github.com/SyntaxSpirits/rank-bm25-rs/blob/8b4b53d4b4a6383061974df2de3a661a1c9282a6/bindings/python/benchmarks/results/m1-pro.json)

</details>
