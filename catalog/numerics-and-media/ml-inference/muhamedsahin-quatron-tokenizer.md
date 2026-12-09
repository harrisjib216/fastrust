# QuatronTokenizer (Turkish-first morphological tokenizer in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, Rayon)` · `Apache-2.0` · 🟢 active

> Rust morphological tokenizer for Turkish, English, code and math; its 3-6x over tiktoken compares a different vocabulary at 16 threads against 8.

| | |
|---|---|
| **Beats** | tiktoken (o200k_base, cl100k_base, r50k_base) encode_ordinary_batch with num_threads=8 |
| **Claimed result** | Batch encode, Mixed: 87.3 MB/s vs 26.9 MB/s (o200k); English 112.1 vs 19.1 MB/s; Turkish 101.2 vs 19.4 MB/s; README: 3.2×–6.4× faster than tiktoken |
| **Workload** | Batch tokenization of repeated Turkish, English, code, LaTeX and mixed samples (256 or 128 documents per domain) |
| **Metric** | MB/s, median of 5 runs |
| **Hardware** | Unnamed Windows machine, 16 logical threads |
| **OS** | Windows |
| **Toolchain** | Release build with LTO=fat |
| **Last commit** | 2026-12-06 |
| **Platforms** | Python 3.11+ on Linux and Windows; crates quatron-core and quatron-cli |
| **Install** | pip install quatron-tokenizer |
| **Links** | [repository](https://github.com/muhamedsahin/quatron_tokenizer) · [documentation](https://pypi.org/project/quatron-tokenizer/) · [benchmark](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md#head-to-head-comparison-quatron-819k-vs-tiktoken) |

## Verdict

The 3.2x-6.4x is batch encoding throughput of a different tokenizer with a different 81.9K vocabulary, so its token ids cannot replace tiktoken's for any OpenAI-style model. The harness caps tiktoken at num_threads=8 while Quatron's encode_batch uses Rayon's default pool (16 threads on the 16-thread Windows machine), and the corpora are one short sample per domain repeated 128-256 times. Quatron also emits more tokens than tiktoken on English, code and math (e.g. 126,207 vs 72,192 tokens for code), so it does more output per byte. The numbers measure a different product, not a faster tiktoken.

**Why tier C:** First-party; the comparison script is public, but hardware is only 'Windows, 16 threads' and tiktoken's version is not stated.

## Use it when

- Training a new model, especially for Turkish, where you choose the tokenizer yourself

## Skip it when

- You need tokens for an existing GPT/OpenAI model: only tiktoken's vocabularies match
- English, code or math, where it produces more tokens than tiktoken

## How it is fast

Domain-routed rule-based and morphological segmentation in Rust, parallelised across documents with Rayon and released from the GIL.

## What it costs

- More tokens per byte on English, code and math than tiktoken

## Problems with the evidence

- Thread counts differ between the two sides
- Corpora are short samples repeated many times

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **3.2×–6.4× faster** than `tiktoken` across all domains
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> | Domain | `Quatron` (81.9K) | `tiktoken o200k` (200K) |
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> | **Mixed (All)** | **81,279** (2.70 B/tok, **87.3 MB/s**) | 55,552 (3.95 B/tok, 26.9 MB/s) |
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> | **English** | **38,143** (5.48 B/tok, **112.1 MB/s**) | 29,696 (7.04 B/tok, 19.1 MB/s) |
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> | **Turkish** | **73,471** (3.29 B/tok, **101.2 MB/s**) | 56,320 (4.30 B/tok, 19.4 MB/s) |
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> | **Code (Py/Rust)** | **126,207** (2.06 B/tok, **109.6 MB/s**) | 72,192 (3.61 B/tok, 20.2 MB/s) |
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> Full hardware benchmarks (`Windows`, 16 threads, LTO=fat)
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/README.md)

> _ = enc.encode_ordinary_batch(docs, num_threads=8)
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/bench/compare_tokenizers.py)

> # Batch encode (Rayon parallel)
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/bench/compare_tokenizers.py)

> "Turkish": [TURKISH_SAMPLE * 2 for _ in range(256)],
>
> — [github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508…](https://github.com/muhamedsahin/quatron_tokenizer/blob/b2bd30d26d7da8ac3508cdce1f4e9d49dc3a2091/bench/compare_tokenizers.py)

</details>
