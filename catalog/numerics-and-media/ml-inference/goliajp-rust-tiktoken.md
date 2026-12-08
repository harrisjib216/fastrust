# tiktoken (goliajp's pure-Rust BPE tokenizer crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 (embedded vocabularies keep their publishers' licenses)` · 🟢 active

> Pure-Rust tiktoken-compatible encoder claiming 22-76x tiktoken-rs on repeated text; versus HF tokenizers 0.23 it claims at least 3.8x.

| | |
|---|---|
| **Beats** | tiktoken-rs 0.12 and OpenAI's Python tiktoken 0.14 for the headline; Hugging Face tokenizers 0.23 and the 1.0 release candidate, fastokens and others in a second table |
| **Claimed result** | Apple M6 Mac mini, one thread, cl100k_base encode: English prose (45 KB) 15.9 µs vs 701 µs for tiktoken-rs 0.12 (44x) and 823 µs for Python tiktoken (52x); code (3.9 KB) 76x and 85x; 13-byte string 22x and 29x. Second table: English prose 16.0 µs vs 25.9 µs for tokenizers 1.0-rc.5 and 30.1 µs for fastokens 0.3.7; tokenizers 0.23 at least 3.8x slower on every row. First encounter with caches cleared: 1.5–5.7x fastokens. Intel Core i7-10700K: English prose 36.2 µs vs 80.4 µs for tokenizers 1.0-rc.5 |
| **Workload** | One text at a time through encode with the cl100k_base vocabulary, after an id-for-id check: strings from 13 bytes to a 200 KB book, including CJK prose, an adversarial CJK corpus without repeated pieces and code; each figure is the median of 9 rounds of the same text encoded hundreds to thousands of times after 50 warmup calls. |
| **Metric** | time per encode (median) |
| **Hardware** | Apple M6 Mac mini; Intel Core i7-10700K (x86-64 table) |
| **OS** | macOS (M6); Linux (i7-10700K) |
| **Toolchain** | tiktoken 5.7.3 and 5.7.4 (bench-compare figures from 2026-12-02); tiktoken-rs 0.12, Python tiktoken 0.14, tokenizers 1.0-rc.5, fastokens 0.3.7; rustc version not stated (edition 2024) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target, with SIMD scanners on NEON, SSE2/AVX2 and wasm simd128; WASM package on npm |
| **Install** | cargo add tiktoken |
| **Links** | [repository](https://github.com/goliajp/rust-tiktoken) · [documentation](https://docs.rs/tiktoken) · [benchmark](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md) |

## Verdict

The crate claims 22-76x tiktoken-rs and 29-85x Python tiktoken on one thread, with ids checked first. But each timing encodes the same short text thousands of times, several corpora are snippets repeated 20 to 50 times, and the crate keeps merge results in a lookup table shared across calls while tiktoken-rs has no cache, so the ratios mostly measure reuse. Against the default the claim is modest: tokenizers 0.23 was at least 3.8x slower, and the tokenizers 1.0 release candidate is within 1.6x on English prose. Its only cold-cache figure is against fastokens, 1.5-5.7x. There is no independent measurement.

**Why tier C:** First-party numbers from public harnesses with the CPU, competitor versions and dates stated and ids checked before timing; no rustc version and no independent run.

## Use it when

- You count or encode tokens for OpenAI-style vocabularies or the open models it bundles, from Rust or WASM, without a runtime regex engine.
- Your inputs repeat across calls (chat histories, templates), which is the regime its benchmarks measure.

## Skip it when

- You need ids identical across versions: 3.6.0, 3.8.0 and 5.0.0 corrected ids that diverged from the reference tokenizers.
- You need offsets, normalizers or non-BPE models: it is a BPE encoder for the encodings it ships.

## How it is fast

Instead of a regex, each encoding's split pattern is reproduced by a table-driven scanner, with SIMD deciding piece starts 64 bytes at a time for cl100k and o200k. Vocabulary lookups use tables layered by key size, short pieces merge with a stack linear scan and long ones with a heap, and merge results for pieces not in the vocabulary are added to a shared lookup table so later calls reuse them.

## What it costs

- The shared lookup table grows with the distinct pieces it has seen.
- Some vocabularies it bundles carry use restrictions (Llama, Mistral, DeepSeek licenses), enabled per vendor feature.

## Problems with the evidence

- Every timing re-encodes one text thousands of times after 50 warmup calls, and the crate's shared table keeps merge results across calls; the competitors it beats by 22-76x (tiktoken-rs, Python tiktoken) have no cache, so the headline ratios largely measure reuse.
- Several corpora are a snippet repeated (code 20 times, mixed CJK 50 times); the adversarial CJK corpus only limits repeats within one input.
- The cold-cache comparison is given only against fastokens; no cold figure is published against tiktoken-rs or tokenizers.
- The README changes often (several releases a week in late 2026); figures are from 2026-12-02 and 2026-12-03.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Token outputs are asserted identical across implementations before anything is timed; each figure is one full pass over the corpus, median of 9 rounds after warmup.
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> #### Native — Apple M6 Mac mini, single thread, `encode`
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | Corpus | Python tiktoken 0.14 | tiktoken-rs 0.12 | **tiktoken** | vs rs | vs Python |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | short (13 B) | 560 ns | 417 ns | **19 ns** | **22x** | **29x** |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | English prose (45 KB) | 823 µs | 701 µs | **15.9 µs** | **44x** | **52x** |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | code (3.9 KB) | 129 µs | 115 µs | **1.5 µs** | **76x** | **85x** |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | English prose (45 KB) | **16.0 µs** | 30.1 µs | 25.9 µs | 24.0 µs | 52.4 µs | 40.4 µs | 301 µs |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> Hugging Face tokenizers 0.23 — was at least 3.8x slower on every row
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> **First encounter** (caches cleared, one thread): 1.5–5.7x faster than fastokens
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> #### On x86-64 — Intel Core i7-10700K, Linux, one thread, cl100k_base, `encode`
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | English prose (45 KB) | **36.2 µs** | 61.0 µs | 80.4 µs | 52.8 µs | 76.0 µs | 92.3 µs |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> | Repeated pieces | Merge results of non-vocabulary pieces are added to the shared lookup table, so every thread reuses them; long pieces have their own thread-local and shared caches | none | none |
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/tiktoken/README.md)

> fn median_ns(text: &str, mut f: impl FnMut(&str) -> usize) -> f64 {     for _ in 0..50 {
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/bench-compare/src/main.rs)

> print(results)\n".repeat(20),
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/bench-compare/src/main.rs)

> 3.6.0, 3.8.0 and 5.0.0 corrected token ids that diverged from the reference tokenizers
>
> — [github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe5…](https://github.com/goliajp/rust-tiktoken/blob/c04432770ae8dcfe104066cdabfe57b109c41a13/README.md)

</details>
