# tiktoken (OpenAI's BPE tokenizer, Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core with Python bindings` · `MIT` · 🟢 active

> OpenAI's BPE tokenizer; independently about 3.2x HF tokenizers 0.23 on one thread, the low end of its 3-6x claim, and well behind the tokenizers 1.0 release candidate.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers: GPT2TokenizerFast from transformers 4.24.0 on tokenizers 0.13.2 in OpenAI's 2022 chart; the tokenizers 0.23.1 Rust crate's Tokenizer::encode in Hugging Face's 2026 tokbench |
| **Claimed result** | OpenAI README (tiktoken 0.2.0 era): 3-6x faster than GPT2TokenizerFast on 1GB of text. tokbench on an Apple M3 Max, one thread, median of the 3 cells every engine verified: tiktoken 27 MB/s (min 23, max 32) vs tokenizers 0.23.1 at 8 MB/s, 3.2×; decode 257 vs 55 MB/s, 4.6×. Hugging Face's v1 page on an M4 Max: 29.3 vs 8.8 MB/s, 3.3×. tokenizers 1.0 release candidate in the same M3 Max run: 90 MB/s, 10.7× |
| **Workload** | tokbench: encode text to ids with the gpt2 and Llama 3 vocabularies over 8 corpora (16 cells), one thread, warm, median of 5 runs over disjoint slices, no special tokens, ids hashed and checked against tokenizers 0.23.1; the encode table covers the 3 cells every listed engine verified. OpenAI's chart: 1GB of text with the GPT-2 vocabulary, batched encode from Python at 1 to 64 threads. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Max (tokbench README); Apple M4 Max (Hugging Face v1 page); not stated for OpenAI's 2022 chart |
| **OS** | macOS |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; tiktoken-rs 0.12.0 and tokenizers 0.23.1 pinned; rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-08 |
| **Platforms** | Any Rust target; OpenAI ships it as a Python wheel, and Rust code uses it through the tiktoken-rs crate |
| **Install** | cargo add tiktoken-rs (community crate built on tiktoken's core), or pip install tiktoken |
| **Links** | [repository](https://github.com/openai/tiktoken) · [documentation](https://docs.rs/tiktoken-rs) · [benchmark](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md) |

## Verdict

The low end of OpenAI's 3-6x claim holds against today's stable default: Hugging Face's own harness, with token ids verified, measures tiktoken at 3.2x (Apple M3 Max) and 3.3x (M4 Max) the encode throughput of tokenizers 0.23 on one thread, and 4.6x on decode. The 6x end was never broken out and comes from a 2022 chart of batched Python calls across threads. The default is about to overtake it: the tokenizers 1.0 release candidate encodes at 90 MB/s against tiktoken's 27 in the same run.

**Why tier B:** The supporting numbers come from tokbench, Hugging Face's public benchmark (independent of OpenAI, though Hugging Face makes the baseline), with the CPU, release profile and pinned crate versions stated; OpenAI's own figure is a 2022 chart with only the library versions stated.

## Use it when

- You tokenize for OpenAI models (cl100k, o200k) and only need the ids, from Python or through tiktoken-rs.
- You are on stable tokenizers 0.23 and want a roughly 3x faster encoder for byte-level BPE vocabularies.

## Skip it when

- You can use the tokenizers 1.0 release candidate, which measured 90 MB/s against tiktoken's 27 on the same machine with the same ids.
- You need offsets, attention masks, padding or non-BPE models (WordPiece, Unigram): tiktoken only produces ids for byte-level BPE.
- Your input contains long runs the pre-tokenizer cannot split: tiktoken's merge loop is quadratic in piece length.

## How it is fast

tiktoken splits text with the model's pre-tokenization regex (fancy-regex), then runs a simple merge loop per piece over a byte-to-rank hash map, with no merge list, normalizer pipeline or offset tracking. Hugging Face tokenizers 0.23 runs a general pipeline (normalizer, pre-tokenizer, model, post-processor) and builds an Encoding with offsets, type ids and attention mask for every call, which is extra work tiktoken never does.

## What it costs

- Ids only: no offsets, truncation, padding or post-processing.
- Byte-level BPE only, and tiktoken-rs needs a ranks file derived from the model, not a tokenizer.json.

## Problems with the evidence

- OpenAI's 3-6x is from December 2022, with tokenizers 0.13.2 and transformers 4.24.0, and is shown as a chart; the README does not say which thread counts give 3x and which 6x.
- The 2022 comparison went through Python: OpenAI's batch API against transformers' GPT2TokenizerFast call, which adds the transformers wrapper's overhead to the Hugging Face side.
- The Hugging Face side builds a full Encoding (offsets, type ids, masks) per call while tiktoken returns ids only; tokbench keeps that cost in on purpose because users pay it.
- The tokbench README table was written on 2026-09-21 and not rerun since; the Hugging Face v1 page is regenerated from newer runs and may change. tokbench is Hugging Face's own harness; its encode table covers only the 3 of 16 cells every engine verified, and tiktoken's throughput is flat as text repetition rises (18 to 20 MB/s on gpt2) because it has no pre-token cache.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> `tiktoken` is between 3-6x faster than a comparable open source tokeniser:
>
> — [github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e4087…](https://github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e40876e724/README.md)

> Performance measured on 1GB of text using the GPT-2 tokeniser, using `GPT2TokenizerFast` from `tokenizers==0.13.2`, `transformers==4.24.0` and `tiktoken==0.2.0`.
>
> — [github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e4087…](https://github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e40876e724/README.md)

> enc.encode_ordinary_batch(documents, num_threads=num_threads)
>
> — [github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e4087…](https://github.com/openai/tiktoken/blob/79dc2c0533685b893616c78160b5d9e40876e724/scripts/benchmark.py)

> Apple M3 Max, single thread, median of 5 over disjoint slices, warm, `add_special_tokens = false`, gpt2 and llama-3 × 8 corpora = 16 cells.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> Encode, over the 3 cells every engine below verified:
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | pipeline | **90** | 10.7× | 49 | 172 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 27 | 3.2× | 23 | 32 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 257 | 4.6× | 16.9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 55 | 1.0× | 78.1 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 16 | 0 | 0 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tiktoken | 18 | 18 | 17 | 19 | 20 | 19 | 1.1× |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> Extra work is disclosed.** An engine that also computes byte offsets keeps   that cost, and the report says so.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> tiktoken-rs = "=0.12.0"
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/tiktoken/Cargo.toml)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> {"name":"tiktoken","v":29.3,"x":3.3,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> it encodes text 3 to 30 times faster than v0.23 with one thread on an Apple M4 Max
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
