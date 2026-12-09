# text_chipper (token-budgeted Markdown-aware chunker for RAG, against LangChain's text splitters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `Apache-2.0` · 🟢 active

> Rust chunker for RAG that splits Markdown on structure under a strict token budget and ran about 10x faster than LangChain's splitter and 2.4x faster than a bare tiktoken window, single-core.

| | |
|---|---|
| **Beats** | langchain-text-splitters 1.1.3 with a cl100k_base token budget, the usual Python chunker for RAG pipelines; chonkie, semchunk, semantic-text-splitter and a plain tiktoken window alongside |
| **Claimed result** | Geometric mean over 12 workloads, single-core lane, MiB/s: text_chipper 37.1; tiktoken window 15.5 (2.4x); chonkie RecursiveChunker 9.2; semchunk 6.1; LangChain 3.6; semantic-text-splitter 3.2 (README: 3.9 to 11.6 times the other chunking libraries). 514.3 MiB WikiText-103 file: text_chipper 25 s (20.5 MiB/s) vs LangChain 106 s (4.9) vs semchunk 111 s (4.6) |
| **Workload** | Chunking synthetic prose, Markdown and code, real texts (PubMed, finance, Wikipedia, chat logs) and stress cases into 512-token chunks with cl100k_base and no overlap; and streaming a 514.3 MiB WikiText-103 file |
| **Metric** | throughput (MiB/s), median of five cold runs in fresh processes, geometric mean across workloads; memory growth |
| **Hardware** | GitHub Actions runner, AMD EPYC 9V45 (4 logical CPUs), 15.6 GB RAM |
| **OS** | Linux 7.0 (Azure kernel) |
| **Toolchain** | CPython 3.12.16; text-chipper 0.2.3 (commit d392ce3); chonkie 1.7.0, langchain-text-splitters 1.1.3, semchunk 4.1.1, semantic-text-splitter 0.33.3, tiktoken 0.14.0 |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Python wheels (PyPI) and a Rust crate; any platform PyO3 and maturin build for |
| **Install** | pip install text-chipper (or cargo add text_chipper) |
| **Links** | [repository](https://github.com/devel0mer/text-chipper) · [documentation](https://docs.rs/text_chipper) · [benchmark](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/benchmarks/results/20261117_133546/report.md) |

## Verdict

Over 12 workloads with a 512-token budget, single-core, text_chipper averaged 37.1 MiB/s against LangChain's 3.6 MiB/s (about 10x, derived from page data), chonkie's 9.2-9.5, semchunk's 6.1 and a bare tiktoken window's 15.5 (2.4x), while never exceeding the token limit; on a 514 MiB file it streamed at 20.5 MiB/s against LangChain's 4.9. It was not fastest on 2 of the 12 workloads, and the benchmarked version (0.2.3) predates the current 1.x.

**Why tier A:** First-party, but the harness, corpora lock file, raw results and environment (CPU, OS, Python and library versions, commit, load) are published; timings are medians of five cold runs in fresh processes.

## Use it when

- Ingestion pipelines that chunk large volumes of Markdown, documentation or code for embedding
- You need chunks guaranteed under the embedding model's token limit, which LangChain and token windows occasionally exceeded

## Skip it when

- Chunking is a negligible part of your pipeline next to embedding calls
- You rely on LangChain splitter semantics (separators, overlap behaviour) exactly

## How it is fast

The whole split runs in Rust with a native BPE tokenizer and without the GIL: the document is parsed into Markdown blocks (fences, list items, table rows) that are packed into chunks using estimated token counts, with exact recounts only when a chunk nears the budget and a cache for short repeated fragments; finished chunks are re-tokenized once in delivered form. LangChain's recursive splitter re-splits and re-counts candidate pieces in Python.

## What it costs

- Prepends heading context to delivered text by default (include_context=False turns it off, at lower speed in this benchmark)
- A compiled extension instead of a pure-Python dependency

## Problems with the evidence

- Benchmarked version 0.2.3; the crate is now 1.1.0
- One 4-vCPU CI runner; text_chipper was not fastest on 2 of 12 workloads (unbroken CJK and chat logs)
- Import and tokenizer loading are excluded from throughput

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - CPU: AMD EPYC 9V45 96-Core Processor (4 logical CPUs), RAM: 15.6 GB - OS: Linux-7.0.0-1019-azure-x86_64-with-glibc2.43; Python 3.12.16 (CPython)
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/benchmarks/results/20261117_133546/report.md)

> Versions: chonkie 1.7.0, langchain-text-splitters 1.1.3, numpy 2.5.5, semantic-text-splitter 0.33.3, semchunk 4.1.1, text-chipper 0.2.3, tiktoken 0.14.0
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/benchmarks/results/20261117_133546/report.md)

> **lane `single`, overlap 0**  | library | geomean MiB/s | workloads | | --- | ---: | ---: | | text_chipper (flat) | 26.8 | 12/12 | | chonkie RecursiveChunker | 9.2 | 12/12 | | LangChain | 3.6 | 12/12 | | semantic-text-splitter | 3.2 | 12/12 | | semchunk | 6.1 | 12/12 | | tiktoken window | 15.5 | 12/12 | | chonkie TokenChunker | 9.5 | 12/12 | | text_chipper | 37.1 | 12/12 |
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/benchmarks/results/20261117_133546/report.md)

> That is 2.4 times the throughput of a plain tiktoken window (15.5 MiB/s), and 3.9 to 11.6 times the throughput of the other chunking libraries.
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

> `text_chipper` is the fastest approach on 10 of 12 workloads.
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

> | text_chipper | `from_file_stream` | 25 s | 20.5 | 56 MB | 0 |
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

> | LangChain | 8 MiB blocks | 106 s | 4.9 | 98 MB | 10 of 292,611 | | semchunk | 8 MiB blocks | 111 s | 4.6 | 3.3 GB | 0 |
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

> we chunked a 514.3 MiB WikiText-103 file with 512-token chunks, `cl100k_base` and no overlap
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

> Timings are medians of five cold runs in fresh processes.
>
> — [github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876…](https://github.com/devel0mer/text-chipper/blob/82b43ef3138886c4f59476bf0876c24c0fb4592a/README.md)

</details>
