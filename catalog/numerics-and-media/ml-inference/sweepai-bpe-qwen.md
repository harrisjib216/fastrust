# bpe-qwen (Qwen BPE tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟡 stale

> Qwen-only BPE tokenizer on GitHub's rust-gems bpe crate, measured 6x faster than Hugging Face tokenizers sequentially and 12x with 8 workers.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers (the Qwen tokenizer through transformers) |
| **Claimed result** | WikiText, 2,891 texts, 1.3M characters: sequential 6.40M vs 1.02M tokens/sec (6.28x); 8 workers 33.08M vs 2.64M tokens/sec (12.52x); identical 298,938 tokens |
| **Workload** | Encoding the WikiText dataset (2,891 texts, 1.3M characters) with the Qwen vocabulary, sequentially and with 8 parallel workers. |
| **Metric** | throughput (tokens/s) |
| **Measured** | 2025-09 |
| **Last commit** | 2025-09-26 |
| **Platforms** | CPython wheels |
| **Install** | pip install bpe-qwen |
| **Links** | [repository](https://github.com/sweepai/bpe-qwen) · [benchmark](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md) |

## Verdict

On WikiText (2,891 texts), the README measures 6.40M tokens/s sequentially against 1.02M for Hugging Face (6.28x) and 33.08M against 2.64M with 8 workers (12.52x), with identical token output. It covers only Qwen's vocabulary and pretokenizer, and the machine and library versions aren't given.

**Why tier C:** First-party; the benchmark scripts are in tests/, but no hardware, Python or tokenizers version is stated.

## Use it when

- You tokenize large volumes of text for Qwen models in Python

## Skip it when

- You use other model families: the pretokenizer is specific to Qwen
- You need the full Hugging Face tokenizer feature set (offsets, normalizers, training)

## How it is fast

Uses the rust-gems bpe crate's linear-time encoder instead of iterative merge passes, and replaces Qwen's lookahead pretokenization regex with a hand-written two-pass splitter.

## What it costs

- Narrow scope: one model family's vocabulary and pretokenizer

## Problems with the evidence

- Hardware, Python and tokenizers versions not stated
- Single dataset
- The repository has had no commits since September 2025

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Performance comparison with HuggingFace tokenizers on WikiText dataset (2,891 texts, 1.3M characters):
>
> — [github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317b…](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md)

> | **bpe-qwen** | **6.40M tokens/sec** | **6.28x** | | HuggingFace | 1.02M tokens/sec | 1.00x |
>
> — [github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317b…](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md)

> | **bpe-qwen** | **33.08M tokens/sec** | **12.52x** | **5.17x vs sequential** | | HuggingFace | 2.64M tokens/sec | 1.00x | 2.59x vs sequential |
>
> — [github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317b…](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md)

> ✅ **Token consistency verified**: All methods produce identical 298,938 tokens
>
> — [github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317b…](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md)

> using a two-pass approach instead of the base lookahead regex
>
> — [github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317b…](https://github.com/sweepai/bpe-qwen/blob/de4270fd0fdb25c329317e433ec20a317bf70a7a/README.md)

</details>
