# aprender-serve (formerly realizar, the realizr GGUF inference server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust GGUF LLM inference server with fused DP4A kernels and CUDA graphs; 1.63x Candle's decode speed but 0.83x llama.cpp's on an RTX 4090, with worse GPU perplexity.

| | |
|---|---|
| **Beats** | llama.cpp b7746 (llama-server, -ngl 99, Flash Attention) for quantized LLM inference; also Hugging Face Candle's quantized-qwen2 CLI |
| **Claimed result** | Decode throughput at concurrency 1, Qwen2.5-Coder-1.5B Q4_K_M on an RTX 4090 at 2520 MHz: llama.cpp b7746 443.6 tok/s, realizr 0.8.6 369.9 tok/s, Candle 227.4 tok/s; realizr is 1.63x Candle and 0.83x llama.cpp. Perplexity: llama.cpp GPU 12.97, realizr CPU FP32 12.72, realizr GPU DP4A 42.94. With continuous batching realizr reaches 3,220 tok/s at 32 concurrent requests (Candle has no server). |
| **Workload** | Greedy decoding of up to 256 tokens with Qwen2.5-Coder-1.5B-Instruct quantized to GGUF Q4_K_M, single request (c=1) for 30 s after a 5 s warm-up, plus a concurrency sweep to 32 for realizr |
| **Metric** | decode throughput (tokens/s); perplexity |
| **Hardware** | NVIDIA RTX 4090 with clocks locked at 2520 MHz (Lambda Vector); RTX 4060 Laptop for scaling checks |
| **Toolchain** | realizr 0.8.6, llama.cpp b7746, Candle with CUDA 12.6; rustc version not stated |
| **Measured** | 2026-04 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux with NVIDIA CUDA GPUs, and CPU |
| **Install** | cargo add aprender-serve (or cargo install aprender for the apr CLI) |
| **Links** | [repository](https://github.com/paiml/aprender) · [documentation](https://docs.rs/aprender-serve) · [benchmark](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md) |

## Verdict

The project's own showdown has llama.cpp, the default for quantized GGUF inference, ahead: 443.6 vs 369.9 decode tok/s on an RTX 4090 (realizr at 0.83x). The 1.63x win is over Candle, measured with a different method (Candle's CLI decode rate vs realizr through an HTTP load tool), and the fast GPU path's perplexity was 42.94 against llama.cpp's 12.97.

**Why tier C:** First-party, with GPU, clock lock, versions and commands stated and results in the repository, but engines are timed with different tools (CLI output for Candle, probador over HTTP for realizr and llama.cpp) and the load tool is the authors' own.

## Use it when

- You want a pure-Rust OpenAI-compatible inference server and are comparing against Candle rather than llama.cpp
- You serve many concurrent requests, where its continuous batching scaled to 3,220 tok/s at 32 requests

## Skip it when

- You already run llama.cpp, which was faster on the same GPU and model
- Output quality matters on the GPU DP4A path, whose perplexity was over three times llama.cpp's

## How it is fast

Captures a whole decode step in one CUDA graph (647 kernels, one launch), uses fused 4-bit DP4A GEMV kernels instead of separate dequantize and matmul, Flash Decoding over chunked KV cache, and Orca-style continuous batching in its server.

## What it costs

- The fastest GPU path trades accuracy (int8 DP4A accumulation) for speed
- Larger host memory footprint than a CLI runtime

## Problems with the evidence

- Candle's 227.4 tok/s is decode-only from its CLI while realizr's figures are full wall-clock through an HTTP load tool, so the 1.63x is not like for like
- One model (1.5B parameters, Q4_K_M) on one GPU with locked clocks
- The numbers are for realizr 0.8.6, before the crate was merged into aprender as aprender-serve
- Host RSS was 3,082 MB for realizr vs 449 MB for Candle, partly because one is a server and the other a CLI

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> | llama.cpp b7746 | **443.6** | **1.95x** | `-ngl 99`, Flash Attention | | **realizr 0.8.6** | **369.9** | **1.63x** | CUDA graph, Flash Decoding | | Candle | 227.4 | 1.00x | CLI native, per-op dispatch |
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> ### Showdown v15 (RTX 4090, 2520 MHz, probador N=3)
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> | **RTX 4090** (this repo) | **369.9** | **3,220** | 0.83x | Yes (647 nodes) |
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> | realizr CPU FP32 | **12.72** | Q4K dequant + FP32 matmul | | llama.cpp GPU | **12.97** | cuBLAS FP32 dequant | | realizr GPU FP8 | 41.31 | Batched prefill cuBLASLt | | realizr GPU DP4A | 42.94 | Sequential int8 accumulation |
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> **Qwen2.5-Coder-1.5B-Instruct Q4_K_M**
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> `--concurrency 1 --duration 30s --warmup 5s --max-tokens 256`
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> | CUDA graph (647 kernels, 1 launch) | Per-op dispatch (~640 launches) | **+26%** |
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/README.md)

> > Candle 227.4 is decode-only (no HTTP overhead). realizr > numbers are full wall-clock via probador.
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/performance.md)

> **What:** Candle 449 MB vs realizr 3,082 MB.
>
> — [github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f876…](https://github.com/paiml/candle-vs-apr/blob/c27f7d5d2137d0334e4994c0051f8760511dbbe1/performance.md)

> | `realizar = "0.8"` | `aprender-serve = "0.33"` | Shim available |
>
> — [github.com/paiml/aprender/blob/92998741e5995c814c7cc6fb936769234be5…](https://github.com/paiml/aprender/blob/92998741e5995c814c7cc6fb936769234be5d600/docs/migration.md)

</details>
