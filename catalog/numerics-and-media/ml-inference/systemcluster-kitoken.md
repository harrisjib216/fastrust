# kitoken (BPE, Unigram and WordPiece tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🟢 active

> Tokenizer that loads SentencePiece, Hugging Face and tiktoken models; independently about 3x HF tokenizers 0.23, level with tiktoken, behind newer encoders.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers 0.23.1 (Rust crate, Tokenizer::encode without special tokens), in Hugging Face's tokbench; kitoken's own charts compare Python bindings of tokenizers, tiktoken and SentencePiece |
| **Claimed result** | tokbench, Apple M3 Max, one thread, median of the 3 cells every engine verified: kitoken 25 MB/s (min 22, max 33) vs tokenizers 0.23.1 at 8 MB/s, 3.0×; tiktoken 27 MB/s; tokenizers 1.0 release candidate 90 MB/s. Hugging Face v1 page, M4 Max: 25.8 vs 8.8 MB/s, 2.9×. gpt2 at rising text repetition: kitoken 27 to 32 MB/s vs tiktoken 17 to 20. Ids: 15 verified, 1 differ of 16 cells |
| **Workload** | Encode text to ids with the gpt2 and Llama 3 vocabularies over 8 corpora (16 cells), one thread, warm, median of 5 runs over disjoint slices, no special tokens, ids hashed and checked against tokenizers 0.23.1; the encode table covers the 3 cells every listed engine verified. A second table resamples gpt2 text at increasing pre-token recurrence. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Max (tokbench README); Apple M4 Max (Hugging Face v1 page) |
| **OS** | macOS |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; kitoken 0.11.0 with default features; rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-27 |
| **Platforms** | Any Rust target, with SIMD paths on several CPU architectures; Python and JavaScript/Wasm bindings |
| **Install** | cargo add kitoken |
| **Links** | [repository](https://github.com/Systemcluster/kitoken) · [documentation](https://docs.rs/kitoken) · [benchmark](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md) |

## Verdict

kitoken's README says it is faster than most other tokenizers but publishes only charts. In Hugging Face's tokbench it encodes about 3x faster than tokenizers 0.23.1 on one thread (25 vs 8 MB/s on an M3 Max, 25.8 vs 8.8 on an M4 Max), so it does beat the stable default, but it is level with tiktoken on that median, well behind fastokens, wordchipper and the tokenizers 1.0 release candidate, and produced different ids on 1 of 16 cells.

**Why tier B:** The numbers come from tokbench, Hugging Face's public harness, independent of kitoken's author, with the CPU, release profile and kitoken 0.11.0 pin stated and ids verified against tokenizers 0.23.1. kitoken's own benchmarks are chart-only.

## Use it when

- You want one encoder that loads SentencePiece, Hugging Face tokenizer.json, tiktoken and Tekken models and runs about 3x faster than stable tokenizers 0.23.
- Your input has long runs that pre-tokenization cannot split, where its priority-queue fallback avoids tiktoken's quadratic merge (claimed, chart-only).

## Skip it when

- You need ids identical to Hugging Face for every model: tokbench saw kitoken's ids differ on 1 of 16 cells, and the README lists deliberate differences in edge cases.
- You can use the tokenizers 1.0 release candidate or fastokens, which measured several times kitoken's throughput in the same run.

## How it is fast

kitoken stores tokens as byte sequences and encodes BPE without a merge list, in the style of tiktoken, falling back to a priority-queue merge when a piece fails to split during pre-tokenization; Unigram runs a reversed variant of the usual algorithm. It reuses buffers and works in place to avoid allocation, and has SIMD paths for several CPU architectures. Against tokenizers 0.23 it also skips building offsets, masks and the rest of an Encoding.

## What it costs

- Some outputs deliberately differ from SentencePiece and Hugging Face in edge cases (merge order, case folding, unknown pieces), documented in the README.
- Higher live heap after loading than tokenizers 0.23 in Hugging Face's measurement (51.3 vs 47.8 MB).

## Problems with the evidence

- kitoken's own benchmarks run each library through its Python bindings on a MacBook Pro M4 Max and are published only as SVG charts with no numbers in text.
- tokbench is Hugging Face's harness and its encode table covers only the 3 of 16 cells every engine verified; the table dates from 2026-09-21.
- The Hugging Face v1 page is regenerated as results change, so its figures may move.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Faster than most other tokenizers in both common and uncommon scenarios
>
> — [github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61…](https://github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61fed1862e8ce/README.md)

> Benchmarks were performed on a MacBook Pro M4 Max using each libraries Python bindings
>
> — [github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61…](https://github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61fed1862e8ce/README.md)

> However, Kitoken can be much faster with inputs that fail to split during pre-tokenization by falling back to a priority-queue-based implementation when optimal.
>
> — [github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61…](https://github.com/Systemcluster/kitoken/blob/1aabcaf30ca4683ab3f53eeb0be61fed1862e8ce/README.md)

> Apple M3 Max, single thread, median of 5 over disjoint slices, warm, `add_special_tokens = false`, gpt2 and llama-3 × 8 corpora = 16 cells.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> Encode, over the 3 cells every engine below verified:
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | kitoken | 25 | 3.0× | 22 | 33 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 27 | 3.2× | 23 | 32 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | pipeline | **90** | 10.7× | 49 | 172 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | kitoken | 28 | 27 | 28 | 27 | 31 | 32 | 1.1× |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 18 | 18 | 17 | 19 | 20 | 19 | 1.1× |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | kitoken | 15 | 1 | 0 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> kitoken = "=0.11.0"
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/kitoken/Cargo.toml)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> {"name":"kitoken","v":25.8,"x":2.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"kitoken","loaded":51.3,"working":51.7
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","loaded":47.8,"working":51.3
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
