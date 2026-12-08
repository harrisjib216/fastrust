# wordchipper (byte-level BPE tokenizer for OpenAI-style vocabularies)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT (crates.io; the README says MIT or Apache-2.0)` · 🟢 active

> BPE tokenizer for OpenAI-style vocabularies; independently about 6x HF tokenizers 0.23 per thread, with ids that differed on 4 of 16 cells.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers 0.23.1 (Rust crate, Tokenizer::encode without special tokens) in Hugging Face's tokbench; tokenizers 0.22.2 and tiktoken-rs in wordchipper's own 64-core charts |
| **Claimed result** | wordchipper README, 64-core Threadripper 3990X: r50k in Rust 1.7 GiB/s (logos lexer 2.7 GiB/s) vs tokenizers 49.7 MiB/s, about 35x (derived from page data); vs tiktoken-rs ~4.3-5.7x at 4 to 64 cores, ~6.9x-9.2x with its DFA lexers. tokbench, Apple M3 Max, one thread, median of the 3 cells every engine verified: 50 MB/s (min 44, max 89) vs tokenizers 0.23.1 at 8 MB/s, 6.0×. Hugging Face v1 page, M4 Max: 50.1 vs 8.8 MB/s, 5.7×; 8 independent instances 294 vs 44 MB/s, 6.7×. Ids: 12 verified, 4 differ of 16 cells |
| **Workload** | tokbench: encode 10 KB chunks to ids with the gpt2 and Llama 3 vocabularies over 8 corpora (16 cells), warm, median of 5 runs over disjoint slices, no special tokens, ids hashed and checked against tokenizers 0.23.1; the encode table covers the 3 cells every listed engine verified. wordchipper README: batch encoding throughput across 64 cores with r50k and o200k vocabularies, from Rust and from Python. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Max (tokbench README); Apple M4 Max (Hugging Face v1 page); AMD Ryzen Threadripper 3990X, 64 cores (wordchipper README) |
| **OS** | macOS (tokbench); Linux (wordchipper's Threadripper) |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; wordchipper 0.9.2 with std and fast-hash, BpeBacktrack span encoder; rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-05-14 |
| **Platforms** | Any Rust target; the core works in no_std (CI-checked on wasm32 and thumbv7m); Python and WASM bindings |
| **Install** | cargo add wordchipper |
| **Links** | [repository](https://github.com/zspacelabs/wordchipper) · [documentation](https://docs.rs/wordchipper) · [benchmark](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md) |

## Verdict

wordchipper's README table puts it at 1.7 GiB/s against tokenizers' 49.7 MiB/s on 64 Threadripper cores (about 35x, derived), but that ratio mostly reflects how poorly tokenizers' batch path scaled there. Hugging Face's harness measures 6.0x tokenizers 0.23.1 on one thread (M3 Max), 5.7x on an M4 Max and 6.7x with eight independent instances, and wordchipper's ids differed from the reference on 4 of 16 cells.

**Why tier B:** The supporting numbers come from tokbench, Hugging Face's public harness (independent of wordchipper's authors, though Hugging Face makes the baseline), with the CPU, release profile and the wordchipper 0.9.2 pin stated and ids checked. wordchipper's own table states the CPU and publishes its benchmark data and lscpu output, but gives no rustc version.

## Use it when

- You tokenize with OpenAI-style byte-level BPE vocabularies (r50k, cl100k, o200k) and want a faster encoder than tiktoken-rs or tokenizers 0.23, including in no_std or WASM.
- You encode large batches across many cores, where its per-thread caches kept 74% of linear scaling to eight instances in tokbench.

## Skip it when

- You need ids identical to Hugging Face for your model: tokbench saw them differ on 4 of 16 cells.
- Your model is not byte-level BPE with a full 256-byte table (WordPiece, Unigram, SentencePiece): wordchipper does not load it.
- You can use the tokenizers 1.0 release candidate, which measured 139.6 MB/s against wordchipper's 50.1 on the same M4 Max.

## How it is fast

wordchipper replaces the backtracking regex pre-tokenizer with a DFA: logos lexers compiled at build time for the known OpenAI patterns, or regex-automata with the lookahead rewritten as a post-processing fixup. It then picks among several span encoders (heap merge, priority merge, an Aho-Corasick backtracking encoder) with per-thread scratch and regex caches, so parallel batches avoid shared-cache contention. Against tokenizers 0.23 it also skips building offsets and masks.

## What it costs

- Byte-level BPE only, loaded from tiktoken-format rank files; Hugging Face tokenizer.json loading sits behind an optional feature.
- No decode entry point in tokbench's adapter, so decode speed is unmeasured there.

## Problems with the evidence

- The README's 64-core comparison is a parallel batch run in which tokenizers 0.22.2 reached only 49.7 MiB/s; Hugging Face's harness measured tokenizers 0.23 at 44 MB/s on just eight threads of an M4 Max, so the roughly 35x ratio says more about the baseline's scaling than about wordchipper's encoder.
- The README's headline multiples are against tiktoken-rs, not tokenizers.
- tokbench's adapter has to prune unreachable vocabulary entries and maps Hugging Face's pre-tokenizer pattern onto wordchipper's constants before it can load a model; tokbench is Hugging Face's own harness and its README table dates from 2026-09-21.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> It achieves throughput speedups relative to [tiktoken-rs](https://github.com/zurawiki/tiktoken-rs) in rust on a 64 core machine of ~4.3-5.7x (4 to 64 cores) for general regex BPE vocabularies, and ~6.9x-9.2x when using custom DFA lexers for specific OpenAI vocabularies.
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/README.md)

> | x 64 Core         | r50k rust   | gpt2 python | o200k rust  | o200k python |
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/README.md)

> | wordchipper:logos | 2.7 GiB/s   | 114.1 MiB/s | 2.4 GiB/s   | 123.7 MiB/s  |
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/README.md)

> | wordchipper       | 1.7 GiB/s   | 110.5 MiB/s | 1.5 GiB/s   | 106.5 MiB/s  |
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/README.md)

> | tokenizers        | 49.7 MiB/s  | 20.8 MiB/s  | 50.2 MiB/s  | 23.2 MiB/s   |
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/README.md)

> Model name:                              AMD Ryzen Threadripper 3990X 64-Core Processor
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/benchmarks/amd3990X/lscpu.txt)

> tokenizers = "0.22.2"
>
> — [github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f…](https://github.com/zspacelabs/wordchipper/blob/e82a4bdb656afe6d212f4ffbaa4f14e7d7071fca/Cargo.toml)

> Apple M3 Max, single thread, median of 5 over disjoint slices, warm, `add_special_tokens = false`, gpt2 and llama-3 × 8 corpora = 16 cells.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | wordchipper | 50 | 6.0× | 44 | 89 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | wordchipper | 12 | 4 | 0 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | wordchipper | Rust | native | `BpeBacktrack` selector |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> wordchipper = { version = "=0.9.2", default-features = false, features = [
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/wordchipper/Cargo.toml)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> {"name":"wordchipper","v":50.1,"x":5.7,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"wordchipper","v":294,"us":false,"ref":false,"curve":[38,77,149,294],"eff":74,"range":[58,97],"n":13,"x":6.7}
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":44,"us":false,"ref":true,"curve":[8,15,26,44],"eff":73,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> Independent instances run one tokenizer per worker with no shared state.
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
