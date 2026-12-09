# gtars-tokenizers (genomic interval tokenization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust with Python, R, WebAssembly and CLI bindings` · `MIT` · 🟢 active

> Rust genomic-interval tokenizer with Hugging Face-style APIs; about 2-3x faster than bedtools/BEDOPS on million-interval universes and on par with bedtk.

| | |
|---|---|
| **Beats** | bedtools and BEDOPS interval overlap (C++), with bedtk (C) as the fastest existing tool |
| **Claimed result** | Around 2- 3x faster than bedtools and bedops for universes with >1 million intervals, comparable to bedtk, across 1m, 100k and 10k query regions |
| **Workload** | Assign query genomic intervals (1M, 100k and 10k regions) to overlapping regions of a fixed universe of more than one million intervals, with the BITS and AIList overlap methods. |
| **Metric** | time |
| **Measured** | 2025-11 |
| **Last commit** | 2026-11-20 |
| **Platforms** | Linux, macOS, Windows; Python wheels (gtars), R package, wasm |
| **Install** | pip install gtars (Rust: cargo add gtars-tokenizers) |
| **Links** | [repository](https://github.com/databio/gtars) · [documentation](https://docs.rs/gtars-tokenizers) · [benchmark](https://arxiv.org/html/2511.01555v1) |

## Verdict

The paper's benchmark maps 10k, 100k and 1M query regions onto a universe of more than a million intervals. The Rust tokenizer is about 2-3x faster than bedtools and BEDOPS and on par with bedtk, so it matches the fastest C tool rather than beating it. The numbers come only from a figure, with no hardware, versions or raw timings.

**Why tier D:** First-party, and the runtimes are only in a figure; the text gives a directional 2-3x range with no machine or tool versions.

## Use it when

- You tokenize genomic intervals against a fixed universe for machine learning in Python or R
- You want in-memory overlap queries without shelling out to bedtools

## Skip it when

- You already use bedtk for raw overlap speed: the paper shows parity
- You need general interval arithmetic beyond overlap-to-universe assignment

## How it is fast

The universe is indexed once in memory (binary interval search tree or augmented interval list) and queries are answered in-process, instead of general-purpose interval tools that read and sort BED files per invocation.

## What it costs

- Specialised to universe-based tokenization rather than general interval operations

## Problems with the evidence

- First-party benchmark, numbers only in a figure
- No hardware or tool versions stated
- bedtools and BEDOPS are general-purpose CLI tools; part of the gap is file I/O and process overhead

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> For large universes with >1 million intervals (like those used in genomic interval machine learning), gtars-tokenizers is around 2- 3x faster than bedtools and bedops , while being comparable to bedtk . This pattern holds across different query sizes (1M, 100k, and 10k regions)
>
> — [arxiv.org/html/2511.01555v1](https://arxiv.org/html/2511.01555v1)

> We compare gtars/tokenizers to bedtools , bedops , and bedtk . These tools focus on general-purpose genomic interval arithmetic and are not optimized for machine learning applications.
>
> — [arxiv.org/html/2511.01555v1](https://arxiv.org/html/2511.01555v1)

> gtars/bits , which uses binary interval tree search (BITS) 21 , and gtars/alist , which uses an augmented interval list (AIList) 13 . Both methods are implemented in Rust for performance and memory efficiency.
>
> — [arxiv.org/html/2511.01555v1](https://arxiv.org/html/2511.01555v1)

</details>
