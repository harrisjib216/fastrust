# burn-flex (Burn's CPU backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Burn's from-scratch CPU backend that replaced burn-ndarray; 2-4x faster on convolutions and large matmul in the team's own run, level on f32 elementwise ops.

| | |
|---|---|
| **Beats** | burn-ndarray, Burn's previous CPU backend built on the ndarray crate (deprecated in 0.22 and since removed) |
| **Claimed result** | Apple M3 Max, divan medians, Flex vs NdArray: f32 add (1M) 83.9 us vs 115 us (1.4x), f32 mul (1M) 115 us vs 115 us; int_mul (4K) 366 ns vs 1.95 us (5.3x); square f32 matmul 64x64 6.06 us vs 18.9 us (3.1x), 256x256 166 us vs 138 us (0.83x), 1024x1024 2.69 ms vs 5.83 ms (2.2x); i32 matmul 512x512 18.3 ms vs 119 ms (6.5x); 3x3 conv2d 3.65 ms vs 9.46 ms (2.6x); ResNet layer4 2.71 ms vs 10.3 ms (3.8x); conv transpose 2D 1x256x28x28 2.49 ms vs 209 ms (84x). Real FFT against realfft: n=1024 2.64 us vs 991 ns (2.7x slower). |
| **Workload** | Per-operation divan benchmarks on tensors through Burn's backend API: elementwise binary ops on 4K to 1M elements, square, batched and integer matmul, conv1d/conv2d/conv-transpose layers with ResNet and DCGAN shapes, pooling, attention, reductions and slicing; real FFT against realfft for sizes 256 to 65,536. |
| **Metric** | median time per operation (divan); peak allocation |
| **Hardware** | Apple M3 Max |
| **OS** | macOS |
| **Toolchain** | Default features (std, simd, rayon); rustc version not stated |
| **Measured** | 2026-04-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target including no_std, WASM and embedded; SIMD through macerator; optional Apple AMX feature |
| **Install** | burn = { version = "0.22", features = ["flex"] } |
| **Links** | [repository](https://github.com/tracel-ai/burn) · [documentation](https://docs.rs/burn-flex) · [benchmark](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md) |

## Verdict

In the Burn team's April 2026 divan run on an Apple M3 Max, Flex beat burn-ndarray clearly on convolutions (2.6x on a 3x3 layer, up to 84x on transposed convolution, where ndarray used a direct scatter), on large and batched matmul (2.2x at 1024x1024) and on integer kernels. Contiguous f32 elementwise ops were roughly level (1M-element mul 115 us on both), 256x256 matmul was 17% slower, and the integer speedups compare Flex's i32 against ndarray's i64. Its new real FFT was 2.2x to 3.3x slower than realfft.

**Why tier C:** First-party; the divan benchmarks are in the repository and the machine is stated, but no rustc version or build flags are given and the comparison is with the framework's own previous backend.

## Use it when

- Running Burn models on CPU, especially convolutional or transposed-convolution layers and larger matmuls
- You need f16/bf16, more than six dimensions, or no_std/WASM targets that burn-ndarray did not support

## Skip it when

- FFT-heavy work: Flex's rfft is 2-3x slower than realfft/rustfft in the same report
- Mid-size f32 matmul around 128 to 256 square, where burn-ndarray was level or faster in this run

## How it is fast

Tensors are an Arc of untyped bytes plus a signed-stride layout, so slices, expands, flips and unfolds become zero-copy views and an op can reuse its input buffer when the Arc is unique. Matmul and convolutions go to the gemm crate (im2col and col2im for convolutions) instead of ndarray's matrixmultiply path and direct loops, attention fuses scale, mask and softmax, and integer tensors stay i32 instead of ndarray's i64.

## What it costs

- A new backend with its own kernels, so numerical results can differ slightly from burn-ndarray's
- Some paths allocate more than NdArray did, for example several DCGAN transposed-convolution layers in the same table

## Problems with the evidence

- The comparison is with Burn's own previous backend, written by the team that built the replacement; there is no comparison with PyTorch or other frameworks
- Integer results compare i32 (Flex) with i64 (NdArray), so half the memory traffic accounts for part of the speedup
- The 'up to 166,000x' structural figures in COMPARISON.md come from ops that burn-ndarray materialized and Flex turns into views; they say nothing about compute speed
- The current BENCHMARKS.md has no NdArray column: the head-to-head survives only on the release/0.22 branch, and the November 2026 rerun goes through device dispatch that adds about 100 ns per op

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks run on Apple M3 Max, comparing burn-flex against burn-ndarray. Default features enabled (`std`, `simd`, `rayon`); `gemm` is a required dependency.
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> **Date**: 2026-04-06
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> - **Speedup** = NdArray median / Flex median
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | add         | 1M   | 83.9 us | 115 us  | **1.4x** | 4.19 MB  | 4.19 MB     |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | mul         | 1M   | 115 us  | 115 us  | ~1x      | 4.19 MB  | 4.19 MB     |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> ## Binary Operations (i64)
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | int_mul        | 4K   | 366 ns  | 1.95 us | **5.3x** | 16.4 KB  | 32.8 KB     |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 64x64     | 6.06 us | 18.9 us | **3.1x** | 33.6 KB  | 49.3 KB     |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 256x256   | 166 us  | 138 us  | 0.83x    | 524 KB   | 786 KB      |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 1024x1024 | 2.69 ms | 5.83 ms | **2.2x** | 8.39 MB  | 12.6 MB     |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 512x512 | 18.3 ms | 119 ms  | **6.5x** |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> ### Kernel Size Comparison (4x64x56x56, 64 to 128 channels)
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 3x3    | 3.65 ms | 9.46 ms | **2.6x** |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | layer4 | 1x512x7x7   | 512 to 512     | 2.71 ms | 10.3 ms | **3.8x** |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | 1x256x28x28    | 56x56  | 2.49 ms | 209 ms  | **84x** |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> Compared against `realfft` v3 (backed by `rustfft` v6), the gold-standard pure-Rust FFT library.
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> | n=1024  | 2.64 us       | 991 ns           | 2.7x  |
>
> — [github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2…](https://github.com/tracel-ai/burn/blob/907ab111a02c2dea47bc41633754f095c6b2220e/crates/burn-flex/BENCHMARKS.md)

> burn-ndarray now uses macerator SIMD for f32 elementwise ops
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/README.md)

> | Binary ops (i32)  | **1.8-5.3x** | Flex uses i32, NdArray uses i64         |
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/README.md)

> | Conv transpose    | **9.2-84x**  | gemm + col2im vs direct scatter         |
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/README.md)

> - **Structural improvements** (up to 166,000x): Operations that burn-ndarray eagerly materializes   (unfold, expand, slice, dequantize) are represented as zero-copy views or direct lookups in   burn-flex, avoiding the work entirely.
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/COMPARISON.md)

> `burn-ndarray` was removed after the 0.22 release
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/BENCHMARKS.md)

> go through `burn-tensor`'s device dispatch, which adds roughly 100 ns per op.
>
> — [github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a20…](https://github.com/tracel-ai/burn/blob/d5959244324c04b5b98f738fa7eed47e1a202c93/crates/burn-flex/BENCHMARKS.md)

</details>
