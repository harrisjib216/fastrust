# Naga (shader translator, SPIR-V to MSL path)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust shader translator behind wgpu; in the gfx-rs team's 2021 Dota 2 test it translated SPIR-V to Metal shading language about 4x faster than SPIRV-Cross.

| | |
|---|---|
| **Beats** | SPIRV-Cross (Khronos C++ shader cross-compiler, as used by MoltenVK and earlier gfx-rs) |
| **Claimed result** | Per shader stage: 4.27ms with SPIRV-Cross vs 1.01ms with Naga (SPIR-V parsing 0.34ms vs 0.45ms, MSL generation 3.94ms vs 0.56ms); total shader module and pipeline creation 7s vs 1.29s; 'roughly 4x faster' |
| **Workload** | Loading Dota 2 through gfx-portability on Metal to the 'Demo Hero' screen and using abilities, about 600 graphics pipelines; CPU time for shader translation and pipeline creation, caches excluded |
| **Metric** | Mean time per shader stage (Tracy statistics); total creation time |
| **Hardware** | MacBook Pro (13-inch, 2016), dual-core Intel CPU at 3.3 GHz |
| **OS** | macOS |
| **Toolchain** | gfx-portability built in release mode from the naga-bench-dota tag |
| **Measured** | 2021-05-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; translates SPIR-V, WGSL and GLSL to SPIR-V, MSL, HLSL, GLSL and WGSL |
| **Install** | cargo add naga (pulled in automatically by wgpu) |
| **Links** | [repository](https://github.com/gfx-rs/wgpu) · [documentation](https://docs.rs/naga) · [benchmark](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html) |

## Verdict

In the gfx-rs team's May 2021 Dota 2 load test on Metal, translating SPIR-V to MSL took 1.01 ms per shader stage with Naga against 4.27 ms with SPIRV-Cross (about 4.2x), and total shader-module and pipeline creation fell from 7 s to 1.29 s. SPIR-V parsing alone was slightly slower in Naga (0.45 vs 0.34 ms); the win is in MSL generation (0.56 vs 3.94 ms). The result is first-party, five years old and from one game run on one laptop, and at the time Naga's MSL had less feature coverage than SPIRV-Cross's.

**Why tier C:** First-party measurement with the machine, build tag and in-game steps described and Tracy profiling, but one run of one workload, no SPIRV-Cross version, and the build no longer exists in its 2021 form.

## Use it when

- You use wgpu or need shader translation without a C++ dependency
- Pipeline creation time at load is CPU-bound by shader translation

## Skip it when

- You need SPIRV-Cross's broader coverage of SPIR-V features and extensions, or its output readability
- Shaders are translated offline and cached, so translation speed does not matter

## How it is fast

Parses each shader once into its own typed IR, does validation and analysis up front so a module can be reused for many pipelines, and writes target code directly from that IR; in the test nearly all of SPIRV-Cross's time went to MSL generation (3.94 ms of 4.27 ms per stage).

## What it costs

- SPIR-V input parsing was slightly slower than SPIRV-Cross's in the same test
- Validates shaders strictly, so some SPIR-V accepted by other tools is rejected

## Problems with the evidence

- First-party, May 2021, one game on one 2016 laptop; SPIRV-Cross version not stated and not re-measured since
- The authors noted Naga's MSL output was then less readable and covered fewer features than SPIRV-Cross
- Pipeline caches were excluded, and the post notes Metal driver caches affect the combined times

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The shader translation library for the needs of [wgpu](https://github.com/gfx-rs/wgpu).
>
> — [github.com/gfx-rs/wgpu/blob/e486cf5385292061a71048096aa90796362cda3…](https://github.com/gfx-rs/wgpu/blob/e486cf5385292061a71048096aa90796362cda32/naga/README.md)

> Testing was done on MacBook Pro (13-inch, 2016), which has a humble dual-core Intel CPU running at 3.3GHz.
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> The point of this short run is to get a bulk of shaders loaded (about 600 graphics pipelines).
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> SPIR-V parsing 0.34ms 0.15ms 0.45ms 0.50ms
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> MSL generation 3.94ms 3.5ms 0.56ms 0.38ms
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> Total per stage 4.27ms 1.01ms
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> The total time spent in shader module or pipeline creation is 7s with Cross path and just 1.29s with Naga.
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> This benchmark shows Naga being roughly 4x faster than SPIRV-Cross in shader translation from SPIR-V to MSL.
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

> The quality and read-ability of generated MSL code in Naga is improving, but it’s still not at the level of SPIRV-Cross results. It also doesn’t have the same feature coverage.
>
> — [gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html](https://gfx-rs.github.io/2021/05/09/dota2-msl-compilation.html)

</details>
