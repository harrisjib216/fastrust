# fastokens (Crusoe and NVIDIA Dynamo's BPE tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core with Python bindings` · `Apache-2.0` · 🟢 active

> BPE tokenizer for LLM serving; independently about 6x HF tokenizers 0.23 per call, not the 9-10x it claims, and it parallelizes one prompt across cores.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers: 0.23.1's Rust Tokenizer::encode in Hugging Face's tokbench; the Python AutoTokenizer fast tokenizer (version not stated) in Crusoe's own benchmark |
| **Claimed result** | Crusoe: 9.1x average over Hugging Face's AutoTokenizer across 4 models, 3 CPUs and 512 to 100K tokens; 17.4x average (31x peak) above 50K tokens; README: 10x+. tokbench, Apple M3 Max, one call at a time, median of the 3 cells every engine verified: 50 MB/s (min 49, max 57) vs tokenizers 0.23.1 at 8 MB/s, 6.0×; decode 97 vs 55 MB/s, 1.8×. Hugging Face v1 page, M4 Max: 59.6 vs 8.8 MB/s, 6.8×; 8 native threads 166 vs 44 MB/s, 3.8×, scaling efficiency 13%; tokenizers 1.0 release candidate 139.6 MB/s on one thread. Coverage: 8 verified, 0 differ, 8 unsupported of 16 cells |
| **Workload** | tokbench: encode 10 KB chunks to ids with the gpt2 and Llama 3 vocabularies over 8 corpora (16 cells), warm, median of 5 runs over disjoint slices, no special tokens, ids hashed and checked against tokenizers 0.23.1; the encode table covers the 3 cells every listed engine verified; the v1 page aggregates ten model families. Crusoe: batch encoding of ShareGPT and LongBench-v2 text with DeepSeek-V3.2, GPT-OSS-120B, MiniMax-M2.1 and Mistral-Nemo tokenizers at 512 to 100K tokens and several batch sizes. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Max (tokbench README); Apple M4 Max (Hugging Face v1 page); Crusoe: Intel Xeon 8468V, Intel Xeon 8568Y and NVIDIA Grace (GB200 NVL72) |
| **OS** | macOS (tokbench); Linux servers (Crusoe, not stated explicitly) |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; fastokens 0.3.1 with default features off, tokenizers 0.23.1; rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target; PCRE2 (C) for most pre-tokenizer patterns, falling back to fancy-regex; prebuilt Python wheels for Linux, macOS and Windows |
| **Install** | cargo add fastokens (0.3.7), or pip install fastokens |
| **Links** | [repository](https://github.com/crusoecloud/fastokens) · [documentation](https://docs.rs/fastokens) · [benchmark](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md) |

## Verdict

Crusoe reports a 9.1x average (README: 10x+) over Hugging Face's AutoTokenizer, rising to 17.4x above 50K-token prompts, but fastokens spreads one long prompt over many cores while the baseline encodes it on one. Hugging Face's own harness, with ids checked against tokenizers 0.23.1, measures 6.0x (M3 Max) and 6.8x (M4 Max) per call, and 3.8x at 8 native threads, where fastokens scaled at 13% of linear. It ran only 8 of tokbench's 16 cells and trails the tokenizers 1.0 release candidate.

**Why tier B:** The supporting numbers come from tokbench, Hugging Face's public harness (independent of Crusoe, though Hugging Face makes the baseline), with the CPU, release profile and the fastokens 0.3.1 pin stated and ids verified. Crusoe's blog names the CPUs and models but publishes its per-length results as charts and does not state the tokenizers version.

## Use it when

- You serve long prompts (tens of thousands of tokens) and tokenization shows up in time to first token: its gains grow with prompt length and come partly from using several cores per prompt.
- You are on stable tokenizers 0.23 through transformers or NVIDIA Dynamo and want a patch-in replacement for a supported BPE model.

## Skip it when

- You batch-encode many documents across threads: tokbench saw it scale at 13% of linear to 8 threads (166 MB/s against 833 for the tokenizers 1.0 release candidate).
- Your tokenizer.json has no model.type, or uses normalizers and pre-tokenizers it does not implement: 8 of tokbench's 16 cells were unsupported.
- You can use the tokenizers 1.0 release candidate, which measured more than twice its single-call throughput with identical ids.

## How it is fast

fastokens splits a long input into per-thread zones for the pre-tokenizer regex (PCRE2 with JIT where the pattern allows) and BPE-encodes pre-token chunks on a dedicated thread pool with thread-local and shared caches of encoded words. Splits are ranges into one buffer rather than separate strings, the byte-level mapping is a precomputed table, and the merge heap reuses a thread-local scratch buffer with rank and position packed into one integer. Against tokenizers 0.23 it also skips building offsets and masks.

## What it costs

- Encode-focused: not every tokenizers feature is supported (additional encoding outputs, some normalizers and pre-tokenizers), and decode measured only 1.8x tokenizers 0.23.
- Higher live heap after loading than tokenizers 0.23 in Hugging Face's measurement (86.2 vs 47.8 MB), and a C dependency (PCRE2).

## Problems with the evidence

- Crusoe's baseline is the Python AutoTokenizer and its benchmark encodes one long prompt on many cores against Hugging Face's single-threaded per-text encode; the 9.1x average is not a like-for-like single-thread ratio.
- fastokens 0.3.1 encodes any input with 16 or more pre-tokens on a pool sized to the performance cores, and tokbench's adapter does not set FASTOKENS_BPE_THREADS, so its one-thread rows may use several cores for the BPE stage (inferred from the source, not stated by tokbench).
- tokbench pins fastokens 0.3.1 (August 2026); 0.3.7 is current and its README describes later additions such as a hand-written scanner for o200k and prefix and segment caches.
- The tokbench README table dates from 2026-09-21 and the Hugging Face v1 page is regenerated as results change; tokbench is Hugging Face's own harness.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> `fastokens` on average achieves a 10x+ faster tokenization compared to the `tokenizers` library.
>
> — [github.com/crusoecloud/fastokens/blob/3f087c5eb9c8fbb3035b93acdef0e…](https://github.com/crusoecloud/fastokens/blob/3f087c5eb9c8fbb3035b93acdef0ed61c3a361f8/README.md)

> A single long input is split into chunks encoded in parallel
>
> — [github.com/crusoecloud/fastokens/blob/3f087c5eb9c8fbb3035b93acdef0e…](https://github.com/crusoecloud/fastokens/blob/3f087c5eb9c8fbb3035b93acdef0ed61c3a361f8/README.md)

> fastokens achieves a 9.1x average speedup over the HuggingFace tokenizer
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> the average pure tokenization speedup reaches 17.4x with a peak of 31x
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> speedup grows from 2-4x at 512 sequence length to 22x on average at 100k tokens
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> We compare the stock HuggingFace AutoTokenizer using the fast implementation with our optimized tokenizer, fastokens.
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> For large inputs, the text is divided into authority zones (one per thread) with 1 KB of overlap at boundaries.
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> The HGX H100 system uses an Intel Xeon 8468V, the HGX B200 system uses an Intel Xeon 8568Y, and the GB200 NVL72 system uses NVIDIA Grace CPU.
>
> — [crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)

> /// Minimum number of splits before switching to parallel tokenization. Below /// this threshold the rayon overhead exceeds the parallelism gain. const PARALLEL_THRESHOLD: usize = 16;
>
> — [github.com/Atero-ai/fastokens/blob/fe854299553524f2156a22036a2cb4d1…](https://github.com/Atero-ai/fastokens/blob/fe854299553524f2156a22036a2cb4d1f2ef4d97/src/pre_tokenized.rs)

> /// Default BPE worker-thread count. On homogeneous CPUs this is every logical /// core; on Apple Silicon's hybrid CPUs it is the performance-core count
>
> — [github.com/Atero-ai/fastokens/blob/fe854299553524f2156a22036a2cb4d1…](https://github.com/Atero-ai/fastokens/blob/fe854299553524f2156a22036a2cb4d1f2ef4d97/src/pre_tokenized.rs)

> Apple M3 Max, single thread, median of 5 over disjoint slices, warm, `add_special_tokens = false`, gpt2 and llama-3 × 8 corpora = 16 cells.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | fastokens | 50 | 6.0× | 49 | 57 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | fastokens | 97 | 1.8× | 43.7 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 55 | 1.0× | 78.1 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | fastokens | 8 | 0 | 8 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | fastokens | Rust | native | rejects `tokenizer.json` without `model.type` |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> fastokens = { version = "=0.3.1", default-features = false }
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/fastokens/Cargo.toml)

> if let Ok(ids) = self.tok.encode_ordinary(text) {
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/fastokens/src/lib.rs)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> {"name":"fastokens","v":59.6,"x":6.8,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"fastokens","v":166,"us":false,"ref":false,"curve":[153,100,139,166],"eff":13,"range":[8,15],"n":14,"x":3.8}
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":44,"us":false,"ref":true,"curve":[8,15,26,44],"eff":77,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":833,"us":true,"ref":false,"curve":[130,245,450,833]
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"fastokens","loaded":86.2,"working":89.2
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","loaded":47.8,"working":51.3
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
