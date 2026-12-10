# splintr (BPE, SentencePiece, Unigram and WordPiece tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust with Python bindings` · `MIT` · 🟢 active

> Multi-backend tokenizer claiming 35x HF tokenizers on single texts, measured on repeated text its chunk cache absorbs; a rival's run on fresh text found 2-6x tiktoken.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers 0.23.1 and tiktoken 0.13.0, both called from Python (CPython 3.12.7) with the cl100k_base vocabulary |
| **Claimed result** | Single text, AMD Ryzen 9 5900X: 29 KB prose 0.152 ms vs 5.346 ms for tokenizers 0.23.1 (35.2x) and 1.639 ms for tiktoken (10.8x); 8.9 KB code 32.5x; 9.6 KB mixed-language 19.8x. Batch of 1,000 texts across all cores: 170.0 MB/s vs 34.3 MB/s for tokenizers (5.0x) and 9.5 MB/s for tiktoken (18.0x) |
| **Workload** | cl100k_base through each library's Python API, after checking all three produce identical ids. Single texts: one paragraph repeated 50 times (29 KB), a code snippet repeated 20 times and a multilingual snippet repeated 20 times, 50 warmup and 100 timed encodes of the same string. Batch: the same three-sentence sample text repeated 100, 500 or 1,000 times in one encode_batch call, 3 warmup and 10 timed calls. |
| **Metric** | latency (single text) and throughput (batch) |
| **Hardware** | AMD Ryzen 9 5900X (12 cores, 24 threads) |
| **OS** | Linux |
| **Toolchain** | splintr 0.19.1 with the default pure-Rust regexr backend, tiktoken 0.13.0, tokenizers 0.23.1, CPython 3.12.7; rustc version not stated |
| **Last commit** | 2026-11-06 |
| **Platforms** | Any Rust target; pure-Rust regex engine by default (PCRE2 optional); Python wheels for Linux, macOS and Windows on x86-64 and arm64 |
| **Install** | cargo add splintr, or pip install splintr-rs |
| **Links** | [repository](https://github.com/ml-rust/splintr) · [documentation](https://docs.rs/splintr) · [benchmark](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md) |

## Verdict

splintr publishes 19.8x to 35.2x over Hugging Face tokenizers 0.23.1 on single texts and 5.0x on batches, with ids checked, pinned versions and a stated CPU. But every input is a short passage repeated 20 to 50 times, or the same 200-byte text 1,000 times in a batch, timed over repeated calls, and splintr keeps an LRU cache of encoded chunks. That measures cache hits more than encoding. In Hugging Face's harness, which never re-encodes timed text, other cached encoders measured 2.5x (tokie) to 15.6x (gigatoken) tokenizers 0.23 on one thread, and the one outside run, by the competing pulsetok project on documents that do not repeat, had splintr 0.22.2 1.8x to 5.8x faster than tiktoken, not 10.8x.

**Why tier B:** First-party numbers from public scripts with the CPU, library versions and Python version stated and ids verified before timing, but no rustc version. One independent run exists, by the competing pulsetok project, with pinned versions of splintr, tiktoken and tokenizers, ids checked first, and a non-repeating document set.

## Use it when

- You want one Rust tokenizer that loads tokenizer.json, tiktoken rank files and GGUF vocabularies across BPE, SentencePiece, Unigram and WordPiece, with ids matched to Hugging Face for its tested families.
- Your inputs repeat a lot (templates, boilerplate), where its chunk cache pays off.

## Skip it when

- You need a measured speedup on fresh, varied text: none is published, and its benchmarks re-encode repeated passages.
- You can use the tokenizers 1.0 release candidate, which Hugging Face measured at 15.9x tokenizers 0.23 on one thread with identical ids.

## How it is fast

splintr pre-tokenizes with its own JIT-compiled, SIMD-accelerated regex engine (regexr) instead of fancy-regex, keeps an LRU cache of encoded chunks so repeated pieces skip BPE, and spreads batches across cores with Rayon. Against tokenizers 0.23 from Python it also returns plain id lists instead of building Encoding objects with offsets and masks.

## What it costs

- The chunk cache costs memory and helps only when pieces repeat.
- Published wheels use the pure-Rust regexr engine; PCRE2, which the project measures 1.1-1.5x faster on single texts, needs a source build.

## Problems with the evidence

- Both benchmark scripts time repeated passages: single texts are one passage multiplied 20 to 50 times and re-encoded more than a hundred times; batches are one three-sentence text copied 100 to 1,000 times.
- Hugging Face's harness reports that warming on text the timed passes re-encode overstated a cached tokenizer by 256x, which is why its figures use disjoint slices.
- The figures are for splintr 0.19.1; the crate is now at 0.22.2, and the project points to a CI perf workflow for current numbers, which is on a GitHub page not reachable here.
- Measured through Python, where the Hugging Face side also pays for building Encoding objects; the Rust-to-Rust gap is not published.
- The authors of the competing pulsetok tokenizer measured splintr-rs 0.22.2 on one thread through Python on an Apple M5 Max on 2026-12-09: on non-repeating CPython documents with cl100k_base it encoded 146.4 and 154.1 MiB/s against 27.3 and 26.7 for tiktoken 0.14.0 (5.4x and 5.8x) and 41.1 against 23.4 on a Japanese novel (1.8x); on their repeated 1 MiB English prose input, caches cleared before each call, it reached 250.2 MiB/s against 32.6 for tiktoken and 6.6 for tokenizers 0.23.3 (derived ratios from page data).

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> on an AMD Ryzen 9 5900X (12 cores / 24 threads, Linux), against **splintr 0.19.1, tiktoken 0.13.0 and Hugging Face tokenizers 0.23.1** on CPython 3.12.7.
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> Both scripts refuse to report a timing until all three engines produce identical ids
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> | 29 KB prose  | **0.152 ms** | 1.639 ms | 5.346 ms        | 10.8x       | 35.2x |
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> | 8.9 KB code  | **0.058 ms** | 0.718 ms | 1.888 ms        | 12.4x       | 32.5x |
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> | 9.6 KB mixed | **0.080 ms** | 0.577 ms | 1.582 ms        | 7.2x        | 19.8x |
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> | 1,000 texts | **170.0 MB/s** | 9.5 MB/s  | 34.3 MB/s       | 18.0x       | 5.0x  |
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> PCRE2 encodes a **single text** about 1.1-1.5x faster than regexr
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/docs/benchmarks.md)

