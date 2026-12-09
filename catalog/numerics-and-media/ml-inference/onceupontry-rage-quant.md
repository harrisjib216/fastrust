# RAGE-QUANT (quantized GEMV kernels for GGUF CPU inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (AVX2 and FMA intrinsics)` · `AGPL-3.0-only (commercial license available)` · 🟡 stale

> Q8_0, Q6_K and Q4_K dot-product kernels on GGUF blocks; its 3x and 257x are against the author's own naive engine, never llama.cpp.

| | |
|---|---|
| **Beats** | The author's own earlier engine that dequantized GGUF weights to f32 before each GEMV (not llama.cpp) |
| **Claimed result** | AMD Ryzen 9 9900X, 12 threads, Qwen3-0.6B-Q8_0: decode latency 42ms before vs 14ms after (3.0x faster, against its own dequantize-first path); naive Rust 120,000ms vs 466ms (257x); sgemm BLAS 74,758ms vs 466ms (160x); throughput ~24 tok/s vs 67-71 tok/s; peak RAM 3.2GB vs 1.38GB |
| **Workload** | Batch-1 decode of Qwen3-0.6B in Q8_0 GGUF on CPU |
| **Metric** | decode latency per token and tokens per second |
| **Hardware** | AMD Ryzen 9 9900X, 12 threads, DDR5 |
| **Measured** | 2026-04 |
| **Last commit** | 2026-04-18 |
| **Platforms** | x86_64 with AVX2 and FMA for the SIMD paths |
| **Install** | cargo add rage-quant |
| **Links** | [repository](https://github.com/OnCeUponTry/RAGE-QUANT) · [documentation](https://docs.rs/rage-quant) · [benchmark](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/README.md) |

## Verdict

Every 'before' number is the author's own unoptimized engine: 3.0x is decode latency after switching from dequantize-then-dot to dotting quantized Q8_0 blocks directly (42 ms to 14 ms), and 257x and 160x are against a naive Rust loop and an f32 sgemm path. Dotting quantized blocks without materialising f32 weights is what llama.cpp's ggml already does, and no comparison with llama.cpp or any other GGUF runtime is given, so nothing shows it is faster than the default. The RAM figure is also stated two ways (57% less and 78.8% savings for 3.2 GB to 1.38 GB).

**Why tier C:** First-party; CPU, thread count and model are named and a Criterion micro-benchmark is in the repository, but the end-to-end engine behind the decode numbers is not published.

## Use it when

- Building your own pure-Rust GGUF inference engine and needing quantized dot-product kernels

## Skip it when

- You want fast CPU LLM inference: use llama.cpp, which already computes on quantized blocks
- AGPL licensing is a problem for your project

## How it is fast

It multiplies the input vector directly against quantized GGUF blocks (scale times an i8 dot product widened with AVX2) instead of dequantizing whole weight matrices to f32, cutting memory traffic per element from 4 bytes to about 1.06.

## Problems with the evidence

- No comparison against llama.cpp or another GGUF runtime
- The inference engine that produced the decode numbers is not in the repository

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Run LLMs 3x faster on your CPU — no GPU required.**
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/README.md)

> | Decode latency | 42ms | 14ms | **3.0x faster** | | Naive Rust | 120,000ms | 466ms | **257x faster** | | sgemm BLAS | 74,758ms | 466ms | **160x faster** | | Peak RAM | 3.2GB | 1.38GB | **57% less** | | Throughput | ~24 tok/s | 67-71 tok/s | **~3x more** |
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/README.md)

> Tested on: Qwen3-0.6B-Q8_0.gguf | AMD Ryzen 9 9900X | 12 threads | CPU-only
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/README.md)

> Traditional: for each block { dequantize(block) → f32[32] } → dot(f32_weights, f32_input) Optimized:   for each block { acc += d * sum(q_i * x_i) }
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/docs/cpu-optimizations.md)

> **Impact:** RSS 3.2GB to 1.38GB = **78.8% RAM savings** (57% reduction)
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/docs/cpu-optimizations.md)

> The cumulative effect: **decode 120,000ms (naive) to 466ms (optimized) = 257x improvement.**
>
> — [github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a…](https://github.com/OnCeUponTry/RAGE-QUANT/blob/70f0845c71f29141d546e41b6a3a28f88a7c2b96/docs/cpu-optimizations.md)

</details>
