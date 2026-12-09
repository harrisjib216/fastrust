# krnl (Vulkan compute kernels written in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (kernels compiled to SPIR-V with rust-gpu's spirv-builder through the krnlc tool; host side on vulkano)` · `MIT OR Apache-2.0` · 🟡 stale

> Rust GPGPU kernels on Vulkan; runs saxpy at CUDA's speed on its author's GPU but is not faster than CUDA, except at allocation thanks to a suballocator.

| | |
|---|---|
| **Beats** | CUDA through the cust 0.3 driver-API bindings (Rust-CUDA), and OpenCL through ocl 0.19, on the same GPU |
| **Claimed result** | GTX 1060 Max-Q, krnl vs cuda (cust) vs ocl: saxpy 64,000,000 elements 4.71 ms vs 4.90 ms vs 4.91 ms (cuda 1.04x slower); saxpy 1,000,000 90.76 us vs 81.16 us (cuda 1.12x faster); download 10,000,000 5.67 ms vs 4.03 ms vs 20.15 ms (cuda 1.41x faster, ocl 3.55x slower); upload 64,000,000 25.24 ms vs 24.34 ms vs 57.02 ms (cuda 1.04x faster, ocl 2.26x slower); zero 1,000,000 38.15 us vs 25.28 us (cuda 1.51x faster); alloc 64,000,000 317.56 ns vs 6.31 ms (cuda 19854.77x slower) |
| **Workload** | Criterion benchmarks over f32 buffers of 1M, 10M and 64M elements: allocate an uninitialized device buffer, upload from host, download to host, fill with zeros, and a saxpy kernel, each on krnl (Vulkan), CUDA through cust, and OpenCL through ocl. |
| **Metric** | time |
| **Hardware** | NVIDIA GeForce GTX 1060 with Max-Q Design |
| **Measured** | 2024-03 |
| **Last commit** | 2025-10-20 |
| **Platforms** | Vulkan 1.2 devices on Linux and Windows; macOS and iOS through MoltenVK; host-only fallback without a device |
| **Install** | cargo add krnl (kernels are compiled with the separate krnlc tool into krnl-cache.rs) |
| **Links** | [repository](https://github.com/charles-r-earp/krnl) · [documentation](https://docs.rs/krnl) · [benchmark](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md) |

## Verdict

krnl's own table shows parity with CUDA on kernel work, not a lead: saxpy is within 4% at 10M and 64M elements and CUDA is 1.12x faster at 1M, and CUDA is faster on host-device transfers at most sizes (up to 1.41x on download). The only big win, allocation at about 317 ns against cust's 113 µs to 6.31 ms, measures krnl's suballocating Vulkan allocator against a fresh cuMemAlloc per call. krnl does beat ocl clearly on uploads and downloads.

**Why tier C:** First-party table with the criterion benchmark crate in the repository and the GPU named, but no rustc version, driver, CUDA or Vulkan version, OS or date recorded with the results.

## Use it when

- You want portable compute kernels in Rust on any Vulkan 1.2 GPU (AMD, Intel, NVIDIA, Apple via MoltenVK) at roughly CUDA's speed for memory-bound kernels.
- You would otherwise use OpenCL through ocl: krnl's uploads and downloads were 1.28x to 34.52x faster in the same table.

## Skip it when

- You only target NVIDIA: CUDA was faster or at most 8% slower than krnl on every kernel and transfer measurement.
- You need a maintained crate: the last release is 0.1.1 from May 2024 and the README table is older.
- You allocate rarely; the headline allocation lead disappears if the CUDA side uses a memory pool.

## How it is fast

Kernels written in Rust are compiled ahead of time to SPIR-V by krnlc (built on rust-gpu's spirv-builder) and dispatched through Vulkan compute, so a simple memory-bound kernel such as saxpy runs at the same bandwidth as the CUDA version. Buffers come from vulkano's StandardMemoryAllocator, which suballocates from larger device memory blocks; that is why allocation costs about 317 ns at any size, while the CUDA baseline calls cuMemAlloc through cust for every buffer.

## What it costs

- Kernels need the separate krnlc compiler (on a pinned nightly via spirv-builder) to regenerate krnl-cache.rs when they change.
- Requires a Vulkan driver; no access to CUDA libraries such as cuBLAS or cuDNN.
- Alpha-quality API (0.1.x) with a single maintainer.

## Problems with the evidence

- The allocation comparison is not like for like: krnl suballocates from vulkano's memory allocator, while the CUDA backend calls DeviceBuffer::uninitialized (a driver allocation) for every buffer.
- One laptop GPU from 2017 (GTX 1060 Max-Q); no OS, driver, CUDA or Vulkan versions, and no date beyond the README's last edit in March 2024.
- The CUDA baseline is cust 0.3, the Rust-CUDA driver bindings, not cudarc or CUDA C++.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Safe, portable, high performance compute (GPGPU) kernels.
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> _NVIDIA GeForce GTX 1060 with Max-Q Design_
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | | `krnl` | `cuda` | `ocl` |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`64,000,000`** | `317.56 ns` (✅ **1.00x**) | `6.31 ms` (❌ _19854.77x slower_) | `506.15 ns` (❌ _1.59x slower_) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`64,000,000`** | `25.24 ms` (✅ **1.00x**) | `24.34 ms` (✅ **1.04x faster**) | `57.02 ms` (❌ _2.26x slower_) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`10,000,000`** | `5.67 ms` (✅ **1.00x**) | `4.03 ms` (✅ **1.41x faster**) | `20.15 ms` (❌ _3.55x slower_) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`1,000,000`** | `584.39 us` (✅ **1.00x**) | `447.38 us` (✅ **1.31x faster**) | `20.17 ms` (❌ _34.52x slower_) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`1,000,000`** | `332.66 us` (✅ **1.00x**) | `359.18 us` (✅ **1.08x slower**) | `773.51 us` (❌ _2.33x slower_) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`1,000,000`** | `38.15 us` (✅ **1.00x**) | `25.28 us` (✅ **1.51x faster**) | `34.12 us` (✅ **1.12x faster**) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`1,000,000`** | `90.76 us` (✅ **1.00x**) | `81.16 us` (✅ **1.12x faster**) | `88.94 us` (✅ **1.02x faster**) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> | **`64,000,000`** | `4.71 ms` (✅ **1.00x**) | `4.90 ms` (✅ **1.04x slower**) | `4.91 ms` (✅ **1.04x slower**) |
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/README.md)

> cust = { version = "0.3.2", optional = true }
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/benches/compute-benches/Cargo.toml)

> ocl = { version = "0.19.4", optional = true }
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/benches/compute-benches/Cargo.toml)

> let x_device = unsafe { DeviceBuffer::<f32>::uninitialized(len)? };
>
> — [github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879…](https://github.com/charles-r-earp/krnl/blob/62fc8c49d981981fe0a1643598dd879d2edcd59c/benches/compute-benches/src/cuda_backend.rs)

</details>
