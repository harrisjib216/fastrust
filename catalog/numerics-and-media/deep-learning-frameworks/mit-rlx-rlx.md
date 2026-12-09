# RLX (Rust tensor compiler and runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust ML compiler and runtime with one IR for many backends; on one small encoder on an M4 Pro its Metal path beats eager PyTorch-MPS (16.6 ms vs 26.7 ms at batch 32).

| | |
|---|---|
| **Beats** | PyTorch in eager mode on the Apple GPU (MPS) and CPU, and ONNX Runtime (CPU and CoreML), on the same model and batch sizes |
| **Claimed result** | all-MiniLM-L6-v2, batch 32, median latency: RLX-Metal 16.6 ms vs PyTorch-MPS 26.7 ms; RLX CPU 55.2 ms vs PyTorch-CPU 67.9 ms and ONNX Runtime 118.6 ms. MNIST MLP training: 946,487 img/s vs NumPy+BLAS 787,349 img/s |
| **Workload** | Sentence-embedding inference with all-MiniLM-L6-v2 across batch sizes 1-32, and LeNet/MLP training on MNIST, under one input-generation and p50 methodology on one host. |
| **Metric** | latency (p50) and training throughput |
| **Hardware** | Apple M4 Pro (one RLX-CUDA bar on an NVIDIA RTX) |
| **OS** | macOS |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPU, Apple Metal/MLX/ANE, CUDA, ROCm, Vulkan, wgpu and others; macOS, Linux, iOS, Android |
| **Install** | cargo add rlx |
| **Links** | [repository](https://github.com/MIT-RLX/rlx) · [documentation](https://docs.rs/rlx) · [benchmark](https://arxiv.org/html/2609.37916v1) |

## Verdict

On all-MiniLM-L6-v2 at batch 32 the Metal backend's p50 was 16.6 ms against 26.7 ms for PyTorch-MPS, and the CPU path 55.2 ms against 67.9 ms for PyTorch-CPU and 118.6 ms for ONNX Runtime. That is one small encoder on one Apple M4 Pro against eager PyTorch (no torch.compile), the training comparison is read off a chart that the authors describe as showing parity rather than a win, and the MNIST throughput lead is over NumPy plus BLAS.

**Why tier C:** First-party; the chip is named and the inference numbers are given in the text, but the training numbers are read from figures and no toolchain or build settings are stated.

## Use it when

- Running small transformer encoders from Rust on Apple Silicon without a Python stack

## Skip it when

- Training at scale on NVIDIA GPUs, where the authors make no claim against cuDNN-tuned stacks

## How it is fast

A three-level IR with region fusion (fused attention, QK-RoPE) lowered per backend, and a router that picks the fastest available backend for each model.

## What it costs

- Operator coverage differs by backend (the CPU backend lowers the most ops)

## Problems with the evidence

- First-party, one model, one machine
- Baseline is eager PyTorch, not torch.compile or MLX
- Training results are read from charts

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> RLX-Metal – the router’s pick – is fastest at every batch ( 16.6 16.6 ms at batch 32, ∼ \sim 3.3 × \times over its own CPU path at 55.2 55.2 ms), ahead of the best external, PyTorch-MPS ( 26.7 26.7 ms); RLX’s CPU path matches or beats PyTorch-CPU ( 67.9 67.9 ms at batch 32) and leads ONNX Runtime ( 118.6 118.6 ms at batch 32) from batch 4
>
> — [arxiv.org/html/2609.37916v1](https://arxiv.org/html/2609.37916v1)

> In the MNIST training table, RLX also has the top-throughput entry (graph-fused MLP: 946,487 img/s), above NumPy + {+} BLAS (787,349 img/s)
>
> — [arxiv.org/html/2609.37916v1](https://arxiv.org/html/2609.37916v1)

> The chart shows portability and parity, not a claim that RLX beats a vendor-tuned cuDNN/cuBLAS pipeline
>
> — [arxiv.org/html/2609.37916v1](https://arxiv.org/html/2609.37916v1)

> Every bar is an Apple M4 Pro except green-edged RLX-CUDA (NVIDIA RTX)
>
> — [arxiv.org/html/2609.37916v1](https://arxiv.org/html/2609.37916v1)

</details>
