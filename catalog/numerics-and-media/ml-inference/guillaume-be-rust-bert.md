# rust-bert (text-generation pipelines)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of Hugging Face Transformers pipelines on libtorch; its 2021 benchmark ran beam-search and sampled text generation 1.6x to 4x faster than the Python library, but simple pipelines no faster.

| | |
|---|---|
| **Beats** | Hugging Face Transformers v4.2.2 pipelines in Python on PyTorch (GPU), with Rust tokenizers |
| **Claimed result** | rust-bert v0.12.1 vs Transformers v4.2.2: Marian translation approximately 60% faster; T5 translation approximately 50% reduced execution time at small batch, less at larger batches; BART summarization approximately 2x faster (with distillation, from 2.57s down to less than 600ms, close to 5x); GPT-2 text generation with sampling roughly 4x faster, approximately 2x without sampling; README: up to 2 to 4 times faster |
| **Workload** | Text-generation pipelines on GPU: Opus-MT Marian and T5-base translation with 6 beams, BART-large and DistilBART summarization with beam search, GPT-2 free generation of 64 tokens with 5 beams and sampling |
| **Metric** | mean execution time over at least 10 iterations after a warm-up |
| **Hardware** | AMD Ryzen 7 2700X, Nvidia RTX 2070, 32 GB RAM, NVMe 970 EVO |
| **OS** | Windows 10 (Marian C++ comparison on Ubuntu 20.04) |
| **Toolchain** | rust-bert v0.12.1 (tch-rs / libtorch); Python 3.7, Transformers v4.2.2; CUDA 10.2 |
| **Measured** | 2021-01-31 |
| **Last commit** | 2025-05-26 |
| **Platforms** | Linux, macOS and Windows with libtorch (CPU or CUDA), or ONNX Runtime through ort |
| **Install** | cargo add rust-bert (needs a libtorch download or the onnx feature) |
| **Links** | [repository](https://github.com/guillaume-be/rust-bert) · [documentation](https://docs.rs/rust-bert) · [benchmark](https://guillaume-be.github.io/2020-11-21/generation_benchmarks) |

## Verdict

The author's benchmark found the Rust port faster only where Python does the post-processing: about 60% faster for Marian translation, about 2x for BART summarization and about 4x for sampled GPT-2 generation, with no gain for classification-style pipelines. Those numbers are from January 2021 against Transformers v4.2.2 on an RTX 2070, and Transformers' generation code has been rewritten many times since, so the gap today is unmeasured.

**Why tier C:** First-party blog post with hardware, OS, CUDA and library versions and linked benchmark code, but most results are charts with approximate figures in the text, and no rustc version is given.

## Use it when

- Serving generation models (translation, summarization, GPT-2 style generation) from a Rust service without a Python runtime
- Latency-sensitive generation with beam search or sampling, where Python post-processing dominated

## Skip it when

- Classification, token classification or question answering: the author measured virtually identical performance to Python
- You need current model architectures quickly: the Rust port supports a fixed set of models

## How it is fast

The model forward pass uses the same libtorch kernels as PyTorch, so the gain comes from moving beam search, sampling, padding and the generation loop out of Python into compiled Rust.

## What it costs

- Requires a matching libtorch (or ONNX Runtime) native library
- Models must be converted to the Rust weight format

## Problems with the evidence

- Benchmarked in January 2021 against Transformers v4.2.2, CUDA 10.2 and an RTX 2070; Transformers has since reworked its generation utilities, so the gap is not re-measured
- Most results are presented as charts; the text gives only approximate percentages and multipliers
- The T5 translation advantage shrank significantly at larger effective batch sizes

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> For both input sizes, the Rust-based translation executes approximately 60% faster than its Python counterpart - regardless of the number of input sentences provided.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> approximately 50% reduced execution time for the Rust version. Interestingly, these benefits decrease significantly for larger effective batch sizes.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> Rust-based translation consistently runs approximately 2x faster than its Python counterpart.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> Combining distillation and implementation in Rust, the summarization of a document can be accelerated by a factor of close to 5, from 2.57s down to less than 600ms.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> with the Rust pipeline running roughly 4x faster than its Python equivalent.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> Rust is approximately 2x faster than Python for deterministic generation
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> For simple pipelines with low to no post-processing operations, there is little to gain from a Rust implementation.
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> AMD 2700X
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> Nvidia 2070 RTX
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> CUDA 10.2
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> Python 3.7, Transformers v4.2.2
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> rust-bert v0.12.1
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> last revision: 2021/01/31, updated benchmark with Transformers v4.2.2
>
> — [guillaume-be.github.io/2020-11-21/generation_benchmarks](https://guillaume-be.github.io/2020-11-21/generation_benchmarks)

> For text generation tasks (summarization, translation, conversation, free text generation), significant benefits can be expected (up to 2 to 4 times faster processing depending on the input and application).
>
> — [github.com/guillaume-be/rust-bert/blob/6db859ef097edfdda338004b4d60…](https://github.com/guillaume-be/rust-bert/blob/6db859ef097edfdda338004b4d60deebf6a3ab66/README.md)

</details>
