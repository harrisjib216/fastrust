# wavo (local speech-to-text on GPU and Apple Neural Engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust local transcription engine; ran Parakeet v3 at 200x real time on an M5's Neural Engine vs FluidAudio's 175x, and 160x on GPU vs transcribe.cpp's 107x.

| | |
|---|---|
| **Beats** | sherpa-onnx 2.0.1 (ONNX Runtime, the common local Parakeet runtime), plus transcribe.cpp, parakeet.cpp, parakeet-mlx and FluidAudio running the same Parakeet v3 model |
| **Claimed result** | Parakeet v3, one hour of audio: wavo ANE 200× real time vs FluidAudio 175×; wavo GPU 160× vs transcribe.cpp 107×, parakeet.cpp 90×, parakeet-mlx 61×; sherpa-onnx (CPU) 39×. 5 s phrase including load: 0.12s vs 0.13s (FluidAudio), 0.12s (transcribe.cpp), 0.83s (sherpa-onnx) |
| **Workload** | Transcribing a 5 s clip as a whole process (load, transcribe, exit; median of 5) and an hour-long recording cut at pauses into 2-15 s pieces (median of 3 rounds), Parakeet v3 English |
| **Metric** | wall time, multiple of real time, and energy (J) from macmon |
| **Hardware** | MacBook Pro, Apple M5, 32 GB |
| **OS** | macOS 27 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS (Metal GPU and Neural Engine), Linux and Windows (Vulkan), CPU fallback |
| **Install** | cargo install wavo (or the install script from the README) |
| **Links** | [repository](https://github.com/vladkens/wavo) · [documentation](https://docs.rs/wavo) · [benchmark](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md) |

## Verdict

On an Apple M5 MacBook Pro with the same Parakeet v3 model and audio, wavo 0.4.0 transcribed an hour of English at 200x real time on the Neural Engine against FluidAudio's 175x there, and at 160x on the GPU against transcribe.cpp's 107x, parakeet.cpp's 90x and parakeet-mlx's 61x; sherpa-onnx on the CPU managed 39x. For short clips it ties the fastest (0.12 s vs 0.12-0.13 s). The win over the nearest same-hardware rival is modest (1.14x on the ANE, where FluidAudio used less energy: 164 J vs 225 J), and the comparison against sherpa-onnx is GPU/ANE against CPU.

**Why tier C:** First-party, but each engine's version, the machine, OS, quantization, run counts and a rerun script with raw results are published; no rustc version, and wavo has moved from 0.4.0 to 0.8.0 since.

## Use it when

- You transcribe locally on Apple Silicon or a Vulkan GPU and want a single Rust binary or library
- You want Parakeet or GigaAM speed without ONNX Runtime or a C++ toolchain

## Skip it when

- Energy per hour matters most on a Mac: FluidAudio used less energy on the Neural Engine
- You run CPU-only servers: the comparison there is not like-for-like

## How it is fast

Runs the encoder on Metal or Vulkan GPU kernels or on Apple's Neural Engine with 8-bit Q8_0 weights, and feeds long recordings as pause-split 2-15 s chunks through one loaded model.

## What it costs

- GPU or Neural Engine needed for the headline speeds

## Problems with the evidence

- First-party; measured with wavo 0.4.0 on one Mac
- The sherpa-onnx row runs on the CPU, so its gap is mostly hardware
- Weights differ in format across engines (Q8_0, int8, bf16)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | wavo 0.4.0 | ANE | 0.12s | 200× | 225J | | FluidAudio 0.17.7 | ANE | 0.13s | 175× | 164J | | wavo 0.4.0 | GPU | 0.14s | 160× | 377J | | transcribe.cpp 0.4.1 | GPU | 0.12s | 107× | 565J | | parakeet.cpp 0.6.1 | GPU | 0.77s | 90× | 472J | | parakeet-mlx 0.7.0 | GPU | 0.63s | 61× | 393J | | sherpa-onnx 2.0.1 | CPU | 0.83s | 39× | 1474J |
>
> — [github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d379655…](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md)

> Every engine runs the same model on the same audio, one at a time, on one machine.
>
> — [github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d379655…](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md)

> The time is the median of 5 runs, with the model file already in the disk cache.
>
> — [github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d379655…](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md)

> Engines store weights differently: wavo and transcribe.cpp in 8-bit Q8_0, FluidAudio and sherpa-onnx in int8, parakeet-mlx in bf16.
>
> — [github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d379655…](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md)

> Measured on a MacBook Pro with an Apple M5 and 32GB, macOS 27.
>
> — [github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d379655…](https://github.com/vladkens/wavo/blob/9d79f4f95e55d4e9c9473f730caf50d37965565e/docs/benchmarks.md)

</details>
