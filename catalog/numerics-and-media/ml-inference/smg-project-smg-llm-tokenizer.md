# llm-tokenizer (SMG gateway's tokenizer crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> The SMG gateway's tokenizer crate: about 28x faster than tokenizers 0.23.2's default pipeline in its own csv, but behind fastokens on most byte-level BPE vocabularies.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers: the 0.23.2 crate through its default pipeline (in the published csv) and the 1.0.0-rc.3 pipeline behind this crate's own API (the README's v1 column); the fastokens stack shown alongside |
| **Claimed result** | Encode, cold, ns per token, SMG 1.16.0 (margin vs fastokens / vs v1, positive = SMG faster): Llama 3.2 at 256 / 32k / 1m tokens 73.8 (-40 / +36), 63.7 (-24 / +58), 33.8 (-29 / +202); DeepSeek V4.1 81.5 (-40 / +43), 61.8 (-22 / +65), 39.3 (-33 / +179); Gemma 3 (byte-fallback) 166.5 (+160 / +232), 133.2 (+148 / +231), 64.8 (+185 / +582); BERT base (WordPiece) 106.8 (+1080 / -), 96.4 (+1076 / -), 101.2 (+1368 / -). Against tokenizers 0.23.2 (csv, Llama 3.2 32k cold, median of 3 rounds): 1803.710 ns vs SMG 63.743 ns per token; DeepSeek V4.1 32k cold 1810.277 vs 61.787. That is 28.3x and 29.3x, and a median of 24x over the 90 cold cells with both columns (derived from page data) |
| **Workload** | Encode one text at a time on one pinned core: 33 texts per size class of about 256, 2k, 32k, 128k, 500k and 1M tokens (multilingual news and source code, 17-39% non-ASCII bytes), each text different (cold) or the same text repeated (warm), over the tokenizer files of sixteen public checkpoints |
| **Metric** | ns per token, p50 of 30 encodes, median over rounds |
| **Hardware** | One x86-64 core per cell with its SMT sibling idle (CPU model not stated) |
| **OS** | Linux |
| **Toolchain** | Release builds with opt-level 3, fat LTO and one codegen unit (the fastokens stack with its own thin-LTO profile); SMG 1.16.0 release candidate, commit 378df2a52 |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target the crate builds for; the benchmark harness is Linux-only |
| **Install** | cargo add llm-tokenizer |
| **Links** | [repository](https://github.com/smg-project/smg) · [documentation](https://docs.rs/llm-tokenizer) · [benchmark](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md) |

## Verdict

Against Hugging Face tokenizers the crate wins big: its csv puts tokenizers 0.23.2 at about 1.8 µs per token on Llama 3.2 and DeepSeek V4.1 32k-token texts against SMG's 62-64 ns (about 28x, derived from page data), and the tokenizers 1.0 release-candidate pipeline trails it by 9% to 2120% cold. But fastokens, the other fast Rust stack in the same tables, beats it by up to 43% on cold encodes in 52 of the 54 size cells of the nine byte-level BPE vocabularies other than Mistral's tekken, and the 0.23.2 column looks unusually slow, so the 28x is not a typical tokenizers figure.

**Why tier C:** First-party harness published in the repository with pinned lockfiles, build profiles, corpus manifest and per-round csv, but the machine is described only as one x86-64 core, and the authors note other work ran on it during part of the run.

## Use it when

- Serving many requests through a Rust LLM gateway that must tokenize prompts and stream decoded tokens
- WordPiece (BERT-style) or byte-fallback BPE vocabularies (Gemma, Llama 2), where it led fastokens and the tokenizers 1.0 pipeline by 2x or more in every cold cell

## Skip it when

- You only need the fastest cold encoding of byte-level BPE vocabularies (Llama 3, DeepSeek, gpt-oss, GLM, Qwen): fastokens was ahead on nine of the ten
- Unigram (T5) models: it hands them to the tokenizers crate, and its 9-26% lead over fastokens there sits around the 20% code-placement band

## How it is fast

It reads Hugging Face tokenizer.json, tiktoken and tekken files and encodes them with its own native encoders (the csv's backend column reads hf:native) instead of the tokenizers crate's pipeline, handing only Unigram models to that crate. For repeated prompts it also offers an exact-match L0 cache and an L1 cache that reuses the encoding of a shared prefix up to a special-token boundary.

## What it costs

- A larger crate than tokenizers with gateway concerns built in (chat templates, Hub downloads, caching)
- Its cache costs memory per tokenizer and per thread, measured in the README's load and memory table

## Problems with the evidence

- The tokenizers 0.23.2 column, left out of the README tables, runs at about 1.8 µs per token; fastokens is 37x faster than it on Llama 3.2 32k cold here (48.750 ns median, derived from page data) but about 6x in Hugging Face's own tokbench, so the default pipeline is unusually slow on this corpus or harness
- Other work shared the machine during part of the run, and the authors put the code-placement noise between two builds at about 20% per cell
- Warm cells repeat one text with hot caches, which favours SMG's caching

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> A margin is the reference's time divided by SMG's, minus one: positive means SMG is faster.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> Corpus: 33 texts per size class of about 256, 2,000, 32,000, 128,000, 500,000 and 1,000,000 tokens
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | Llama 3.2 | byte-level BPE | 73.8 (-40 / +36) | 79.9 (-36 / +17) | 63.7 (-24 / +58) | 52.2 (-26 / +89) | 43.5 (-36 / +137) | 33.8 (-29 / +202) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | DeepSeek V4.1 | byte-level BPE | 81.5 (-40 / +43) | 81.7 (-39 / +9) | 61.8 (-22 / +65) | 61.9 (-28 / +80) | 52.7 (-34 / +115) | 39.3 (-33 / +179) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | Gemma 3 | byte-fallback BPE | 166.5 (+160 / +232) | 126.7 (+161 / +287) | 133.2 (+148 / +231) | 99.0 (+177 / +326) | 87.4 (+178 / +410) | 64.8 (+185 / +582) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | BERT base | WordPiece | 106.8 (+1080 / -) | 88.3 (+1085 / -) | 96.4 (+1076 / -) | 103.1 (+1078 / -) | 104.6 (+1301 / -) | 101.2 (+1368 / -) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | Llama 2 (byte fallback) | byte-fallback BPE | 115.9 (+136 / +168) | 46.0 (+150 / +368) | 28.0 (+232 / +914) | 20.6 (+276 / +1505) | 19.1 (+247 / +1935) | 17.7 (+299 / +2120) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> | GLM-5.3 | byte-level BPE | 78.1 (-39 / +37) | 74.9 (-43 / +18) | 57.6 (-20 / +84) | 44.3 (-22 / +120) | 41.8 (-35 / +135) | 32.8 (-27 / +198) |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> The csv files hold two more reference columns that the tables leave out: the `tokenizers` crate 0.23.2 through its default pipeline, and `tiktoken-rs` 0.12.1 on gpt-oss and Kimi K3.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> **v1**: this crate built with `--features tokenizers-v1`, so the `tokenizers` 1.0.0-rc.3 pipeline encodes and everything else is shared, which isolates the encoder.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> Other work ran on the machine's other cores during part of the run, so absolute figures may read high; the implementations of a cell run within the same minute, so the margins hold.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> Two builds of one source differ by about 20 % on a cell from code placement alone
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/README.md)

> llama-3.2-1b,32k,cold,tokenizers,1,0,1803.710,30,970122,445.6,tokenizers-crate 0.23.2 default-pipeline
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/benches/compare/encode-rounds.csv)

> llama-3.2-1b,32k,cold,smg-1.16.0,1,0,63.743,30,970122,318.8,smg hf:native [nativex1]
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/benches/compare/encode-rounds.csv)

> deepseek-v4.1-flash,32k,cold,tokenizers,2,0,1810.277,30,977598,236.8,tokenizers-crate 0.23.2 default-pipeline
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/benches/compare/encode-rounds.csv)

> deepseek-v4.1-flash,32k,cold,smg-1.16.0,1,0,61.787,30,977598,273.9,smg hf:native [nativex1]
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/benches/compare/encode-rounds.csv)

> Run on an otherwise idle machine, each stream on a physical core whose sibling is idle
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/tokenizer/benches/compare/README.md)

</details>
