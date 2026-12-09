# std::offload (GPU offload built into rustc through LLVM Offload)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust (rustc frontend) with LLVM's NVPTX/AMDGPU back ends and the LLVM Offload runtime` · 🟢 active

> Experimental rustc support for offloading ordinary Rust functions to NVIDIA and AMD GPUs; near hand-written CUDA/HIP on most RAJAPerf kernels, up to 46% slower on small ones.

| | |
|---|---|
| **Beats** | RAJAPerf's hand-written CUDA C++ (Base_CUDA) on an NVIDIA H100 and HIP C++ (Base_HIP) on an AMD MI250X, plus the same kernels through RAJA's CUDA and HIP back ends |
| **Claimed result** | Abstract: 'zero-overhead' and 'a solid kernel performance against native, hand-optimized CUDA and HIP C++ baselines'. H100, whole-benchmark runtime vs Base_CUDA: between 11% faster and 46% slower, with FIR and LTIMES 44% and 46% slower. MI250X vs HIP: between 32% faster and 43% slower. H100 transfers: Rust 46 ms vs RAJA 16 ms. Average registers per kernel: 33 for Rust vs 28 for RAJA-CUDA |
| **Workload** | 13 kernels ported from LLNL's RAJAPerf suite (FIR, LTIMES, ENERGY, PRESSURE, VOL3D, DEL_DOT_VEC_2D, MATVEC_3D_STENCIL and others), each launched 50 to 700 times per benchmark; kernel time, total runtime, transfer volume and register use compared with RAJAPerf's Base_CUDA, Base_HIP and RAJA variants. |
| **Metric** | kernel time and whole-benchmark runtime |
| **Hardware** | NVIDIA H100, AMD MI250X, NVIDIA RTX A2000 (fast-math study), NVIDIA RTX 2070 (register counts) |
| **Toolchain** | An extended rustc based on LLVM 23.1.0-rc1; rustc commit and flags not stated |
| **Measured** | 2026-08 |
| **Platforms** | NVIDIA (NVPTX) and AMD (AMDGPU) GPUs from an x86_64 Linux host; nightly only |
| **Install** | Nightly only: rustup +nightly component add offload on x86_64 Linux for part of it; the full feature set still needs rustc built from source with --enable-llvm-offload |
| **Links** | [documentation](https://rustc-dev-guide.rust-lang.org/offload/installation.html) · [benchmark](https://arxiv.org/html/2608.13759v1) |

## Verdict

The paper's own numbers support 'competitive' but not 'zero-overhead': kernel times match RAJA on most of the 13 ported RAJAPerf kernels, but whole-benchmark runtime ranges from 11% faster to 46% slower than hand-written CUDA on an H100 and from 32% faster to 43% slower on an MI250X, and host-device transfers took 46 ms against RAJA's 16 ms while moving less data.

**Why tier C:** Written by the feature's developers; the GPUs and the LLVM version are stated, but per-kernel results are in figures only and the paper names no rustc commit or public benchmark port, and the compiler used is an extended build rather than a released nightly.

## Use it when

- You want GPU kernels for NVIDIA and AMD from one Rust codebase without a separate DSL or unsafe raw pointers, and can live on nightly.
- Your kernels are large enough that per-kernel code generation differences don't dominate; the paper found kernel times similar to RAJA except on its two smallest loops.

## Skip it when

- You need stable Rust or a released toolchain: the paper's results come from an extended compiler and the dev guide says full use still requires building rustc from source.
- Your workload is transfer-bound: transfers took about 3x as long as RAJA's on the H100.
- You rely on fast-math: Rust only offers experimental algebraic floating-point operations, without the no-NaN and no-infinity assumptions.

## How it is fast

rustc compiles marked functions twice, once for the host and once for an NVPTX or AMDGPU target, and lowers kernel launches and data movement to LLVM's Offload runtime. Because Rust references carry noalias and ownership information, immutable references are copied only to the device and mutable ones both ways, and compiler passes (automatic data prefetching and loop-invariant code motion) hoist transfers out of launch loops, so data can move once per benchmark rather than once per launch.

## What it costs

- Nightly-only and incomplete; requires an LLVM build with Offload, and a cargo wrapper drives the two-pass compilation.
- No access to vendor libraries such as cuBLAS or rocBLAS from the offloaded code.

## Problems with the evidence

- First-party evaluation by the authors of the rustc integration; no independent benchmark found.
- Per-kernel and per-benchmark numbers appear only in figures; the text gives ranges and the two worst cases.
- The naive interface that copies data on every launch was over 400 times slower than the optimized one on the MI250X, so results depend on using the explicit or compiler-optimized data-movement interfaces.
- Only 13 RAJAPerf kernels were ported, all small HPC loops; no matmul or library-backed workloads.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> This paper presents a zero-overhead, multi-vendor GPU compilation framework built natively into the Rust compiler (rustc) and LLVM backends.
>
> — [arxiv.org/abs/2608.13759v1](https://arxiv.org/abs/2608.13759v1)

> achieving a solid kernel performance against native, hand-optimized CUDA and HIP C++ baselines
>
> — [arxiv.org/abs/2608.13759v1](https://arxiv.org/abs/2608.13759v1)

> [v1] Thu, 13 Aug 2026
>
> — [arxiv.org/abs/2608.13759v1](https://arxiv.org/abs/2608.13759v1)

> We ran the benchmarks on three different servers, using an AMD MI250X GPU, NVIDIA H100 GPU, and an NVIDIA RTX A2000 GPU. Our extended Rust compiler is based on LLVM 23.1.0-rc1.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> Rust kernels perform similarly to RAJA kernels except in the FIR and LTIMES benchmarks, where Rust shows slower kernel times.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> As per RAJAPerf default, each benchmark kernel is launched in a loop, between 50 and 700 times
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> Rust is between 32% faster and 43% slower when measuring the whole runtime and not individual kernel timings.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> Rust is between 11% faster and 46% slower than the base CUDA implementation.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> The biggest differences in favour of BaseCuda can be seen on the FIR and LTIMES benchmark, where Rust is 44% and 46% slower, respectively.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> Rust moves less data overall, but this does not translate into lower transfer time: its transfers take 46 ms compared to 16 ms for RAJA.
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> the average register usage of Rust is 33, while the RAJA-CUDA solution averages 28 across the 13 implemented RAJAPerf kernels
>
> — [arxiv.org/html/2608.13759v1](https://arxiv.org/html/2608.13759v1)

> std::offload is partly available in nightly builds for users. For now, everyone however still needs to build rustc from source to use all features of it.
>
> — [rustc-dev-guide.rust-lang.org/offload/installation.html](https://rustc-dev-guide.rust-lang.org/offload/installation.html)

> rustup +nightly component add offload
>
> — [rustc-dev-guide.rust-lang.org/offload/installation.html](https://rustc-dev-guide.rust-lang.org/offload/installation.html)

</details>
