# underthesea-core (Rust CRF tagger and trainer for Vietnamese NLP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension for Python)` · `GPL-3.0` · 🟢 active

> Rust CRF tagger and trainer that replaced python-crfsuite in underthesea: 12 to 19% faster inference and 1.24x faster word-segmentation training, but slightly slower POS training.

| | |
|---|---|
| **Beats** | python-crfsuite (Python bindings to the CRFsuite C/C++ library), which underthesea used for CRF inference and training before v9.2.5 |
| **Claimed result** | Training (200 iterations): word segmentation 98.34s vs python-crfsuite 121.69s (1.24x faster), POS tagging 254.07s vs 243.22s (4% slower); inference per call: word_tokenize 1.18ms vs 1.45ms, pos_tag 2.93ms vs 3.58ms, ner 8.49ms vs 9.61ms, chunk 5.65ms vs 6.19ms |
| **Workload** | Training CRF word-segmentation (562,885 features, 2 labels) and POS-tagging (626,723 features, 16 labels) models with L-BFGS/OWL-QN; inference timed through underthesea's word_tokenize, pos_tag, ner and chunk over 100 iterations |
| **Metric** | training wall time (s); mean inference time per call (ms) |
| **Hardware** | AMD EPYC 7713 64-Core Processor |
| **OS** | Linux |
| **Toolchain** | Rust 1.75+ release with LTO; Python 3.12 |
| **Measured** | 2026-01-31 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Python 3.10+ wheels; the Rust crate builds on any Rust target |
| **Install** | pip install underthesea-core (or cargo add underthesea_core) |
| **Links** | [repository](https://github.com/undertheseanlp/underthesea) · [documentation](https://pypi.org/project/underthesea-core/) · [benchmark](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md) |

## Verdict

The headline 1.24x is training for word segmentation only (98.34 s vs 121.69 s at 200 iterations); POS-tagging training is 4% slower (254.07 s vs 243.22 s), both tasks are slower at 10 iterations, and the inference gain is 9 to 19% per call, measured through the whole underthesea pipeline.

**Why tier C:** First-party blog post with CPU, Python version and a loose Rust version; the training scripts live in a separate repository.

## Use it when

- Vietnamese NLP with underthesea, where it is already the default
- You want CRF models without a C++ toolchain or python-crfsuite dependency

## Skip it when

- POS-style training with many labels, where python-crfsuite was as fast or faster
- Short training runs: at 10 iterations both tasks trained slower than python-crfsuite

## How it is fast

Featurization and Viterbi tagging run in one Rust module, so features never round-trip through Python lists; training uses flat offset-indexed feature arrays, 4-way unrolled forward-backward loops, fused loops and unchecked indexing.

## What it costs

- Uses unsafe unchecked indexing in the trainer's hot loops

## Problems with the evidence

- Inference times include the whole underthesea pipeline, not just the CRF
- One machine, first-party; the training scripts are in a separate repository
- GPL-3.0 license

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> 1.24x faster than python-crfsuite for word segmentation
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/extensions/underthesea_core/README.md)

> We benchmarked both versions on the same hardware (AMD EPYC 7713, Linux, Python 3.12) with 100 iterations:
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | word_tokenize | 1.45ms | 1.18ms | **-19%** |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | pos_tag | 3.58ms | 2.93ms | **-18%** |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | ner | 9.61ms | 8.49ms | **-12%** |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | chunk | 6.19ms | 5.65ms | **-9%** |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Word Segmentation | 562,885 | 2 | 2m 2s | **1m 38s** | **1.24x faster** |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | POS Tagging | 626,723 | 16 | 4m 3s | 4m 14s | ~equal (4% slower) |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | POS Tagging | python-crfsuite | 243.22s | 95.98% |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | POS Tagging | underthesea-core | 254.07s | 95.97% |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Word Segmentation | python-crfsuite | 121.69s | 98.89% / 98.00% F1 |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Word Segmentation | underthesea-core | 98.34s | 98.89% / 98.00% F1 |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Word Segmentation | python-crfsuite | 6.78s | 81.44% F1 |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Word Segmentation | underthesea-core | 11.99s | 82.81% F1 |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> | Rust | 1.75+ (release mode with LTO) |
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

> ### Training Benchmark Results (200 iterations)
>
> — [github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755…](https://github.com/undertheseanlp/underthesea/blob/f2ef9bf3ae51b64f50fe4755cb9e70ff95d3b8d1/docs/blog/2026-02-02-rewrite-rust-crf-model.md)

</details>
