# rapidbm25 (Rust drop-in replacement for rank_bm25)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> A Rust implementation of rank_bm25's BM25Okapi, BM25L and BM25Plus classes with identical scores, scoring queries over a 16,000-chunk corpus about 1,470x faster than rank_bm25.

| | |
|---|---|
| **Beats** | rank_bm25 0.2.2 (pure Python with NumPy) |
| **Claimed result** | 16,000 chunks, 200 queries: index build 0.433 s vs 0.119 s (3.6×); get_scores x 200 4.225 s vs 2.87 ms (1,470×); end to end (tokenize + score + top-10) 4.322 s vs 53.6 ms (81×) with np.lexsort, 16.4 ms (263×) with top_n |
| **Workload** | BM25Okapi over 16,000 chunks of Python stdlib sources and docs (mean 193 tokens, vocabulary 58,073) with 200 held-out queries |
| **Metric** | median of 5 rounds, each implementation once per round in a fresh process |
| **Hardware** | Intel Xeon (Sapphire Rapids) KVM guest, 8 vCPU (shared VM) |
| **OS** | Linux x86_64 |
| **Toolchain** | CPython 3.13.5, numpy 2.5.4; rank_bm25 0.2.2 |
| **Last commit** | 2026-11-29 |
| **Platforms** | CPython wheels |
| **Install** | pip install rapidbm25 |
| **Links** | [repository](https://github.com/Maverick0351a/rapidbm25) · [documentation](https://pypi.org/project/rapidbm25/) · [benchmark](https://github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed72925891f8886996ab0/README.md#benchmarks) |

## Verdict

On 16,000 real chunks and 200 held-out queries, rapidbm25 builds the BM25Okapi index in 0.119 s against 0.433 s and scores all 200 queries in 2.87 ms against 4.225 s for rank_bm25, with the same constructor and scores; end to end with tokenization and top-10 selection the gain is 81x with NumPy sorting or 263x with its Rust top_n.

**Why tier A:** First-party, but CPU, vCPU count, CPython and NumPy versions, round structure (5 rounds, fresh processes, rotated order) and the benchmark script are stated; the README notes the VM was shared.

## Use it when

- RAG or search prototypes built on rank_bm25 that score many queries
- Hybrid retrieval where BM25 runs per request

## Skip it when

- You already use a search engine or bm25s, which are not rank_bm25 drop-ins but are also fast

## How it is fast

The index is an inverted posting list in Rust, so a query touches only documents containing its terms, where rank_bm25 walks per-document Python dicts for every term; top_n selects the best documents with a partial sort instead of sorting every score.

## What it costs

- Native wheels rather than a pure-Python dependency

## Problems with the evidence

- Shared VM; the README asks readers to treat small gaps as noise
- No date for the main table
- End-to-end speed with NumPy lexsort is dominated by sorting all scores, so how results are selected matters

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Workload: 16,000 chunks of Python stdlib sources and docs (mean 193 tokens, vocab 58,073), 200 held-out queries (mean 8.7 tokens), `BM25Okapi`. Machine: Intel Xeon (Sapphire Rapids) KVM guest, 8 vCPU, Linux x86_64, CPython 3.13.5, numpy 2.5.4. Shared VM, so treat small gaps as noise.
>
> — [github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed729258…](https://github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed72925891f8886996ab0/README.md)

> 5 rounds; in each round every implementation runs once in a fresh process, in rotated order.
>
> — [github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed729258…](https://github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed72925891f8886996ab0/README.md)

> | rank_bm25 0.2.2 | 0.433 s | 4.225 s | 4.322 s | | rapidbm25, top-10 via `np.lexsort` | **0.119 s (3.6×)** | **2.87 ms (1,470×)** | 53.6 ms (81×) | | rapidbm25, `top_n(q, 10)` | 0.124 s | 2.90 ms | **16.4 ms (263×)** |
>
> — [github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed729258…](https://github.com/Maverick0351a/rapidbm25/blob/02e828455f2fb278555ed72925891f8886996ab0/README.md)

</details>
