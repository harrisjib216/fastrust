# Emu (em: macro that offloads Rust loops to the GPU)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (procedural macro generating OpenCL; the later emu_core targets WebGPU through wgpu)` · `MIT` · 🔴 abandoned

> Abandoned macro that offloads Rust for loops to OpenCL; its 'up to 300x speedup' was never backed by a published benchmark.

| | |
|---|---|
| **Beats** | The same sequential for loop on the CPU; the README also positions it against hand-written single-GPU OpenCL |
| **Claimed result** | 'up to 300x speedup' and 'as fast as single-GPU, single-threaded, idiomatic usage of OpenCL' (em README); no measurements published |
| **Workload** | Not stated; the README example multiplies a 1000-element Vec<f32> by a scalar in a loop marked for offload. |
| **Metric** | speedup (unspecified) |
| **Last commit** | 2021-03-26 |
| **Platforms** | Any OpenCL device (em 0.3); Vulkan, Metal and DirectX through wgpu-rs (emu_core 0.1) |
| **Install** | cargo add em (0.3.0, 2019) or cargo add emu_core (0.1.1, 2020) |
| **Links** | [repository](https://github.com/calebwin/emu) · [documentation](https://docs.rs/em) · [benchmark](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/em/README.md) |

## Verdict

The 'up to 300x speedup' claim has never had a published benchmark: no workload, hardware or baseline timings, and the project's own to-do list still has 'Add benchmarks' unchecked. The macro crate it describes was replaced by a WebGPU rewrite in 2020 and the repository has had no commits since March 2021.

**Why tier D:** A bare marketing bullet in the first-party README with no numbers behind it.

## Use it when

- Studying an early approach to single-source GPU offload in Rust; for real work prefer a maintained crate.

## Skip it when

- Any new project: the crate is unmaintained, pinned to 2019-2020 dependencies, and its performance claim is unmeasured.
- You need a measured GPU speedup: use a maintained stack such as cudarc, wgpu compute or CubeCL and benchmark your own kernel.

## How it is fast

The #[gpu_use] procedural macro looks for loops wrapped in gpu_do!(launch()) and rewrites them into OpenCL kernels, with gpu_do!(load(..)) and gpu_do!(read(..)) moving data to and from the device. Any speedup is the ordinary one from running a data-parallel loop on a GPU; the README's own example loop of 1000 elements is far too small to amortize the transfers.

## What it costs

- Needs an OpenCL runtime (em) or a 2020-era wgpu-rs (emu_core).
- Only simple loop bodies can be translated; everything else stays on the CPU.

## Problems with the evidence

- No benchmark, hardware, data size or CPU baseline has ever been published for the 300x figure.
- The repository README marks benchmarks as a to-do, and the macro-based em crate that makes the claim was superseded by the WebGPU-based emu_core, which makes no speed claim.

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> up to 300x speedup
>
> — [github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd3743…](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/em/README.md)

> as fast as single-GPU, single-threaded, idiomatic usage of OpenCL
>
> — [github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd3743…](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/em/README.md)

> Emu is a framework/compiler for GPU acceleration of Rust, GPU programming. It is a procedural macro that accept pure, safe Rust code as input
>
> — [github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd3743…](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/em/README.md)

> The old version of Emu (which used macros) is [here](https://github.com/calebwin/emu/tree/master/em).
>
> — [github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd3743…](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/README.md)

> - [ ] Add benchmarks`
>
> — [github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd3743…](https://github.com/calebwin/emu/blob/9fe3db33b1e19063e227e753c5c48677cd37439d/README.md)

</details>
