# Rustling (computational linguistics for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> Rust-backed Python library for n-gram models, HMMs, word segmentation, POS tagging and CHAT/ELAN/CoNLL-U parsing, 2x to 107x faster than NLTK and the usual pure-Python packages in its own benchmarks.

| | |
|---|---|
| **Beats** | NLTK (nltk.lm, PerceptronTagger), wordseg 0.0.5, pylangacq 0.19.1, hmmlearn 0.3.3, pympi-ling 1.70.2 and conllu 6.0.0 |
| **Claimed result** | Language models: fit 11x, score 2x, generate 86--107x vs NLTK; POS tagging: training 5x, tagging 17x vs NLTK; word segmentation 9x vs wordseg; HMM fit 14x, predict 0.9x, score 5x vs hmmlearn; CHAT parsing 7x-11x vs pylangacq; ELAN 4x-17x and TextGrid 3x-8x vs pympi-ling; CoNLL-U 15x vs conllu |
| **Workload** | Training and inference on the HKCanCor Cantonese corpus (~10K tagged sentences) for tagging, segmentation, HMM and language models; parsing CHAT, ELAN/TextGrid (CantoMap) and CoNLL-U (UD English-EWT) files. |
| **Metric** | speedup ratio (time) |
| **Toolchain** | Release build via maturin develop --release |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python wheels (PyPI and conda-forge); Rust crate |
| **Install** | pip install rustling |
| **Links** | [repository](https://github.com/jacksonllee/rustling) · [documentation](https://docs.rustling.io/) · [benchmark](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md) |

## Verdict

The project's own table shows Rustling ahead of each pure-Python package on nearly every task (2x to 107x), and it reports the one loss, HMM prediction at 0.9x against hmmlearn's compiled code. No hardware, timings or Python version are published, only ratios.

**Why tier C:** First-party; the benchmark scripts and data loaders are public, but the page gives only rounded speedup ratios with no machine, Python version or raw times.

## Use it when

- You train n-gram language models or perceptron taggers with NLTK and wait on them
- You parse large CHILDES/TalkBank CHAT, ELAN or CoNLL-U collections in Python

## Skip it when

- You mainly decode with HMMs: prediction measured 0.9x against hmmlearn

## How it is fast

Model training, decoding and file parsing run in compiled Rust over native data structures, with Python only passing data in and out.

## What it costs

- API differs from NLTK and the other packages; not a drop-in replacement

## Problems with the evidence

- Only rounded ratios are published; no hardware, Python version or absolute times
- Comparisons are against pure-Python packages; hmmlearn, the one with compiled internals, is matched or beaten narrowly

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against Python implementations from NLTK, wordseg (v0.0.5), pylangacq (v0.19.1), hmmlearn (v0.3.3), pympi-ling (v1.70.2), and conllu (v6.0.0).
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **Language Models** | Fit | **11x** | NLTK |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Score | **2x** | NLTK |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Generate | **86--107x** | NLTK |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **Word Segmentation** | LongestStringMatching | **9x** | wordseg |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **POS Tagging** | Training | **5x** | NLTK |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Tagging | **17x** | NLTK |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **HMM** | Fit | **14x** | hmmlearn |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Predict | **0.9x** | hmmlearn |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Score | **5x** | hmmlearn |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Reading from strings | **7x** | pylangacq |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Parsing utterances | **11x** | pylangacq |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **ELAN Parsing** | Parse single file | **4x** | pympi-ling |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Parse all files | **17x** | pympi-ling |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **TextGrid Parsing** | Parse single file | **3x** | pympi-ling |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> |  | Parse all files | **8x** | pympi-ling |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> | **CoNLL-U Parsing** | Parse from strings | **15x** | conllu |
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

> Most benchmarks use the **HKCanCor** corpus (~10K Cantonese sentences with POS tags)
>
> — [github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2c…](https://github.com/jacksonllee/rustling/blob/10b497d9ae4eab9706cec6003b6b2ca4353135fa/benchmarks/README.md)

</details>
