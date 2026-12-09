# tuetoken (Rust BPE tokenizer for Python, tiktoken- and transformers-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust BPE tokenizer that reproduces tiktoken and Hugging Face token ids and encodes tens of times faster than tiktoken even single-threaded.

| | |
|---|---|
| **Beats** | tiktoken 0.12.0 (encode_ordinary_batch) and Hugging Face tokenizers 0.22.2 / transformers 4.57.6; also gigatoken 0.11.0 and fastokens 0.3.7 |
| **Claimed result** | 1 GB cold corpus (o200k_base, 14 threads): 4.50 GB/s vs tiktoken 63 MB/s (71×) and HF tokenizers 9.5 MB/s (474×); one thread: 490.8 vs tiktoken 12.1 MB/s; startup 7.1–20.0 ms vs 84–348 ms for HF; 50 MB truncation to 512 tokens: 2.42 ms vs 10,602 ms for HF (4,381×) |
| **Workload** | Encoding a 1 GB text corpus split on <\|endoftext\|> with o200k_base; loading tokenizers; truncating 1000x50 KB documents to 512 tokens |
| **Metric** | MB/s (median of 3 fresh-process runs for tuetoken, 1 run for tiktoken/HF); ms |
| **Hardware** | Apple M4 Max, 14 cores |
| **OS** | macOS (arm64) |
| **Toolchain** | Python 3.12.9; tuetoken 0.1.10 |
| **Last commit** | 2026-12-05 |
| **Platforms** | CPython wheels |
| **Install** | pip install tuetoken |
| **Links** | [repository](https://github.com/tuetoken-org/tuetoken) · [documentation](https://pypi.org/project/tuetoken/) · [benchmark](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/results_vs_all.json) |

## Verdict

The published harness and results file support the corpus numbers: on a 1 GB corpus with o200k_base, tuetoken encodes 490.8 MB/s on one thread against tiktoken's 12.1 MB/s (about 40x, derived from page data) and 4.50 GB/s against 63 MB/s on 14 threads (the headline 71x), with identical token ids. The 4,381x over transformers is a different algorithm rather than a faster one: tuetoken truncates in O(max_tokens) instead of tokenizing whole 50 KB documents and then cutting them to 512 tokens.

**Why tier C:** First-party; the benchmark script and a results JSON with CPU, Python and library versions are public, but the corpus is a path passed on the command line and never identified, and no Rust build settings are given.

## Use it when

- Bulk tokenization of training corpora or logs from Python
- Services that pay tokenizer load time on start-up (7-20 ms load)
- Truncating long documents to a few hundred tokens

## Skip it when

- Tokenization is a small share of your pipeline's time
- You rely on a tokenizer type tuetoken does not reproduce (it refuses to load rather than mistokenize)

## How it is fast

Pre-tokenized chunks are resolved with one probe into a table shared by all threads, pre-seeded with the vocabulary and grown with every newly merged chunk, so repeated words are never re-merged; the merger is linear-time, documents are split and encoded in Rust from one bytes buffer, and outputs go to flat NumPy buffers.

## What it costs

- Young project (0.1.x)
- Learned-chunk cache memory (128 MB cap by default)

## Problems with the evidence

- The corpus behind the 1 GB figures is not identified
- tiktoken and HF were run once per thread count; tuetoken three times
- The 4,381x truncation figure reflects early stopping, not faster BPE
- The chunk cache helps most on natural text with repeated words; its memory grows to a 128 MB default cap

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> 4.5 GB/s cold, up to 9.0 GB/s warm — 2.5–24× faster than `gigatoken`, 71× faster than `tiktoken`, and up to 4,381× faster than 🤗 `tokenizers`/`transformers`.
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/README.md)

> | **Cold 1 GB corpus** (`o200k_base`, fresh process, 14T) | **4.50 GB/s** | 1.79 GB/s | 63 MB/s | 9.5 MB/s | **2.5× vs gt** · **7.7× vs ft** · **71× vs tk** · **474× vs HF** |
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/README.md)

> | **Startup (`o200k` / `Qwen3` / `DeepSeek` / `Gemma-3`)** | **7.1–20.0 ms** | 139–260 ms | — | 84–348 ms |
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/README.md)

> | **50 MB truncation** (`1000×50KB`, `Qwen2.5`, `max_length=512`) | **2.42 ms (R) / 2.57 ms (L)** | 14.23 ms (R only) | — | 10,602 ms | **5.9× vs gt** · **4,381× vs HF**
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/README.md)

> "cpu": "Apple M4 Max",     "machine": "arm64",     "cores": 14,     "python": "3.12.9",
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/results_vs_all.json)

> "tiktoken": "0.12.0",       "tokenizers": "0.22.2",       "transformers": "4.57.6"
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/results_vs_all.json)

> "tuetoken": [         {           "threads": 1,           "mbps": 490.8,
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/results_vs_all.json)

> "tiktoken": [         {           "threads": 1,           "mbps": 12.1,
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/results_vs_all.json)

> ntok += sum(map(len, enc.encode_ordinary_batch(docs[i : i + step], num_threads=threads)))
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/tools/bench/bench_vs_all.py)

> Every chunk is resolved with one probe into a table shared by all threads: it starts with the vocabulary's own chunks, and anything else is merged once and added
>
> — [github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8…](https://github.com/tuetoken-org/tuetoken/blob/08484aea25177a391b299541e36a8dd39ea20a0c/README.md)

</details>
