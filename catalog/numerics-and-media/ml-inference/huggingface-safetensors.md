# safetensors (tensor file format and loader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pickle-free tensor format with a Rust loader that memory-maps weights; loaded GPT-2 76.6x faster than torch.load on CPU and 2.1x on GPU in 2022.

| | |
|---|---|
| **Beats** | torch.load of a pickled PyTorch checkpoint (pytorch_model.bin), PyTorch version not stated (late 2022) |
| **Claimed result** | Loading gpt2 weights: CPU, safetensors 0:00:00.004015 vs pytorch 0:00:00.307460, 'faster than pytorch by: 76.6 X'; GPU (Tesla T4), 0:00:00.165206 vs 0:00:00.353889, 2.1 X. README: BLOOM on 8 GPUs from 10mn with PyTorch weights to 45s |
| **Workload** | Loading the GPT-2 checkpoint once from the Hugging Face Hub cache into a dict of tensors, on CPU and onto cuda:0, timed with datetime around load_file vs torch.load |
| **Metric** | time (single load) |
| **Hardware** | Intel Xeon CPU @ 2.00GHz (Colab); Tesla T4 GPU, driver 460.32.03, CUDA 11.2 |
| **OS** | Ubuntu 18.04.6 LTS |
| **Toolchain** | Python safetensors and PyTorch, versions not stated |
| **Measured** | 2022-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Rust crate plus Python bindings (PyTorch, NumPy, TensorFlow, JAX/Flax, PaddlePaddle) |
| **Install** | cargo add safetensors, or pip install safetensors |
| **Links** | [repository](https://github.com/huggingface/safetensors) · [documentation](https://huggingface.co/docs/safetensors) · [benchmark](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx) |

## Verdict

Loading GPT-2 weights, safetensors took 4 ms against 307 ms for torch.load on CPU (76.6x) and 165 ms against 354 ms onto a T4 GPU (2.1x). The CPU figure measures a memory-mapped load whose pages are read later, the docs concede the same is possible in pure PyTorch, and torch.load's mmap=True option in current PyTorch can narrow it; the numbers date from November 2022.

**Why tier C:** First-party; the timing code is in the docs (and a Colab notebook) and the OS, CPU and GPU are stated, but PyTorch and safetensors versions are not and each load is timed once.

## Use it when

- Distributing or loading model weights, where it also removes pickle's arbitrary-code-execution risk
- Loading only some tensors (sharded or multi-GPU setups), which the format allows without reading the whole file

## Skip it when

- You expect 76x end-to-end: on CPU the mapped pages are read when tensors are first used, so total time to first inference shrinks far less
- Your stack already loads PyTorch checkpoints with torch.load(mmap=True, weights_only=True)

## How it is fast

A safetensors file is an 8-byte header length, a JSON header of names, dtypes, shapes and offsets, and the raw tensor bytes, so loading is a memory map plus pointer arithmetic: no unpickling and no intermediate copies. On GPU the bindings create empty tensors and copy straight from the mapped file with cudaMemcpy, skipping a CPU-side allocation.

## What it costs

- Only plain tensors and string metadata, no arbitrary Python objects in the file
- Memory-mapped loads tie tensor lifetime to the file staying in place

## Problems with the evidence

- November 2022 numbers on Colab with unstated PyTorch and safetensors versions; one load each
- The CPU time covers mapping, not reading the roughly 500 MB of weights; the docs note the same speedup is possible in pure PyTorch
- The BLOOM figure (10 minutes to 45 s) has no published setup

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Loaded safetensors 0:00:00.004015 Loaded pytorch 0:00:00.307460 on CPU, safetensors is faster than pytorch by: 76.6 X
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> This speedup is due to the fact that this library avoids unnecessary copies by mapping the file directly. It is actually possible to do on [pure pytorch]
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> * OS: Ubuntu 18.04.6 LTS * CPU: Intel(R) Xeon(R) CPU @ 2.00GHz
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> Loaded safetensors 0:00:00.165206 Loaded pytorch 0:00:00.353889 on GPU, safetensors is faster than pytorch by: 2.1 X
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> * GPU: Tesla T4 * Driver Version: 460.32.03 * CUDA Version: 11.2
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> The library works by memory mapping the file, creating the tensor empty with pytorch and calling `cudaMemcpy` directly to move the tensor directly on the GPU.
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/docs/source/speed.mdx)

> to load the model on 8 GPUs from 10mn with regular PyTorch weights down to 45s.
>
> — [github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7…](https://github.com/huggingface/safetensors/blob/5161af8342259dc61efc8d2f1d7c2161267b958a/README.md)

</details>
