# mistral.rs (LLM inference engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (on a fork of candle), with CUDA and Metal kernels` · `MIT` · 🟢 active

> Rust LLM inference engine; beats llama.cpp on Arm CPUs and long-context decode, but trails it on x86 prefill and short-context Q8_0 decode.

| | |
|---|---|
| **Beats** | llama.cpp (C/C++) at commit 2d973636 built with GGML_NATIVE=ON for CPU runs, running GGUF Q4_K_M, Q6_K and Q8_0 files through llama-bench, each point taken at llama.cpp's best measured thread and flash-attention setting |
| **Claimed result** | CPU, GB10 (Arm), mean over context lengths 128 to 8,192/16,384: gemma4-e4b Q4_K prefill 2.75x, decode 1.31x; qwen3-4b Q4_K 1.45x / 1.35x; qwen3-4b Q8_0 1.15x / 1.13x; lfm2.5-230m Q8_0 1.07x / 0.96x; lfm2.5-8b-a1b MoE Q4_K 0.98x / 1.02x. CPU, Xeon Sapphire Rapids, qwen3-4b Q4_K: prefill 0.42x at 128 tokens to 0.86x at 8,192; decode 1.06x at 128 to 1.81x at 16,384; Q8_0 decode 0.84x at 128 and 512, 1.33x at 8,192. GPU, GB10, same GGUF weights: prefill +60.5-69.1%, decode +11.4-17.2% |
| **Workload** | Single-request prefill at prompt lengths and decode of 256 tokens at context depths from 128 to 8,192 (16,384 for qwen3-4b Q4_K), 1 warmup and 2 to 3 measured runs, CPU-only builds; models Qwen3 4B, Gemma 4 E4B, LFM2.5 230M and LFM2.5 8B-A1B. mistral.rs quantizes from BF16 (ISQ) while llama.cpp loads the published GGUF; Q8_0 is the same scheme on both, the 4-bit tiers are close but not identical. A separate October 2026 GPU run on the GB10 uses Qwen3.8-Flash-Next with the same Q4 GGUF shards in both engines. |
| **Metric** | throughput |
| **Hardware** | NVIDIA GB10 (10x Cortex-X925 3.9 GHz + 10x Cortex-A725, 128 GB unified memory); AWS c7i.8xlarge (Xeon Platinum 8488C, 16 cores, AVX-512, AMX) |
| **OS** | Linux 6.17 |
| **Toolchain** | rustc 1.96.1, mistral.rs built with target-cpu=native; llama.cpp 2d973636 built with GGML_NATIVE=ON, GGML_CUDA=OFF, Release |
| **Measured** | 2026-07-04 |
| **Last commit** | 2026-12-03 |
| **Platforms** | x86_64 and aarch64 CPUs, NVIDIA CUDA, Apple Metal |
| **Install** | cargo add mistralrs (crates.io has 0.8.1; the measured 0.9 releases install from the repository or its prebuilt binaries) |
| **Links** | [repository](https://github.com/EricLBuehler/mistral.rs) · [documentation](https://docs.rs/mistralrs) · [benchmark](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md) |

## Verdict

On the Arm GB10 CPU mistral.rs beats llama.cpp for 4B-class models (prefill 1.15x to 2.80x, decode 1.13x to 1.35x on average) and its decode lead grows with context to about 1.8x at 16K. But on an x86 Sapphire Rapids CPU it is slower at prefill at every length (0.42x to 0.86x) and slower at Q8_0 decode until 8K context (0.84x), tiny and MoE models are roughly even, and the report's own headline that decode is at or ahead everywhere is contradicted by its x86 Q8_0 table. A GPU run on the same box (October 2026) shows 60.5-69.1% faster prefill with the same GGUF weights, though with different activation precision.

**Why tier A:** First-party, but the sweep scripts, raw JSONL results and host metadata are in the repository, with rustc 1.96.1, target-cpu=native, the llama.cpp commit and build flags, and both CPUs stated.

## Use it when

- You serve GGUF-class 4B to 8B models on Arm CPUs such as GB10 or Graviton, where both prefill and decode measured faster than llama.cpp.
- Your workload is long-context decode (8K tokens and up), where the decode lead reached 1.3x to 1.8x on both CPUs.

## Skip it when

- You run prompt-heavy work on x86 servers with AMX: llama.cpp's prefill was 1.2x to 2.4x faster on Sapphire Rapids.
- You decode with Q8_0 at short context on x86, where mistral.rs measured 0.84x of llama.cpp.
- Your models are tiny (230M) or MoE, where the two engines were within a few percent.

## How it is fast

On CPU, decode attention streams the KV cache at memory bandwidth with the output accumulators kept in registers, so per-token cost stays near the memory floor as context grows, where llama.cpp's kernel adds per-position overhead. Quantized weights are repacked for aarch64 dot-product kernels in its candle fork, and the engine sizes its thread pool to avoid the GB10's little cores. On GPU it adds paged attention, fused projections and quantized expert kernels.

## What it costs

- A large dependency tree (a candle fork, CUDA and Metal kernels) and long build times compared with linking llama.cpp.
- Releases move fast and the crates.io crate lags the repository.

## Problems with the evidence

- First-party benchmark; no independent comparison found.
- The report's headline says decode is at or ahead of llama.cpp at every measured depth on both architectures, but its own x86 Q8_0 table shows 0.84x at depths 128 and 512 and 0.92x at 2,048.
- The 4-bit comparison is not like for like: mistral.rs quantizes uniformly to q4k from BF16, while GGUF Q4_K_M mixes Q4_K and Q6_K per tensor.
- On the GPU run mistral.rs uses BF16 activations while llama.cpp keeps F32 dense storage, and the llama.cpp side takes the best of four runs per cell, so the 60.5-69.1% prefill lead mixes engine and precision effects.
- x86 results come from one AMX-capable Xeon; the report notes most x86 machines lack AMX and plans a non-AMX comparison.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Decode is at or ahead of llama.cpp at every measured depth on both architectures, and the lead grows with context: 1.81x (x86) and 1.79x (ARM) at 16K depth.
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> GB10 (aarch64), mean speedup across context lengths 128-8192/16384:
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | gemma4-e4b | Q4_K | 2.75x | 1.31x |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | qwen3-4b | Q4_K | 1.45x | 1.35x |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | qwen3-4b | Q8_0 | 1.15x | 1.13x |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | lfm2.5-230m | Q8_0 | 1.07x | 0.96x |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | lfm2.5-8b-a1b (MoE) | Q4_K | 0.98x | 1.02x |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | q4k | 128 | 512 | 2048 | 8192 | 16384 | |---|---|---|---|---|---| | prefill | 0.42x | 0.69x | 0.79x | 0.86x | - | | decode | 1.06x | 1.07x | 1.12x | 1.53x | **1.81x** |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | q8_0 | 128 | 512 | 2048 | 8192 | |---|---|---|---|---| | prefill | 0.79x | 0.66x | 0.72x | 0.81x | | decode | 0.84x | 0.84x | 0.92x | **1.33x** |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> x86 prefill trails llama.cpp's mature AMX path
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> ISQ q4k is uniform while GGUF Q4_K_M mixes Q4_K/Q6_K per tensor
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> so every reported llama.cpp number is its   best configuration at that point
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> | llama.cpp | 2d973636e292ee6f75fadcf08d29cb33511f509f | | rustc | 1.96.1 |
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> Hosts: GB10 (Linux 6.17, 10x Cortex-X925 3.9 GHz + 10x Cortex-A725, 1 NUMA node; full details in `raw/metadata.txt`); AWS c7i.8xlarge (Xeon Platinum 8488C, 16 physical cores, avx512f/avx512_vnni/amx_int8).
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> GGML_NATIVE=ON, mistral.rs with target-cpu=native)
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/report.md)

> date: 2026-07-04T21:33:01Z
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.0/raw/metadata.txt)

> mistral.rs leads the tested llama.cpp controls by **60.5-69.1% in effective prefill and 11.4-17.2% in decode** with the same GGUF weights.
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.5/report.md)

> mistral.rs selects BF16 activations and casts F32 dense weights to BF16; llama.cpp retains F32 dense storage.
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.5/report.md)

> The llama.cpp comparator deliberately takes the **highest recorded median independently for each prompt length and metric** across four controls
>
> — [github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d7…](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/releases/v0.9.5/report.md)

</details>
