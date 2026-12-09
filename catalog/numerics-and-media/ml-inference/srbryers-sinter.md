# sinter (Rust + Metal 4 LLM inference server for Apple Silicon, against mlx-lm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust + Metal shaders` · `Apache-2.0` · 🟢 active

> Metal 4 megakernel LLM server for Apple Silicon whose base decode beat mlx-lm by 2.2x-5.5x depending on which of its README's mlx-lm figures you take; the 7x-16x headlines add speculative decoding.

| | |
|---|---|
| **Beats** | Apple's mlx-lm (0.32.3.dev26) serving the same 4-bit MLX checkpoint over its OpenAI-compatible HTTP server |
| **Claimed result** | Qwen4-35B-A3B 4-bit on M3 Ultra, decode tok/s: mlx-lm 0.32.3 21.88 vs sinter base 119.59 vs sinter with Adaptive DFlash2 + Lookup 162.32 (7.42x); Structured JSON 271.36 (12.40x). Live demo, 367-token JSON: 96.8 vs 31.2 tok/s decode (3.1x). Qwen3.6-35B-A3B over HTTP: mlx_lm 48.7 tok/s vs sinter base 107.9 vs speculative 204.9 (4.21x) |
| **Workload** | Single-stream greedy decoding (temperature 0) of prose, math, code and JSON prompts on Qwen MoE checkpoints in 4-bit, over HTTP streaming |
| **Metric** | decode tokens per second and GPU memory |
| **Hardware** | Apple M3 Ultra (60-core GPU, 96 GB unified memory) |
| **OS** | macOS (Metal 4) |
| **Toolchain** | sinter 0.30.x release binary; mlx-lm 0.32.3.dev26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Apple Silicon Macs with Metal 4 only |
| **Install** | brew install srbryers/tap/sinter |
| **Links** | [repository](https://github.com/srbryers/sinter) · [benchmark](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md) |

## Verdict

The README's 7.42x-16.55x peaks combine speculative decoding (a draft model plus prompt lookup) with a weak-looking baseline: one mlx-lm figure, 21.88 tok/s, fills every workload row for Qwen4-35B-A3B on an M3 Ultra, while the README's own live demo shows mlx-lm at 31.2 tok/s and its Qwen3.6-35B-A3B table at 48.4-48.7 tok/s on similar models. Without speculation, sinter's base decode was 119.59 tok/s, 5.5x the 21.88 figure but about 2.2x the 48.7 one (derived from page data). A real gain is likely, but its size depends on which mlx-lm number is right, and mlx-lm was not run with speculative decoding.

**Why tier C:** First-party; the HTTP benchmark script is in the repository and the machine and mlx-lm version are stated, but baseline figures differ widely between tables, the headline mixes speculative decoding with plain decoding, and run counts are not given.

## Use it when

- You serve supported Qwen MoE or small dense models locally on an M-series Mac for coding agents
- Memory is tight: it used about 20 GB against mlx-lm's 31.5 GB for the same checkpoint

## Skip it when

- Your model architecture is not on its supported list
- You need Linux, NVIDIA or non-Metal hardware

## How it is fast

Model constants from config.json are compiled into hand-tuned Metal shaders and the transformer layers are fused into a persistent GPU megakernel, cutting kernel launches per token; weights are packed into a 4-bit private layout, and the headline modes add lossless speculative decoding with a DFlash2 draft model, multi-token prediction and prompt lookup.

## What it costs

- Apple Silicon only; model support is hand-written per architecture
- Speculative decoding needs extra draft weights (a 539.9 MB Q8 drafter here)

## Problems with the evidence

- The same 21.88 tok/s mlx-lm figure is used for every workload row, and other tables report mlx-lm at 31.2-48.7 tok/s
- Speculative modes depend on a separate draft model and on how predictable the output is (JSON and code edits benefit most)
- mlx-lm was measured through its HTTP server, cold-first, without its own speculative decoding

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> All numbers below were measured on an **Apple M3 Ultra (60-core GPU, 96 GB unified memory)** against Apple `mlx-lm 0.32.3.dev26` on the identical 4-bit checkpoint
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> | **4-Task Average (`tg128`)** | 21.88 tok/s | **119.59 tok/s** | **127.59 tok/s** | **162.32 tok/s** | **7.42x** | | **Structured JSON** | 21.88 tok/s | 119.59 tok/s | 147.03 tok/s | **271.36 tok/s** | **12.40x** |
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> | **Prose** | 21.88 tok/s | 119.59 tok/s | 121.14 tok/s | **122.02 tok/s** | **5.58x** |
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> 367-token JSON, `temp=0`):** `sinter serve` finishes in **4.40s (96.8 tok/s decode, 20.2 GB GPU RAM)** vs Apple `mlx-lm 0.32.3.dev26` at **12.28s (31.2 tok/s decode, 31.3 GB active / 31.6 GB peak)** — **3.1x faster decode
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> | **Structured JSON** | 48.7 tok/s | 107.9 tok/s | **204.9 tok/s** | **4.21x** | Exact |
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> Qwen3.6-35B-A3B Benchmarks</strong> (live HTTP streaming vs <code>mlx_lm</code>)
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> | **Code Generation / Edit** | 21.88 tok/s | 119.59 tok/s | 109.39 tok/s | **116.47** (**362.1** CodeEdit) | **5.32x–16.55x** |
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> Adaptive DFlash2 uses `RadixArk/Qwen4-35B-A3B-Dflash2` (539.9 MB Q8 drafter)
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/README.md)

> Cold-first OpenAI-compatible HTTP benchmark: sinter vs mlx_lm (or any OpenAI-compatible server).
>
> — [github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d…](https://github.com/srbryers/sinter/blob/a3749f42edd957ff158301d89a92cfbaa8d35bbb/scripts/bench_vs_mlx.py)

</details>
