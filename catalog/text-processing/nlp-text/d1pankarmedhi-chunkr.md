# chunkr (text chunking for RAG, against LangChain text splitters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust text chunker with Python bindings: 3x LangChain's recursive splitter and 13x Rust text-splitter on one core, but slower on BPE token chunks.

| | |
|---|---|
| **Beats** | LangChain's RecursiveCharacterTextSplitter (langchain-text-splitters), the usual Python RAG chunker, plus Chonkie, semchunk, LlamaIndex and the Rust text-splitter crate through its Python bindings |
| **Claimed result** | Recursive 1 MB: 2245 MB/s vs LangChain 747 MB/s (3.01x), text-splitter 172 MB/s; recursive 5 MB 2027 vs 673 MB/s; BPE tokens 37 MB/s vs Chonkie 153 MB/s (0.25x, loses); batch 3083 vs 674 MB/s (4.58x) |
| **Workload** | Splitting 1-5 MB of prose, 500 KB of Markdown, 200 KB of Python and 200 KB into cl100k token windows at matched chunk sizes, called from Python |
| **Metric** | throughput in MB/s (file bytes / wall time, median of 15 runs, chunker construction excluded) |
| **Hardware** | Apple M4 (10 threads) |
| **OS** | macOS 15.7.9 |
| **Toolchain** | Python 3.12.11, chunkr-rs 1.6.0 wheel from PyPI |
| **Measured** | 2026-10-11 |
| **Last commit** | 2026-10-11 |
| **Platforms** | Linux, macOS, Windows (Python wheels); Rust crate; WASM package |
| **Install** | pip install chunkr-rs  or  cargo add chunkr |
| **Links** | [repository](https://github.com/d1pankarmedhi/chunkr) · [documentation](https://docs.rs/chunkr) · [benchmark](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md) |

## Verdict

With the released 1.6.0 wheel on an Apple M4, recursive splitting of 1 MB of prose ran at 2,245 MB/s vs LangChain's 747 MB/s (3.0x) with identical chunk counts (1413 vs 1413), and 2,027 vs 673 MB/s at 5 MB; Rust text-splitter managed 172 MB/s (13.1x). Single-text runs use one core for chunkr; the Rayon batch path adds only 4.58x over a LangChain loop. The authors flag their own soft spots: BPE token chunking loses to Chonkie (0.25x) and LangChain (0.86x) because tiktoken dominates, the 507x fixed-width and 573x code multiples pit chunkr against a pathological character scanner and against tree-sitter, and the markdown and sentence rows do not produce the same chunks.

**Why tier A:** First-party, but the harness, corpora and raw samples are public, the machine, OS, Python and package versions are stated, and caveats are written up next to the numbers.

## Use it when

- Recursive or fixed-width character chunking of large corpora in a RAG ingestion pipeline
- Batch chunking many documents in parallel from Python

## Skip it when

- Exact BPE token-bounded chunks: Chonkie was 4x faster there
- Small inputs where chunker construction or interpreter start dominates

## How it is fast

Scans for separators with byte-level searches over the original string and returns zero-copy slices, converting to Python objects only at the end; a Rayon path chunks many documents in parallel with the GIL released.

## What it costs

- The fast PDF path (lopdf) recovers almost no text from Identity-H-encoded PDFs; the layout-aware extension is needed for real documents

## Problems with the evidence

- Fixed-width (507x) and code (573x) multiples are against a pathological LangChain scanner and a tree-sitter splitter respectively
- Markdown and sentence rows produce different chunks from the alternatives
- Memory use is not measured

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Rust chunking engine with native Python bindings: **2,000+ MB/s on prose, 3,200+ MB/s on code**, 2.9–33x faster than LangChain, Chonkie, `semchunk` and Rust `text-splitter` at matched chunk sizes.
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/README.md)

> ### Headline run: Apple M4 (10 threads), macOS 15.7.9, Python 3.12.11  Released wheel (`chunkr-rs==1.6.0` from PyPI), 15 reps, median.
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> | `recursive_1mb` (1000/200 chars) | **2245 MB/s** | langchain RecursiveCharacterTextSplitter 747 MB/s | **3.01x** | 1413 vs 1413 chunks | | `recursive_5mb` (1000/200 chars) | **2027 MB/s** | langchain RecursiveCharacterTextSplitter 673 MB/s | **3.01x** | 7057 vs 7060 |
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> | `token_cl100k_200kb` (512/50 tok) | 37 MB/s | chonkie TokenChunker(cl100k_base) 153 MB/s | **0.25x (loses)** | 62 vs 62 |
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> | `batch_100x50kb` (Rayon path) | **3083 MB/s** | langchain loop 674 MB/s | **4.58x** | 7010 vs 7010 |
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> `semantic-text-splitter` (the Rust `text-splitter` crate) and `semchunk` are far behind on   recursive splitting: 172 MB/s and 41 MB/s at 1 MB
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> Single-text throughput only exercises one core for `chunkr`; the `batch_100x50kb` case is the   one that shows the Rayon/GIL-released multi-document path
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/benchmarks/README.md)

> LangChain's 507× on fixed-width is its character-by-character scanner, and the Python column sets regex `CodeChunker` against tree-sitter `CodeSplitter` — same boundaries, far more machinery.
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/README.md)

> The one strategy where chunkr does *not* win is BPE token chunking, where tiktoken encoding dominates the run
>
> — [github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d…](https://github.com/d1pankarmedhi/chunkr/blob/446417c1527df6a5561706d1d9857d0e738d69dd/README.md)

</details>
