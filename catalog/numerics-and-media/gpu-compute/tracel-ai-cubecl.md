# CubeCL (GPU kernels in Rust: matmul and GEMV)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (proc-macro kernel DSL with a JIT compiler to CUDA, HIP, Metal, SPIR-V/WGSL and LLVM CPU code)` · `MIT OR Apache-2.0` · 🟢 active

> Write GPU kernels once in Rust and JIT them for CUDA, ROCm, Metal, Vulkan, WebGPU and CPU; its matmul and GEMV match cuBLAS and LibTorch on CUDA rather than beat them.

| | |
|---|---|
| **Beats** | NVIDIA's vendor kernels on CUDA: cuBLAS for square matmuls up to 4096^3 and CUTLASS above that (as exposed through Burn's CUDA backend), and LibTorch's CUDA kernels for GEMV and for an aligned matmul on a consumer Blackwell GPU |
| **Claimed result** | Matmul post: 'On CUDA, our Simple algorithm is remarkably fast and stable, nearly always outperforming the cuBLAS/CUTLASS reference' on an RTX 4080, and 'competitive performance against cuBLAS/CUTLASS' on an RTX 3070 Laptop (charts only, no figures in text). Burn 0.21.0, GEMV (1, 1, 4096) x (4096, 4096) on CUDA: column-major CubeCL 174µs vs LibTorch 171µs, row-major 231µs vs 177µs. CubeCL is 0.98x and 0.77x of LibTorch's speed (derived from page data). Consumer-Blackwell matmul after tuning: 2.82ms, with the libtorch kernel 'identical' |
| **Workload** | Square matmuls on tensor-core kernel variants from 512^3 to 8192^3 (matmul post); a single-vector GEMV of shape (1, 1, 4096) x (4096, 4096) in column- and row-major layouts (Burn 0.21); one aligned matmul profiled in Nsight on a consumer Blackwell GPU (profiler post). |
| **Metric** | TFLOPs (matmul charts); kernel time (GEMV, Blackwell matmul) |
| **Hardware** | Matmul charts: NVIDIA RTX 4080 (Windows) and RTX 3070 Laptop for the cuBLAS/CUTLASS comparison, plus Radeon 8060S, RX 7600 and Apple M2 Pro without a reference; GEMV: GPU not stated; Blackwell post: an unnamed consumer Blackwell GPU |
| **OS** | Windows for the RTX 4080; otherwise not stated |
| **Measured** | 2026-05-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | NVIDIA CUDA, AMD HIP/ROCm, Apple Metal, Vulkan and WebGPU through wgpu, and CPU through LLVM |
| **Install** | cargo add cubecl (enable the cuda, hip, wgpu or cpu runtime feature) |
| **Links** | [repository](https://github.com/tracel-ai/cubecl) · [documentation](https://docs.rs/cubecl) · [benchmark](https://burn.dev/blog/release-0.21.0/) |

## Verdict

The quotable numbers show parity, not a lead: on CUDA a column-major (1, 4096) x (4096, 4096) GEMV takes 174µs against LibTorch's 171µs, row-major GEMV is 1.3x slower (231µs vs 177µs), and a tuned consumer-Blackwell matmul ends up at exactly LibTorch's speed because both saturate the tensor cores. The stronger claim, that CubeCL's matmul nearly always outperforms cuBLAS/CUTLASS on an RTX 4080, is shown only in charts from one developer machine.

**Why tier C:** First-party blog posts by the Tracel team. The benchmark code is public (Burn's and CubeCL's bench crates), but the GEMV numbers give no GPU model, driver or CUDA version, and the cuBLAS/CUTLASS matmul comparison is chart-only on the team's developer machines.

## Use it when

- You need one kernel codebase that runs on NVIDIA, AMD, Apple and WebGPU devices at close to vendor-library speed.
- You want custom fused kernels (matmul plus element-wise epilogue) in Rust instead of CUTLASS templates in C++.

## Skip it when

- You only target NVIDIA and need the fastest standard GEMM: cuBLAS, CUTLASS or LibTorch matched or beat it in every GPU result published as text.
- Your GEMV inputs are row-major: LibTorch was 1.3x faster there in Burn 0.21.
- You cannot afford JIT compilation and autotuning on first run (the caches are kept on disk afterwards).

## How it is fast

Kernels are ordinary Rust functions marked #[cube]; comptime parameters specialize them at JIT time and an autotuner benchmarks candidate configurations on first run and caches the winner. The matmul engine composes tile, stage, global and batch levels generically, so it can emit tensor-core (and TMA on newer NVIDIA GPUs) variants with double buffering per device, and fuse element-wise epilogues into the matmul, which precompiled cuBLAS kernels cannot do.

## What it costs

- Kernels are JIT-compiled and autotuned at first use, adding startup latency until the on-disk caches are warm.
- A large dependency tree and a pre-1.0 API that changes between releases (0.11 stable, 0.12 in pre-release; MSRV 1.95).
- Kernels must be written in CubeCL's #[cube] subset of Rust, not arbitrary Rust.

## Problems with the evidence

- All numbers are first-party and come from the Tracel team's own blog posts; no independent comparison was found.
- The cuBLAS/CUTLASS comparison from July 2025 exists only as charts (no numbers in text), on developer machines, with heuristic kernel selection the post calls still evolving; the RTX 4080 runs were on Windows.
- The GEMV numbers do not say which GPU, driver or CUDA version was used.
- The profiler post compares a single aligned matmul shape; the author notes CubeCL's TMA kernel is still faster than libtorch for shapes not aligned to the stage size, which the post gives no numbers for.
- Burn's release posts also report CubeCL's CPU backend beating LibTorch on CPU for max-pool, reductions and top-k; those are CPU results and outside this entry.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Performance is not given up in exchange.
>
> — [github.com/tracel-ai/cubecl/blob/76d5aa7f6d7e55858374ed96b3e5d77093…](https://github.com/tracel-ai/cubecl/blob/76d5aa7f6d7e55858374ed96b3e5d77093c17d7c/README.md)

> July 18, 2025 State-of-the-Art Multiplatform Matrix Multiplication Kernels
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> Smaller shapes (up to 4096 3 ) launch a cuBLAS kernel, while larger ones launch a CUTLASS kernel.
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> The devices used for benchmarking are our team's developer machines.
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> NVIDIA RTX 4080 [Windows] (First: CUDA, second: Vulkan)
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> On CUDA, our Simple algorithm is remarkably fast and stable, nearly always outperforming the cuBLAS/CUTLASS reference.
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> NVIDIA RTX 3070 Laptop (First: CUDA, second: Vulkan)
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> Results are much more stable here, offering competitive performance against cuBLAS/CUTLASS.
>
> — [burn.dev/blog/sota-multiplatform-matmul/](https://burn.dev/blog/sota-multiplatform-matmul/)

> May 7, 2026
>
> — [burn.dev/blog/release-0.21.0/](https://burn.dev/blog/release-0.21.0/)

> on a (4096, 4096) column-major problem we match LibTorch on CUDA and beat it on CPU
>
> — [burn.dev/blog/release-0.21.0/](https://burn.dev/blog/release-0.21.0/)

> Shape: (1, 1, 4096) × (4096, 4096)
>
> — [burn.dev/blog/release-0.21.0/](https://burn.dev/blog/release-0.21.0/)

> Column-major · CUDA CubeCL 174µs LibTorch 171µs
>
> — [burn.dev/blog/release-0.21.0/](https://burn.dev/blog/release-0.21.0/)

> Row-major · CUDA CubeCL 231µs LibTorch 177µs
>
> — [burn.dev/blog/release-0.21.0/](https://burn.dev/blog/release-0.21.0/)

> CubeCL recently released a new version that got our matrix multiplication kernels up to the state of the art on a lot of GPUs, but performance on Blackwell was somewhat behind.
>
> — [burn.dev/blog/when-profilers-mislead-you/](https://burn.dev/blog/when-profilers-mislead-you/)

> 2.82ms! A whopping 30µs faster!
>
> — [burn.dev/blog/when-profilers-mislead-you/](https://burn.dev/blog/when-profilers-mislead-you/)

> Screenshot of Nsight, showing the runtime of the libtorch kernel, which is identical to the CubeCL kernel
>
> — [burn.dev/blog/when-profilers-mislead-you/](https://burn.dev/blog/when-profilers-mislead-you/)

> This explains why libtorch has exactly the same speed.
>
> — [burn.dev/blog/when-profilers-mislead-you/](https://burn.dev/blog/when-profilers-mislead-you/)

> our specialized kernel is still faster for shapes that aren't aligned to the stage size
>
> — [burn.dev/blog/when-profilers-mislead-you/](https://burn.dev/blog/when-profilers-mislead-you/)

</details>
