# GPU compute and graphics APIs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** CUDA C++ or cuBLAS through bindings (cudarc) for NVIDIA compute; wgpu for portable compute and graphics.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Naga (shader translator, SPIR-V to MSL path)**](gfx-rs-wgpu-naga.md) | Pure-Rust shader translator behind wgpu; in the gfx-rs team's 2021 Dota 2 test it translated SPIR-V to Metal shading language about 4x faster than SPIRV-Cross. | C | ✅ Holds up |
| [**cuda-oxide (Rust-to-PTX compiler backend)**](nvlabs-cuda-oxide.md) | NVIDIA's rustc backend for writing CUDA kernels in Rust; an independent study puts it at parity to 41% slower than hand-written CUDA C++, never faster. | B | 🟡 Holds up in part |
| [**CubeCL (GPU kernels in Rust: matmul and GEMV)**](tracel-ai-cubecl.md) | Write GPU kernels once in Rust and JIT them for CUDA, ROCm, Metal, Vulkan, WebGPU and CPU; its matmul and GEMV match cuBLAS and LibTorch on CUDA rather than beat them. | C | 🟡 Holds up in part |
| [**krnl (Vulkan compute kernels written in Rust)**](charles-r-earp-krnl.md) | Rust GPGPU kernels on Vulkan; runs saxpy at CUDA's speed on its author's GPU but is not faster than CUDA, except at allocation thanks to a suballocator. | C | 🟡 Holds up in part |
| [**std::offload (GPU offload built into rustc through LLVM Offload)**](rustc-offload.md) | Experimental rustc support for offloading ordinary Rust functions to NVIDIA and AMD GPUs; near hand-written CUDA/HIP on most RAJAPerf kernels, up to 46% slower on small ones. | C | 🟡 Holds up in part |
| [**Blade (blade-graphics GPU abstraction)**](kvark-blade.md) | A lean Vulkan/Metal/GLES abstraction from a former wgpu lead; about as fast as wgpu in its own draw-call-heavy bunnymark, and well behind wgpu-hal. | D | 🟡 Holds up in part |
| [**gfx-portability (Vulkan Portability on Metal through gfx-hal)**](gfx-rs-portability.md) | A 2018 Rust prototype of Vulkan on Metal that ran Dota 2 up to about 1.18x faster than that year's MoltenVK on one laptop and within a few percent elsewhere; unmaintained. | C | ❌ Doesn't hold up |
| [**Emu (em: macro that offloads Rust loops to the GPU)**](calebwin-emu.md) | Abandoned macro that offloads Rust for loops to OpenCL; its 'up to 300x speedup' was never backed by a published benchmark. | D | ❌ Doesn't hold up |
