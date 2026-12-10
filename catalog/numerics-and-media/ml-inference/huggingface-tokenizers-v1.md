# tokenizers 1.0 release candidate (tk-encode pipeline)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Hugging Face's rewritten tokenizers 1.0 (release candidate) encodes 3x-30x faster than 0.23 on one thread with identical ids, partly by skipping offsets.

| | |
|---|---|
| **Beats** | tokenizers 0.23.1, the current stable release, through Tokenizer::encode (which also builds byte offsets, word ids and an attention mask) |
| **Claimed result** | Single thread, M4 Max: 3 to 30 times faster than v0.23 across ten model families (t5-base 3.33×, gpt2 29.83×); aggregate 139.6 vs 8.8 MB/s (15.9×); BPE 18.02×, WordPiece 6.73×. 8 threads: 833 vs 44 MB/s (18.9×). Decode: 5.4 to 8.8 times. tokbench README, M3 Max, median of 3 cells: 90 vs 8 MB/s (10.7×) |
| **Workload** | Encode text to ids with ten tokenizer families (eight BPE, plus bert-base-uncased WordPiece and t5-base Unigram) over 22 corpora across languages, code and agent traces, distinct documents so the cache cannot hold the whole corpus, ids hashed and checked against 0.23.1; single-thread and 1 to 8 native threads; decode of the reference ids. |
| **Metric** | throughput |
| **Hardware** | Apple M4 Max (v1 page); Apple M3 Max (tokbench README table) |
| **OS** | macOS |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; tk-encode at tokenizers-rc0 @ 199d9a13 (2026-09-18) for the page, while 1.0.0-rc.5 shipped 2026-11-20, tokenizers 0.23.1 baseline; rustc version not stated for throughput runs |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; NEON on aarch64, runtime-detected SSE4.1 to AVX-512 VBMI on x86_64, SIMD128 on wasm32, scalar fallback elsewhere |
| **Install** | cargo add tokenizers --pre (1.0.0-rc.5 on crates.io; 0.23.2 is the latest stable) |
| **Links** | [repository](https://github.com/huggingface/tokenizers) · [documentation](https://docs.rs/tokenizers) · [benchmark](https://huggingface-tokenizers-v1.static.hf.space/index.html) |

## Verdict

Hugging Face's harness verifies identical ids and measures the rewrite at 3x (t5-base, Unigram) to 30x (gpt2) the single-thread encode throughput of 0.23, 15.9x in aggregate on an M4 Max and 10.7x on the M3 Max table, with 8-thread throughput 833 vs 44 MB/s. But it is still a release candidate, the timed path is the new encode_into API that returns ids only while 0.23's encode also builds offsets and masks, and much of the BPE gain comes from a pre-token cache that pays off on repetitive text (4.3x from cache on gpt2 at high repetition, 1.31x repetition for real Chinese).

**Why tier B:** Hugging Face benchmarks its own rewrite with a public harness (tokbench), pinned crate revisions, the release profile and the CPU stated, and ids checked against 0.23.1, but no rustc version. A competing library, tokie, independently timed the same single-thread GPT-2 encode of 1.0.0rc4 against 0.23.3 through the Python API and got about 41x, larger than Hugging Face's 29.83x.

## Use it when

- Tokenization is a measurable part of your latency or data-pipeline cost and you use a byte-level BPE model whose pre-tokenizer pattern bitcannon recognizes.
- You batch-encode across threads: v1 kept 76% of linear scaling to 8 threads where the fastest single-thread alternatives stopped scaling.

## Skip it when

- You need a stable release: 1.0 is a release candidate and its API is still changing (types renamed and made non_exhaustive between candidates).
- Your model is Unigram (t5) or uses a pre-tokenizer pattern bitcannon does not cover; those keep the regex path and gain about 3x, not tens of times.
- You go through the Python bindings, whose per-call overhead none of these measurements include.

## How it is fast

For the common byte-level BPE pre-tokenizer patterns (GPT-2, cl100k, o200k, Tekken, DeepSeek), a hand-written splitter (bitcannon) classifies 64 bytes per register operation instead of running a regex engine. A thread-local word cache returns ids for pre-tokens already seen, the merge loop works in a caller-owned scratch buffer on a flat symbol array with rank and position packed into one u64, and pre-tokens go to the model in batches. The ids-only encode_into path also skips the offsets, word ids and attention mask that 0.23's encode always builds.

## What it costs

- Training and some Python API surface are not back yet in the release candidate.
- The word cache uses memory per thread and only pays off when pre-tokens repeat.

## Problems with the evidence

- The 0.23 baseline is flagged by the harness as also computing byte offsets, word ids and an attention mask; the v1 side returns ids only, so part of the gap is work skipped rather than done faster.
- The word cache dominates BPE results: on gpt2 the cached v1 path goes from 128 to 544 MB/s as text repetition rises, while the no-cache build stays at 88 to 121 MB/s; real English sits at 8.3x repetition and real Chinese at 1.31x.
- The v1 page is regenerated from tokbench as results change; the tokbench README table (M3 Max) dates from 2026-09-21 and shows a smaller 10.7x median.
- Hugging Face's own numbers are first-party; the one outside run found (tokie's, below) covers only GPT-2 encode.
- Independent but from a competitor: tokie's late-2026 benchmark report (Python 3.12, one Linux host whose detailed runs name an AMD Ryzen AI 9 HX 370, 179 OpenWebText documents, warm cache, five rotated rounds) measured single-thread GPT-2 encode at 169.73 MiB/s for 1.0.0rc4 vs 4.10 MiB/s for 0.23.3, about 41x, timing 0.23.3's encode(...).ids against rc4's compiled encode; the author calls it one prerelease observation and it covers no other model family.

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-10</summary>

