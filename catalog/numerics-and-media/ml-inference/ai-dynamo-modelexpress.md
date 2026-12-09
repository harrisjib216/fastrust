# ModelExpress (model-weight and kernel-cache transfer for vLLM and SGLang)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Mixed licensing · `Rust server and CLI; Python client and vLLM/SGLang loaders` · `Apache-2.0` · 🟢 active

> Copies model weights GPU-to-GPU from a running replica; 48x vs a cold Hugging Face download but 6.4x vs local storage, and only 1.1x on time-to-ready unless kernel caches are also moved.

| | |
|---|---|
| **Beats** | vLLM's default weight loading: a cold pull from Hugging Face, or the default loader from local storage with a cold page cache |
| **Claimed result** | DeepSeek-V4-Pro weight loading: cold Hugging Face pull 8m 53s, ModelStreamer from S3 3m 16s (2.7×), local storage with cold page cache 1m 10s (7.6×), P2P GPU-to-GPU over NIXL/RDMA 11s (48×). API-ready time: cold start 8m 1s, P2P weights only 7m (1.1×), P2P weights and kernel artifacts 1m 44s (4.6×). P2P vs local storage: 6.4x (derived from page data) |
| **Workload** | Start a vLLM server for DeepSeek-V4-Pro (TP=8) on an 8xB200 node, measuring weight-loading time by source, and total time from process start to a ready API. |
| **Metric** | time |
| **Hardware** | 8x NVIDIA B200 GPU node with NVIDIA ConnectX-7 NICs |
| **Toolchain** | vLLM 0.23.0, TP=8, --enable-flashinfer-autotune |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux GPU clusters with NIXL-capable RDMA (Kubernetes/Helm deployment) |
| **Install** | python -m pip install ./modelexpress_client/python, plus the ModelExpress server and a metadata backend |
| **Links** | [repository](https://github.com/ai-dynamo/modelexpress) · [benchmark](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md) |

## Verdict

The headline 48x (11 s vs 8m 53s) compares a GPU-to-GPU RDMA copy from an already-running replica with downloading the checkpoint from Hugging Face, which is mostly network time. Against the default loader reading local storage with a cold page cache (1m 10s) the P2P path is 6.4x faster, and that is loading time only: P2P weights alone cut process-start-to-API-ready from 8m 1s to 7m (1.1x), because kernel compilation, autotuning and CUDA graph capture remain. Only with transferred JIT-kernel caches does startup reach 4.6x. The numbers look real, but the 48x baseline is not the fair default.

**Why tier C:** First-party; model, vLLM version, TP degree, flags and GPU node are stated, but the runs need an 8xB200 cluster with RDMA and no benchmark script or raw data is published.

## Use it when

- You scale out replicas of the same large model on an RDMA-connected GPU cluster and startup time matters
- You can also enable artifact transfer, which is where end-to-end startup gains come from

## Skip it when

- You start a single replica, or no compatible replica is already running to copy from
- You lack RDMA/NIXL networking: the fast path does not apply

## How it is fast

A new replica receives already loaded, post-processed and registered weights over NIXL/RDMA from a serving replica's GPU memory instead of reading and converting the checkpoint; the Rust server tracks which compatible copies exist. Pool or VMM-arena memory registration cuts NIXL registration from 8.16 s to 0.79-1.14 s, and transferring Triton/DeepGEMM/FlashInfer caches skips recompilation and autotuning.

## What it costs

- Needs a metadata backend, NIXL-compatible GPUs and the ModelExpress server
- Artifact reuse requires matching model, software stack and accelerator

## Problems with the evidence

- The 48x compares against a network download; against local storage the gain is 6.4x (derived from page data)
- P2P weights alone improved API-ready time by only 1.1x
- One model, one node type, first-party numbers

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Today, ModelExpress loads DeepSeek-V4-Pro weights from a serving replica in 11 seconds—a 48× speedup over a cold Hugging Face pull.
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/README.md)

> The cold-start and artifact-transfer runs used DeepSeek-V4-Pro with vLLM 0.23.0, TP=8, and `--enable-flashinfer-autotune` on an 8×B200 GPU node with NVIDIA ConnectX-7 NICs.
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | Cold pull from Hugging Face | 8m 53s | 1× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | ModelStreamer from S3 | 3m 16s | 2.7× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | High-throughput local storage, cold page cache | 1m 10s | 7.6× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | P2P GPU-to-GPU over NIXL/RDMA | 11s | 48× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> The P2P result starts from weights that are already loaded, post-processed, and registered on a compatible serving replica.
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | Cold start from VAST, no P2P source | 8m 1s | 1× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | P2P RDMA weights only | 7m | 1.1× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | P2P RDMA weights and kernel artifacts | 1m 44s | 4.6× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> P2P weight transfer alone removes most weight-loading time, but the new replica still pays for kernel compilation, autotuning, and CUDA graph capture.
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

> | Per tensor (default) | 8.16s | 1× |
>
> — [github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf…](https://github.com/ai-dynamo/modelexpress/blob/ebf1ddc09f97d431223cae852ccf0dfbd7881e9d/docs/BENCHMARKS.md)

</details>