> out-of-vocabulary words.""" * 50,
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/benchmarks/benchmark_single.py)

> warmup: int = 50,     iterations: int = 100,
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/benchmarks/benchmark_single.py)

> texts = [SAMPLE_TEXT] * batch_size
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/benchmarks/benchmark_batch.py)

> **LRU Cache**: Avoids redundant BPE computation for repeated chunks
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/src/core/mod.rs)

> The output matches HuggingFace `tokenizers` id for id on 14 families
>
> — [github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a3…](https://github.com/ml-rust/splintr/blob/d05a97d5dac00bc646c06feaf192b7d25a314eb9/README.md)

> Timed slices are disjoint, because warming on the chunks the reps re-encode once overstated gigatoken by 256×.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> Sections 1 to 6 come from one `make bench` run of `pulsetok` 0.3.0 on an Apple M5 Max (macOS, arm64) on 2026-12-09.
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | OpenAI `tiktoken` | 0.14.0 | Rust `CoreBPE` + `fancy-regex` | 1–3, 6, 7 |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | Hugging Face `tokenizers` | 0.23.3 | Rust | 1, 3–7 |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | `splintr-rs` | 0.22.2 | Rust | 1, 3, 6, 7 |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> Sections 3 to 5 use inputs of about 1 MiB made by repeating a short passage, and 64 KiB adversarial inputs of letters without spaces. A repeated input lets an engine with a cache reuse results within one call, which favors `pulsetok`. Section 6 uses documents that do not repeat and is the better guide to ordinary workloads.
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | `cl100k_base` | English prose | 6.6* | 32.6 | 24.6 | 76.2 | 250.2 | 274.2 | **577.7** | **813.9** |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | `cl100k_base` | Japanese novel, whole document | `tiktoken` 23.4 | Quicktok 93.2, splintr-rs 41.1 | 29.2 |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | `cl100k_base` | English documentation, whole document | `tiktoken` 27.3 | Quicktok 190.4, splintr-rs 146.4 | **509.9** |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

> | `cl100k_base` | Source code, whole document | `tiktoken` 26.7 | Quicktok 187.4, splintr-rs 154.1 | **696.3** |
>
> — [github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b…](https://github.com/t-k/pulsetok/blob/0e08e64346ea3ac7c14f4351b9cef07ebc839b8d/BENCHMARKS.md)

</details>
