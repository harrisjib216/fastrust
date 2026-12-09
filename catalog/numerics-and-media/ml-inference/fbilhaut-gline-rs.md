# gline-rs (GLiNER inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust GLiNER zero-shot NER runtime on ONNX Runtime, measured about 4x faster than the Python reference on one CPU run.

| | |
|---|---|
| **Beats** | GLiNER.py, the original Python implementation of GLiNER (PyTorch), on CPU |
| **Claimed result** | gliner-multitask-large-v0.5, token mode, 3 entity classes, first 100 NuNER entries: 6.67 sequences/second vs 1.61 for GLiNER.py (README: 4x faster on CPU). GPU (RTX 4080): 248.75 sequences/second, no Python comparison. |
| **Workload** | Named-entity extraction with gliner-multitask-large-v0.5 over the first 100 NuNER entries, token mode, flat_ner, threshold 0.5. |
| **Metric** | throughput (sequences/s) |
| **Hardware** | Intel Core i9 @2.3Ghz, 8 cores (12 threads) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-08-05 |
| **Platforms** | Platforms supported by ONNX Runtime through ort 2.0.0-rc.9; CUDA, TensorRT, DirectML, CoreML and ROCm execution providers via features |
| **Install** | cargo add gline-rs |
| **Links** | [repository](https://github.com/fbilhaut/gline-rs) · [documentation](https://docs.rs/gline-rs) · [benchmark](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md) |

## Verdict

One CPU run on 100 NuNER sentences measured 6.67 sequences/s against 1.61 for GLiNER.py, about 4x, but the Rust side runs the model through ONNX Runtime and the Python side through PyTorch, so most of the gap is the inference runtime rather than Rust pre- and post-processing. The run is on version 0.9.0; the crate is now at 1.1.0.

**Why tier C:** First-party; dataset, model, settings and CPU are stated, but there is no benchmark script for the Python side, no thread settings and no toolchain.

## Use it when

- Serving GLiNER entity extraction from a Rust service without a Python runtime
- CPU deployments where an ONNX Runtime path beats PyTorch eager

## Skip it when

- You can already run GLiNER's ONNX export from Python through onnxruntime, which removes most of the measured gap
- Models without an ONNX export

## How it is fast

Inference goes through ONNX Runtime (ort) on exported ONNX models rather than PyTorch eager execution, with tokenization by the Rust tokenizers crate and span or token decoding in Rust without Python overhead.

## What it costs

- Needs models converted to ONNX and an ONNX Runtime library
- Pinned to an ort release candidate (2.0.0-rc.9)

## Problems with the evidence

- PyTorch vs ONNX Runtime is the main variable, not Rust vs Python
- 100 sentences, one run, unstated thread counts, OS and software versions on the Python side
- Measured on gline-rs 0.9.0 (January 2025); the current release is 1.1.0

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> it appears that `gline-rs` can run **4x faster** on CPU than the original implementation out of the box:
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> | gline-rs | 6.67 |
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> | GLiNER.py | 1.61 |
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> * Dataset: subset of the [NuNER](https://huggingface.co/datasets/numind/NuNER) dataset (first 100 entries)
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> * Model: [gliner-multitask-large-v0.5](https://huggingface.co/knowledgator/gliner-multitask-large-v0.5)
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> * CPU specs: Intel Core i9 @2.3Ghz with 8 cores (12 threads)
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> * `gline-rs` version: 0.9.0
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> | gline-rs | 248.75 |
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

> ort = { version="=2.0.0-rc.9" }
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Cargo.toml)

> * GPU specs: NVIDIA RTX 4080 (16Gb VRAM)
>
> — [github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d95…](https://github.com/fbilhaut/gline-rs/blob/f1f8923a7af972855909302a843063d958f69d95/Readme.md)

</details>
