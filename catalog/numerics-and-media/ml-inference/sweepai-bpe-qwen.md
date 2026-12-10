# bpe-qwen (Qwen BPE tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟡 stale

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

**Why tier B:** The README's numbers are first-party with no hardware or versions, but an independent benchmark by a competing tokenizer (bytepair, August 2026, stated CPU, pinned versions, best of three cold rounds, reproducible script) measured the same single-thread comparison against Hugging Face tokenizers and found a similar 7x gap.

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
- The competing bytepair tokenizer's README (measured 2026-08-05 on a Xeon E5-2680 v4, bpe-qwen 0.1.5 against Hugging Face tokenizers 0.22.2 on the Qwen3 vocabulary, best of three cold rounds) found bpe-qwen 7.4x faster single-threaded on an 8 MB enwik8 slice (11.2 vs 1.51 MB/s) and 7.0x on cache-hostile CJK (11.6 vs 1.65 MB/s), but its vocabulary took 9.0 s to open against 367 ms, it matched the reference on 947 of 948 documents, and GigaToken was faster still (89.8 MB/s).

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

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

> Measured 2026-08-05 on an Intel Xeon E5-2680 v4 (14 cores, 28 threads, AVX2 without AVX-512) running Linux, gcc 13.3.
>
> — [github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd…](https://github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd60cd7e231b7d8887856e73fe75e8052d/README.md)

> Comparison implementations at pinned versions, all on the same Qwen3 vocabulary: HuggingFace `tokenizers` 0.22.2 (the Rust-backed Python package), GigaToken 0.10.0, bpe-qwen 0.1.5. Methodology: documents of approximately 8 KB split on line boundaries; input bytes per second; best of three rounds; every timed round constructs a fresh tokenizer instance
>
> — [github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd…](https://github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd60cd7e231b7d8887856e73fe75e8052d/README.md)

> | HuggingFace `tokenizers` | 367 ms | 1.51 MB/s | 11.7 MB/s | reference |
>
> — [github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd…](https://github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd60cd7e231b7d8887856e73fe75e8052d/README.md)

> | bpe-qwen | 9.0 s | 11.2 MB/s | no batch API | 947 of 948 documents |
>
> — [github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd…](https://github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd60cd7e231b7d8887856e73fe75e8052d/README.md)

> Synthetic random CJK, cache-hostile, single thread: bytepair 5.4 MB/s, GigaToken 16.5 MB/s, bpe-qwen 11.6 MB/s, HuggingFace `tokenizers` 1.65 MB/s.
>
> — [github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd…](https://github.com/Federated-Industrial-Laboratories/bytepair/blob/1403eafd60cd7e231b7d8887856e73fe75e8052d/README.md)

</details>