> Across the ten model families v1's encode path covers, it encodes text 3 to 30 times faster than v0.23 with one thread on an Apple M4 Max. The low end is t5-base, the high end gpt2. It scales at 76% of linear across eight workers.
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"gpt2","v":29.83,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"t5-base","v":3.33,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"BPE","v":18.02,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"WordPiece","v":6.73,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":833,"us":true,"ref":false,"curve":[130,245,450,833],"eff":76,"range":[58,98],"n":16,"x":18.9}
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":44,"us":false,"ref":true,"curve":[8,15,26,44]
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> Across the 6 model families measured for decode, v1 decodes at 5.4 to 8.8 times the throughput of tokenizers 0.23 on an M4 Max.
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> "rev":"tokenizers-rc0 @ 199d9a13"
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> a tokenizer whose pattern is not among them keeps the regex path and none of this speed-up
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> but they add per-call overhead that none of these measurements include
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> optional offsets and masks: compute this metadata only when requested, keeping it off the token-ID-only path
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> | pipeline | **90** | 10.7× | 49 | 172 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | pipeline | 128 | 163 | 249 | 416 | 539 | 544 | 4.3× | | tokie | 79 | 106 | 145 | 248 | 296 | 292 | 3.7× | | pipeline-no-cache | 88 | 89 | 93 | 100 | 116 | 121 | 1.4× |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> real English sits at 8.3×, real Chinese at 1.31×
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> also_computes: "byte offsets, word ids, attention mask",
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/hf-tokenizers/src/lib.rs)

> .encode_into(text, &self.options, &mut self.scratch)
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/pipeline/src/lib.rs)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> This six-library GPT-2 run is the primary chart: single-text encode to token ids, one thread, one host
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> | HF tokenizers | 0.23.3 | 4.10 [4.04–4.18] |
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> | HF tokenizers | 1.0.0rc4 (prerelease; module `1.0.0-rc.4`) | 169.73 [138.37–171.96] |
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> APIs: HF 0.23.3 uses `encode(...).ids`; HF 1.0.0rc4 compiles once outside the clock with `Tokenizer.from_file(path).compile()`, then uses `compiled.encode(text, add_special_tokens=False).ids`
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> HF 1.0.0rc4 is about 41× HF 0.23.3 in this run; that is one prerelease observation, not a general claim that 1.0 improves every model.
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> Host: AMD Ryzen AI 9 HX 370, 24 logical CPUs, powersave.
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

</details>
