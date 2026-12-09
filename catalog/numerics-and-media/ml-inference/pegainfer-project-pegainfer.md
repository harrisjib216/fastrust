# PegaInfer (Rust and CUDA LLM serving engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with CUDA kernels)` · `Apache-2.0` · 🟢 active

> A Rust and CUDA LLM server with no Python runtime that starts in 3 s instead of vLLM's 70 s and uses a fifth of its host memory, and serves Qwen3-4B with lower latency than vLLM 0.24 under heavy load.

| | |
|---|---|
| **Beats** | vLLM 0.24.0 (PyPI) serving the same Qwen3-4B BF16 model on the same RTX 5090, prefix cache on |
| **Claimed result** | Qwen3-4B, in=1024/out=128, Poisson arrivals, pegainfer vs vLLM 0.24.0: QPS 1 126.3 vs 126.2 out tok/s, TTFT p50 45.2 vs 54.9 ms; QPS 8 1007.8 vs 1006.9 tok/s, TTFT 51.1 vs 66.9 ms, TPOT 11.39 vs 11.97 ms; QPS 16 1979.9 vs 1687.9 tok/s, TTFT 203.8 vs 3832.3 ms, TPOT 46.92 vs 79.42 ms (README: +17% throughput, 19x lower TTFT, 40% lower TPOT). Resident memory idle 771 MB vs 3814 MB; cold startup to HTTP ready 2.99 s vs 70.0 s; warm compile cache ~3.0 s vs 32.7 s; warm prefix-cache TTFT at 16384 tokens 26.3 vs 95.6 ms p50 (3.6x) |
| **Workload** | OpenAI-compatible serving of Qwen3-4B (and 8B) in BF16 at tensor parallel 1, driven by the Rust vllm-bench client on the same host with random 1,024-token prompts and 128-token greedy outputs, Poisson arrivals at fixed QPS for 60 s per point (seed 42); plus startup time, RSS and warm prefix-cache TTFT. |
| **Metric** | throughput, latency, startup time and memory |
| **Hardware** | 1x NVIDIA GeForce RTX 5090 (32 GB), driver 590.48.01 |
| **OS** | Linux |
| **Toolchain** | Release build with CUDA 13.1 (CUDA_HOME=/usr/local/cuda-13.1), CUDA Graph and prefix cache on; rustc version not stated |
| **Measured** | 2026-07 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux with NVIDIA GPUs (CUDA) |
| **Install** | Build from source with CUDA 13.x; serves an OpenAI-compatible HTTP API |
| **Links** | [repository](https://github.com/pegainfer-project/pegainfer) · [documentation](https://pegainfer.org/) · [benchmark](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md) |

## Verdict

The published Qwen3-4B sweep shows parity with vLLM up to QPS 4, then lower latency from QPS 8 up (TTFT p50 51.1 vs 66.9 ms at QPS 8) and, at the overloaded QPS 16 point, 17% more throughput with 19x lower TTFT; startup (2.99 s vs 70.0 s cold) and idle memory (771 vs 3814 MB) are clear wins. But below saturation both engines deliver the offered load, so throughput is equal, and the authors note the tables came from a fixed-seed harness whose later points could replay earlier prompts as warm prefix-cache hits, making results order-dependent.

**Why tier C:** First-party; GPU, driver, CUDA, both engine versions, the workload and the sweep scripts are given, but each QPS point is a single 60 s run, the authors flag the harness as order-dependent, and no rustc version is stated.

## Use it when

- Startup time and host memory matter: autoscaling, many small deployments, or frequent restarts
- You serve one of the supported model families (Qwen3, Qwen3.5, Gemma 4, GLM and others) near saturation, where its latency lead over vLLM showed up

## Skip it when

- You need vLLM's breadth of models, quantization formats and hardware: PegaInfer supports a fixed list per model and targets NVIDIA GPUs
- Your load is light: at QPS 1 to 4 throughput and latency were comparable to vLLM

## How it is fast

Each model owns its scheduler, state and hand-written kernels, run under CUDA Graphs, in a single Rust process with no PyTorch or Python; weights are memory-mapped from safetensors, which is where the fast cold start and small resident set come from, and the prefix cache serves warm prompts without recomputing prefill.

## What it costs

- Model support is per-model code rather than a generic transformer runtime, so new architectures need new engine work
- NVIDIA and CUDA only

## Problems with the evidence

- First-party benchmark; each QPS point is one 60 s run with no repeats or variance
- The authors note the tables were measured with an earlier fixed-seed harness in which later sweep points could replay earlier prompts as warm prefix-cache hits, so results are order-dependent and re-runs with the current script are not directly comparable
- Below saturation both engines simply deliver the offered load, so the equal tok/s up to QPS 12 says nothing about peak throughput; the 17% gain is at an overloaded QPS 16 point
- vLLM's resident memory is summed over its process tree; GPU memory at default utilization was similar (28832 vs 30290 MiB)
- Compared with vLLM 0.24.0 only; other panels in the README use different hardware and workloads

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> **TL;DR:** pegainfer Qwen3-4B TP1 on one RTX 5090 (32 GB): beats vLLM 0.24.0 at every QPS point from QPS 8 up — at QPS 16 it's +17% throughput (1980 vs 1688 tok/s), 19× lower TTFT (204 ms vs 3832 ms), 40% lower TPOT (47 ms vs 79 ms).
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | GPU | 1× NVIDIA GeForce RTX 5090 (32 GB), driver 590.48.01 | | CUDA | 13.1 build (`CUDA_HOME=/usr/local/cuda-13.1`) | | Model | Qwen3-4B / Qwen3-8B, BF16 safetensors, TP1 | | pegainfer | main @ `70888b2`, release build, CUDA Graph on (default), prefix cache on | | vLLM | 0.24.0 (PyPI), prefix cache on (default), `--max-model-len 8192` | | Client | `vllm-bench` (Rust) on localhost, same host, sam…
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | 1 | 126.3 | 126.2 | 45.2 ms | 54.9 ms | 6.53 ms | 6.71 ms |
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | 8 | 1007.8 | 1006.9 | 51.1 ms | 66.9 ms | 11.39 ms | 11.97 ms |
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | 16 | **1979.9** | 1687.9 | **203.8 ms** | 3832.3 ms | **46.92 ms** | 79.42 ms |
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | RSS before stress, loaded and idle | **771 MB** | 3814 MB | | RSS after stress | **1064 MB** | 3863 MB | | Startup to HTTP ready, cold | **2.99 s** | 70.0 s | | Startup, warm compile cache | **~3.0 s** | 32.7 s | | GPU memory, default utilization | 28832 MiB | 30290 MiB |
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> | 16384 | 1143.9 ms | **26.3 ms** | 27.9 ms | 95.6 ms | 98.2 ms |  pegainfer wins warm TTFT at every length; the 16k warm-cache path is 3.6× faster than vLLM p50.
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> Harness note: these tables were measured with the earlier fixed-seed harness — one seed (42) for every sweep point against one long-lived server with the prefix cache on, so later points can replay earlier points' prompts as warm-prefix hits and results are order-dependent.
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> Last touched: 2026-07
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/docs/models/qwen3/serving-performance.md)

> PegaInfer serves LLMs through an OpenAI-compatible API. Each model owns its scheduler, state, and kernels; serving and KV infrastructure are shared. No PyTorch or Python runtime.
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/README.md)

> license = "Apache-2.0"
>
> — [github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda250…](https://github.com/pegainfer-project/pegainfer/blob/37c9e8b3b47e16a99fda25092af774a5349cdbee/Cargo.toml)

</details>
