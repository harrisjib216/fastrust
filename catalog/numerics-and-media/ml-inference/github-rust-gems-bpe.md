# bpe and bpe-openai (GitHub's byte-pair encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> GitHub's BPE tokenizer for exact token counting; about 3x faster than tiktoken and 10x faster than HF tokenizers per its README, with the tiktoken gap mostly from the regex.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers (0.22 when the charts were last regenerated, 0.2x when the prose ratios were written in 2024) and tiktoken through tiktoken-rs (CoreBPE::encode_ordinary), o200k vocabulary |
| **Claimed result** | Encoding o200k slices of 10 to 10,000 tokens with pre-tokenization, producing tiktoken's exact tokens: about 3x faster than tiktoken (the overview says ~3.5x) and about 10x faster than the Hugging Face encoder. Without pre-tokenization, BPE alone: about 10x faster than the Hugging Face BPE tokenizer. On inputs that pre-tokenization cannot split, tiktoken grows quadratically while bpe stays linear (chart only). |
| **Workload** | Single-threaded encoding of slices of 10, 100, 1,000 and 10,000 tokens cut from a random 20,000-token text, o200k vocabulary, each slice encoded from scratch; a second run strips pre-tokenization from bpe and Hugging Face (tiktoken cannot turn it off), and a third uses a worst-case input that pre-tokenization cannot split. |
| **Metric** | time |
| **Hardware** | MacBook Air M4 (charts regenerated 2026-02); MacBook Pro M1 for the earlier 2024 runs the prose ratios come from |
| **OS** | macOS |
| **Toolchain** | cargo criterion; rustc version and flags not stated |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Pure Rust, any target |
| **Install** | cargo add bpe-openai (cl100k and o200k with pre-tokenization), or cargo add bpe for the raw encoders |
| **Links** | [repository](https://github.com/github/rust-gems) · [documentation](https://docs.rs/bpe) · [benchmark](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md) |

## Verdict

The README puts the backtracking encoder about 3x ahead of tiktoken and about 10x ahead of Hugging Face tokenizers on realistic text, but says the tiktoken gap comes mainly from a faster pre-tokenization regex and that without it performance is comparable. The ratios are rounded prose from the 2024 runs; the charts were regenerated on a MacBook Air M4 in February 2026 without updating the text, and the only independent harness (Hugging Face's tokbench) could not run bpe-openai on its models, so there is no third-party number.

**Why tier D:** First-party. The criterion benchmark code is public and the machine is named, but the results are published only as SVG charts with text converted to outlines; the quotable figures are rounded ratios in the prose, with no rustc version or flags.

## Use it when

- You count tokens for chunking or budgeting and need sub-range counts or incremental counting while appending text, which tiktoken and Hugging Face cannot do without re-encoding.
- You tokenize untrusted input with OpenAI vocabularies and want linear time on text that pre-tokenization cannot split, where tiktoken goes quadratic.
- You only need cl100k or o200k and want a pure-Rust encoder without Python.

## Skip it when

- You need vocabularies other than cl100k and o200k with their pre-tokenizer: plain bpe has no pre-tokenizer, which is why tokbench could not run it on gpt2 or Llama 3.
- Raw encoding speed on ordinary text is the goal: Hugging Face tokenizers 1.0 release candidates and several newer crates report several times tiktoken's throughput, and bpe has no independent number against them.

## How it is fast

The backtracking encoder walks the text with an Aho-Corasick automaton (daachorse) over the vocabulary, takes the longest matching token and backtracks only when the pair with the previous token could not appear in a real BPE encoding, a compatibility check that needs a handful of table lookups. That makes encoding linear in the input instead of the repeated-merge loop tiktoken and Hugging Face run per pre-token. bpe-openai also replaces tiktoken's fancy-regex pre-tokenizer (which needs backtracking for the look-ahead) with regex-automata plus a hand-written look-ahead fix-up, which is where most of the end-to-end gain over tiktoken comes from.

## What it costs

- Only OpenAI's cl100k and o200k come with pre-tokenization built in; other models need you to supply the vocabulary and split rules.
- The automaton and pair tables are built ahead of time and loaded into memory: tokbench measured 33.7 MB of live heap after loading, against 31.6 MB for tiktoken.

## Problems with the evidence

- The 3x, ~3.5x and 10x figures are rounded prose written for the 2024 runs on a MacBook Pro M1; the February 2026 commit that regenerated the charts on an M4 changed only the machine name in the text, so the ratios were not re-derived.
- The charts were last regenerated with tiktoken-rs 0.9 and tokenizers 0.22; the benchmark crate now pins tiktoken-rs 0.12 and tokenizers 1.0.0-rc.4, whose numbers are not published.
- The README itself attributes the tiktoken gap mainly to the pre-tokenization regex, not the BPE algorithm, and says the two are comparable without it.
- Hugging Face's tokbench lists rust-gems-bpe but recorded 0 verified and 16 unsupported cells (gpt2 and Llama 3 vocabularies), so no independent throughput exists.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> For the standard encoding or counting task, the algorithm is about 10x faster than the Huggingface BPE tokenizer.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> This shows a ~3.5x performance improvement for our fastest correct encoder compared to the tiktoken library.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> All benchmarks were run single-threaded on a MacBook Air M4.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> The benchmark measured the runtime of encoding of slices of lengths 10, 100, 1000, and 10000 from a random 20000 token original text using the o200k token set.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> In this benchmark all tokenizers pre-tokenize their input and produce the same tokens and decoded texts as the tiktoken tokenizer.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> The backtracking encoder is about 3x faster than tiktoken. This can mainly be attributed to optimizations in the pre-tokenization that allowed us to use a faster regex engine. Without those, their performance is comparable. The backtracking encoder is about 10x faster than the Huggingface encoder.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> This case is particularly challenging for tiktoken, which shows a quadratic growth with the input size.
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/README.md)

> All benchmarks were run single-threaded on a MacBook Pro M1.
>
> — [github.com/github/rust-gems/blob/3d635045e31ffcd4ea3b6007bcfca473ce…](https://github.com/github/rust-gems/blob/3d635045e31ffcd4ea3b6007bcfca473cea56dcc/crates/bpe/README.md)

> tiktoken-rs = "0.9" tokenizers = { version = "0.22", features = ["http"] }
>
> — [github.com/github/rust-gems/blob/bba0765468365e356f7e26d74ddefb6c1e…](https://github.com/github/rust-gems/blob/bba0765468365e356f7e26d74ddefb6c1e32581e/crates/bpe/benchmarks/Cargo.toml)

> version = "=1.0.0-rc.4",
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/benchmarks/Cargo.toml)

> |text| tiktoken.encode_ordinary(text),
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe/benchmarks/performance.rs)

> regex-automata = "0.4"
>
> — [github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86…](https://github.com/github/rust-gems/blob/3d9b075a8faa22ad48d33038f117686b86221709/crates/bpe-openai/Cargo.toml)

> | rust-gems-bpe | 0 | 0 | 16 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> `bpe-openai` only; plain `bpe` has no pre-tokenizer
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> {"name":"rust-gems-bpe","loaded":33.7,"working":34.2
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tiktoken","loaded":31.6,"working":32.0
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
