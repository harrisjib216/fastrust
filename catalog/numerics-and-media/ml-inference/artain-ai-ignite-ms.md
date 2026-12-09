# IgniteMS (batch text-embedding engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with native TensorRT` · `Apache-2.0` · 🟢 active

> Offline batch embedding engine in Rust on TensorRT: 1.4-3.6x the throughput of Hugging Face TEI on A100s, measured differently from TEI.

| | |
|---|---|
| **Beats** | Hugging Face Text Embeddings Inference (TEI) 1.9 CUDA image, tuned for throughput; Fastembed and SentenceTransformers as further baselines |
| **Claimed result** | 1 GPU, e5-small-v2: 56,002 msg/s vs TEI 16,412 (3.4x), Fastembed 8,907, SentenceTransformers 2,468; e5-small 1 GPU 3.6x; e5-large 8 GPUs 40,445 vs 28,664 msg/s (1.4x) |
| **Workload** | Embed 1M MSMARCO v2.1 passages (about 68 tokens each) with E5 models on 1 and 8 GPUs; IgniteMS with TensorRT 11 mixed precision, TEI over HTTP. |
| **Metric** | steady-state throughput (messages/s, tokens/s) |
| **Hardware** | AWS p4d.24xlarge, 8x NVIDIA A100 (README says 80GB, methodology says 40GB), 96 vCPUs |
| **OS** | Linux |
| **Toolchain** | TensorRT 11, mixed precision (FP16 matmuls, FP32 reductions) |
| **Measured** | 2026 |
| **Last commit** | 2026-06-04 |
| **Platforms** | Linux with NVIDIA GPUs; Docker image |
| **Install** | docker run --gpus all with the published image, or build natively |
| **Links** | [repository](https://github.com/artain-ai/ignite-ms) · [benchmark](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md) |

## Verdict

IgniteMS reports 1.4-3.6x the throughput of TEI on the same A100s, the gap shrinking from 3.4-3.6x on small E5 models to 1.4-1.5x on e5-large. The two are not measured the same way: TEI is timed through an HTTP client at saturation while IgniteMS is read from engine telemetry with input pre-loaded, and IgniteMS is an offline batch engine with TensorRT engines compiled per model, so part of the gap is serving overhead TEI must pay.

**Why tier C:** First-party; the harness (benchmark.py) is public and the instance type and TEI settings are stated, but measurement points differ between engines and the GPU memory size is given inconsistently (80 GB and 40 GB).

## Use it when

- Re-embedding millions of documents offline (vector DB reindexing, model swaps)
- You have NVIDIA GPUs and can afford per-model TensorRT compilation

## Skip it when

- Online, request-by-request embedding serving: TEI is built for that
- Large embedding models, where the gain is about 1.4x

## How it is fast

Compiles each model to a TensorRT engine with fused kernels, batches by length bucket for throughput, keeps all GPUs in one process and reads from disk with no HTTP stack.

## What it costs

- First run needs ONNX export and TensorRT compilation (5-10 minutes)

## Problems with the evidence

- TEI timed through an HTTP client, IgniteMS from engine telemetry with pre-loaded input
- Published tables use "representative clean runs"
- GPU memory size stated inconsistently

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> 256,000 msg/s on 8x A100. Up to 3.6x faster than Hugging Face TEI on same hardware.
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/README.md)

> | e5-small-v2 | 1 | 56,002 | 2,860,377 | 16,412 | 3.4x |
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> | e5-small | 1 | 55,958 | 3,178,595 | 15,378 | 3.6x |
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> | e5-large | 8 | 40,445 | 2,297,994 | 28,664 | 1.4x |
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> | Fastembed (ORT+CUDA) | 8,907 | 0.16x |
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> | SentenceTransformers | 2,468 | 0.04x |
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> p4d.24xlarge (8x A100 80GB), 1M MSMARCO passages, TensorRT 11 mixed precision:
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> - GPUs: 8x NVIDIA A100 40GB, NVLink
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> - Image: ghcr.io/huggingface/text-embeddings-inference:cuda-1.9
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> - TEI measured via HTTP client at saturation
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> - IgniteMS measured from engine telemetry
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

> Raw engine throughput: input pre-loaded, no file I/O or output writes.
>
> — [github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e3…](https://github.com/Artain-AI/ignite-ms/blob/7d1b69fb83fa98db42d2284007778e352ff17b45/BENCHMARKING.md)

</details>
