# Ferrum (Rust LLM, image and video inference server, against llama.cpp and vLLM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with CUDA and Metal kernels)` · `MIT` · 🟢 active

> Single-binary Rust LLM server: 1.5-1.85x llama.cpp's throughput on a quantized 4B model under concurrent load on an RTX 5090; roughly vLLM parity, mixed by model.

| | |
|---|---|
| **Beats** | llama.cpp's llama-server (b12069) for GGUF Q4_K_M weights and vLLM (0.31.0 for GPT-OSS) for BF16, GPTQ and MXFP4 weights, both with 32 request slots on the same GPU |
| **Claimed result** | RTX 5090, Qwen3.5-4B Q4_K_M, ShareGPT: C16 1,524.61 vs llama.cpp 824.84 output tok/s (1.85×), C8 1,044.50 vs 713.66 (1.46×); GPT-OSS-20B MXFP4 vs vLLM: C8 890.9–892.3 vs 819.8, C16 1383.5–1385.9 vs 1429.8; Qwen3-30B-A3B GPTQ INT4 vs vLLM at C16: 848.8 vs 1263.7 (0.672×) |
| **Workload** | Concurrent OpenAI-compatible chat requests from ShareGPT prompts at 8 and 16 concurrent streams, 64 requests x 2 repeats per cell, under P99 TTFT, TPOT and streaming inter-token latency limits |
| **Metric** | pooled output tokens per second (and TTFT / TPOT / ITL percentiles) |
| **Hardware** | NVIDIA RTX 5090 |
| **OS** | Linux |
| **Toolchain** | Ferrum v0.19.1 candidate (llama.cpp comparison) and 0.18.3-0.18.4 (vLLM comparisons); llama.cpp b12069; vLLM 0.31.0 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and WSL with CUDA SM89/SM120, Windows with CUDA SM89, macOS Apple Silicon (Metal), CPU fallback |
| **Install** | Install script from the README (prebuilt binaries) |
| **Links** | [repository](https://github.com/sizzlecar/ferrum-infer-rs) · [benchmark](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/docs/performance-rtx5090-popular-models-20261101.md) |

## Verdict

On one RTX 5090 with matched weights, request capacity and P99 latency limits, Ferrum served Qwen3.5-4B Q4_K_M at 1,524.61 output tok/s against llama.cpp's 824.84 at 16 concurrent requests (1.85x) and 1,044.50 vs 713.66 at 8 (1.46x), with lower TTFT. Against vLLM the README is careful: GPT-OSS-20B is 890.9-892.3 vs 819.8 tok/s at C8 but 1383.5-1385.9 vs 1429.8 at C16, and Qwen3-30B GPTQ trails vLLM (0.67-0.77x), so the clear win is over llama.cpp's server under concurrent load.

**Why tier A:** First-party, but the engine flags (llama-server --parallel 32, unified KV, flash attention; vLLM --max-num-seqs 32), versions, workload (ShareGPT, 64 requests x 2 repeats), SLO limits and hardware are published with per-run evidence; only two repeats per cell.

## Use it when

- Serving GGUF-quantized Qwen-family models to many concurrent clients on one NVIDIA GPU
- You want one binary with no Python for text, image and video generation

## Skip it when

- Your model and quantization are ones where vLLM measured faster (Qwen3-30B GPTQ INT4)
- Single-user local chat, where concurrency-driven gains don't apply

## How it is fast

Continuous batching with SLO-aware scheduling of prefill and decode, custom CUDA kernels for GGUF quantized matmuls (including an 8-bit-activation Q6 prefill path), and a native Rust serving stack with no Python runtime.

## What it costs

- Model support is per architecture and narrower than llama.cpp's or vLLM's

## Problems with the evidence

- One GPU model and two repeats per cell
- The 1.85x llama.cpp figure is from a v0.19.1 candidate build; the same comparison on 0.18.3 gave 1.51-1.78x
- Ferrum runs F16 activations where vLLM runs BF16, so numerics differ in the vLLM comparisons
- Built with heavy AI-assisted development; internal APIs still evolving

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **High-concurrency LLM serving**: On RTX 5090, Qwen3.5-4B Q4_K_M reaches **1,525 tok/s** at C16 (**1.85× llama.cpp**); GPT-OSS-20B MXFP4 reaches **892 tok/s** at C8 (**108.8% of vLLM**).
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/README.md)

> Same-session ShareGPT comparison (Ferrum v0.19.1 candidate with automatic Q6 prefill acceleration vs llama.cpp b12069; 64 requests × 2 repeats per cell, capacity 32, F16 KV, both passing P99 limits TTFT ≤500 ms, TPOT ≤50 ms, visible SSE ITL ≤100 ms;
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/README.md)

> | C8 | 47.23 / 56.70 ms | 153.78 / 196.50 ms | **1,044.50** / 713.66 (**1.46×**) | | C16 | 50.31 / 71.05 ms | 217.37 / 378.88 ms | **1,524.61** / 824.84 (**1.85×**) |
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/README.md)

> | GPT-OSS-20B · MXFP4 | 0.18.4 R11 | vLLM | 890.9–892.3 / 819.8 | 1383.5–1385.9 / 1429.8 | pass / pass |
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/README.md)

> Qwen3-30B GPTQ remains behind vLLM; small pooled leads on 9B BF16 and 35B reverse across repeats and do not establish a stable advantage.
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/README.md)

> | Qwen3-30B-A3B GPTQ INT4 | vLLM | 16 | 848.8 | 1263.7 | 0.672× | Both pass |
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/docs/performance-rtx5090-popular-models-20261101.md)

> | Qwen3.5-4B Q4_K_M | llama.cpp | 8 | 960.8 | 634.7 | 1.514× | Both pass |
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/docs/performance-rtx5090-popular-models-20261101.md)

> llama.cpp retains the existing baseline's `--kv-unified --kv-unified-per-slot 2048 --ctx-size 65536 --parallel 32 --ctx-checkpoints 0`
>
> — [github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b7576064…](https://github.com/sizzlecar/ferrum-infer-rs/blob/58402786b3e468141b75760641b73aad231e92cb/docs/performance-rtx5090-popular-models-20261101.md)

</details>
