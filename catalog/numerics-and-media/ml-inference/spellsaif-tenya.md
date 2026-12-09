# Tenya (compiled distilled Unigram tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core and CLI, Python training and distillation scripts` · `MIT` · 🟢 active

> An experimental tokenizer that swaps SentencePiece Unigram's Viterbi search for a greedy trie match: about 9x faster on a tiny sample, but it agrees with SentencePiece on under half the tokens.

| | |
|---|---|
| **Beats** | SentencePiece's Unigram tokenizer (the C++ library through its Python SWIG binding), the tokenizer Tenya is distilled from |
| **Claimed result** | On data/sample.txt: SentencePiece p50 0.415 ms vs Tenya LongestMatch 0.047 ms (8.8x) and PriorityMatch 0.124 ms (3.3x); throughput 3.67 vs 32.21 and 12.25 MB/s; 1.67 vs 23.30 and 11.28 M tokens/s (Tenya counts its own, more numerous tokens); teacher F1 agreement 38.57% and 43.80%; token count ratio 1.5469 and 1.9798 vs the teacher. README headline: 'over 9.5x' |
| **Workload** | Tokenize the repository's mixed prose and code sample (data/sample.txt) with a 500-piece vocabulary trained on the same file, repeated 1,000 times; SentencePiece via sp.encode_as_ids in Python, Tenya via its release-built CLI bench command. |
| **Metric** | latency per pass and throughput (MB/s, tokens/s), plus agreement with the teacher's segmentation |
| **Toolchain** | cargo build --release (default profile); rustc not stated; SentencePiece via the pip sentencepiece package |
| **Last commit** | 2026-05-28 |
| **Platforms** | Any Rust target |
| **Install** | Not on crates.io; clone the repository and build tenya-core or tenya-cli |
| **Links** | [repository](https://github.com/spellsaif/tenya) · [benchmark](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md) |

## Verdict

The speed is real in the narrow sense, 32.21 MB/s against 3.67 MB/s on the sample, but it comes from dropping the Viterbi search: Tenya agrees with the SentencePiece segmentation it replaces on only 38.57-43.80% of tokens (F1) and emits 1.5-2x as many tokens, so it is a different tokenizer rather than a faster SentencePiece, and the measurement is a 1.6 KB file with a 500-piece vocabulary.

**Why tier C:** First-party; the evaluation script, CLI benchmark and corpus are in the repository, but no hardware, OS or rustc is stated, the corpus is 1,596 bytes, and SentencePiece is timed through Python calls while Tenya's own CLI times itself.

## Use it when

- Training a new model from scratch where you control the tokenizer and can accept a greedy segmentation
- Throughput-bound preprocessing where segmentation quality relative to SentencePiece does not matter

## Skip it when

- Any already-trained model that expects SentencePiece's segmentation: the author warns the word boundaries will mismatch
- You need fewer tokens per text: Tenya emits 1.5-2x as many as the teacher

## How it is fast

Segmentation decisions are distilled offline into static priorities and the vocabulary is flattened into a contiguous prefix trie, so tokenizing is one forward greedy pass with no lattice, no dynamic programming and no heap allocation in the hot path.

## What it costs

- Segmentation diverges from the teacher (precision 31.93-33.06%, recall 48.69-64.87%)
- Not on crates.io; version 0.1.0

## Problems with the evidence

- Measured on a 1,596-byte file with a 500-piece vocabulary; no realistic corpus or vocabulary size was published
- SentencePiece is timed through per-call Python/SWIG invocations, Tenya through its own Rust CLI, so interpreter overhead counts against the baseline
- tokens/s compares each tokenizer's own token counts, and Tenya produces more tokens; the MB/s column is the like-for-like one
- No hardware, OS or compiler stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | **p50 Latency (ms)** | 0.415 ms | **0.047 ms** (8.8x faster) | **0.124 ms** (3.3x faster) |
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md)

> | **Throughput (MB/s)** | 3.67 MB/s | **32.21 MB/s** | **12.25 MB/s** | | **Throughput (Tokens/sec)**| 1.67 M tokens/s | **23.30 M tokens/s** | **11.28 M tokens/s** | | **Teacher F1 Agreement** | 100.00% (Baseline) | 38.57% | **43.80%** (+5.23%) | | **Boundary Precision** | 100.00% | 31.93% | 33.06% | | **Boundary Recall** | 100.00% | 48.69% | **64.87%** (+16.18%) | | **Token Count Ratio (vs Teach…
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md)

> The following evaluations were performed on a mixed-prose and code validation corpus (`data/sample.txt`):
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md)

> Tenya accelerates tokenization speeds by **over 9.5x**, processing up to **24 million tokens per second** on a single CPU core.
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md)

> python3 python/train_teacher.py --input data/sample.txt --vocab-size 500 --model-prefix teacher
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/README.md)

> _ = sp.encode_as_ids(corpus_text)
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/python/evaluate.py)

> teacher_tok_s = len(sp.encode_as_ids(corpus_text)) / teacher_p50
>
> — [github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915…](https://github.com/spellsaif/tenya/blob/b94a18db169da950cc000804c07a106d915328ff/python/evaluate.py)

> You cannot plug Tenya directly into an already-trained LLaMA model because the word boundaries will mismatch, resulting in garbage outputs.
>
> — [dev.to/nanasi/building-a-tokenizer-95x-faster-than-sentencepiece-un…](https://dev.to/nanasi/building-a-tokenizer-95x-faster-than-sentencepiece-unigram-in-pure-rust-bkl)

</details>
