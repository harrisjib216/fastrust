# gfx-portability (Vulkan Portability on Metal through gfx-hal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> A 2018 Rust prototype of Vulkan on Metal that ran Dota 2 up to about 1.18x faster than that year's MoltenVK on one laptop and within a few percent elsewhere; unmaintained.

| | |
|---|---|
| **Beats** | MoltenVK as shipped with Dota 2 in August 2018 (Vulkan on Metal), plus Dota 2's own OpenGL renderer; MoltenVK again for Dolphin in March 2019 |
| **Claimed result** | Dota 2 demo, frames per second, gfx-portability Deferred / Immediate vs MoltenVK vs OpenGL: platform A (dual-core Intel, Iris 550) low 47.9 / 41.5 vs 40.5 vs 45.0, high 41.3 / 33.9 vs 35.9 vs 34.9; platform B (quad-core, Radeon Pro 460) low 74.5 / 58.1 vs 71.7 vs 77.0, high 59.2 / 51.1 vs 61.4 vs 49.0; platform C (quad-core, GT 750M) low 66.0 / 54.3 vs 64.0 vs 56.7, high 43.1 / 40.6 vs 42.1 vs 37.6. Blog summary: surpassing MoltenVK by 16% on the dual-core and by 3% on quad-cores. Deferred vs MoltenVK ranges from about 0.96x to 1.18x (derived from page data). Dolphin (Metroid Prime 2, 20 s), average frame time in ms, gfx Deferred+MT vs MoltenVK+MT: 14.827277 vs 15.492961 (Intel), 14.479047 vs 18.41038 (AMD); blog: frame times decreased by 4% on Intel and 22% on AMD. |
| **Workload** | Dota 2 on macOS replaying the Phoronix demo dota2-pts-1971360796.dem from tick 40000 to 50000 at autoconfig_level 1 (low) and 3 (high), with gfx-portability substituted for the MoltenVK library bundled with the game, against Dota 2's OpenGL renderer; and Dolphin running Metroid Prime 2 at 4x internal resolution for 20 seconds of logged frame times. |
| **Metric** | frames per second (higher is better) and frame-time variability; average frame time in ms for Dolphin |
| **Hardware** | MacBook Pro 2016 with 3.3 GHz dual-core Core i7 and Intel Iris Graphics 550; MacBook Pro 2016 with 2.9 GHz quad-core Core i7 and AMD Radeon Pro 460; MacBook Pro 2013 with 2.6 GHz quad-core Core i7 and NVIDIA GeForce GT 750M |
| **OS** | macOS 10.14 beta (platforms A and B) and macOS 10.13.6 (platform C) |
| **Toolchain** | gfx-portability release build (make version-release); rustc version not stated |
| **Measured** | 2018-08-10 |
| **Last commit** | 2023-02-12 |
| **Platforms** | macOS and iOS (Metal), Windows and UWP (DX12); built as a C library or a Vulkan ICD |
| **Install** | Build from source (cargo build --manifest-path libportability/Cargo.toml --features metal) and point the application's libvulkan at libportability; never published to crates.io |
| **Links** | [repository](https://github.com/gfx-rs/portability) · [benchmark](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html) |

## Verdict

In the 2018 Dota 2 runs only the 'Deferred' mode beat MoltenVK, by about 1.18x and 1.15x on a dual-core Intel laptop and 1.02x to 1.04x on two quad-core machines (derived from page data), and it lost on one of the six cells (59.2 vs 61.4 fps); the 'Immediate' mode the authors called superior was 0.81x to 0.85x of MoltenVK on low settings on the quad cores, and plain OpenGL beat every Vulkan path on several cells. The 2019 Dolphin run is better (frame times 4% and 22% lower). But it was a prototype, gfx-hal went into maintenance mode in 2021 when wgpu moved to wgpu-hal, and the repository's last commit is a 2023 dependency bump, so there is nothing to choose over today's MoltenVK.

**Why tier C:** First-party blog posts with the Mac models, GPUs and macOS versions listed and the Dota 2 benchmark commands in the repository's Makefile, but the workloads are a proprietary game and an emulator, the runs used a macOS beta, and no variance across runs or toolchain is given.

## Use it when

- Studying how a Vulkan-on-Metal translation layer can be structured in Rust, or comparing immediate and deferred command recording

## Skip it when

- Shipping a Vulkan application on macOS or iOS: use MoltenVK (or another maintained layer); this prototype has had no functional work since gfx-hal was retired
- Writing new Rust graphics code: target wgpu (or wgpu-hal) instead of a Vulkan translation layer

## How it is fast

It implements the Vulkan C API on top of gfx-hal's Metal backend. In 'Deferred' mode it records Vulkan commands into its own buffer and encodes them into Metal command buffers at submit time, which lets the Metal driver start on earlier buffers while later ones are still being encoded; the authors also reworked state caching, resource lifetimes and lock contention for the Dota 2 runs.

## What it costs

- Prototype coverage of the Vulkan API at the time; Dota 2 needed missing features such as compressed textures added before it would start
- Deferred recording adds latency at submit time; Immediate recording has less CPU overhead but only pays off when applications submit more than once per frame

## Problems with the evidence

- The 2018 numbers compare against the MoltenVK release bundled with Dota 2 in 2018; MoltenVK has had years of development since, and the authors themselves said it had not been optimized as much
- Six cells per mode on one game demo; the 'Immediate' mode the authors preferred lost to MoltenVK on low settings on both quad-core machines, and OpenGL beat both Vulkan paths in several cells
- MoltenVK showed a warm-up effect of up to 5% between runs; there is no run-to-run variance for the fps averages
- Two of the three Macs ran a macOS 10.14 beta
- The Dolphin post calls its own results something to take 'with a grain of salt'
- First-party measurements by the gfx-rs developers

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> In the end, our portability implementation was able to compete toe-to-toe with the official alternative (MoltenVK shipped as Dota2 DLC), surpassing it by 16% on a dual-core system with integrated GPU, and by 3% on quad-core systems with dedicated GPUs.
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> platform A (Intel, dual-core) fps/variability on low settings 41.5 / 4.4 47.9 / 4.6 40.5 / 6.3 45.0 / 5.2 fps/variability on high settings 33.9 / 3.5 41.3 / 4.0 35.9 / 5.3 34.9 / 6.6 platform B (AMD, quad core) fps/variability on low settings 58.1 / 11.4 74.5 / 11.2 71.7 / 12.6 77.0 / 12.7 fps/variability on high settings 51.1 / 9.3 59.2 / 7.4 61.4 / 10.0 49.0 / 5.8 platform C (NV, quad core) fps/…
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> Test/Library gfx/immediate gfx/deferred MoltenVK OpenGL
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> That’s why we consider it to be the superior mode, and that was the focus of our optimization efforts.
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> The rows “fps/variability” metric is from the Source2Bench.csv produced by timing the dota2-pts-1971360796.dem demo in the range 40000 .. 50000. The “low” settings refers to adding -autoconfig_level 1 to the command line, while the “high” settings is when we passed -autoconfig_level 3 instead.
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> Model MacBook Pro 2016 MacBook Pro 2016 MacBook Pro 2013 CPU 3.3 GHz Intel Core i7 2.9 GHz Intel Core i7 2.6 GHz Intel Core i7 number of cores 2 4 4 GPU Intel Iris Graphics 550 AMD Radeon Pro 460 NVIDIA GeForce GT 750M OS macOS 10.14 beta macOS 10.14 beta macOS 10.13.6
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> MoltenVK does a good job translating Vulkan to Metal. Interestingly, though, it can be slower than OpenGL on low settings.
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> Strangely, MoltenVK exhibits some sort of “warm-up” behavior, where the second run can be up to 5% faster than the first one (we do include this in the comparison).
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> To be fair, we don’t think MoltenVK has put as much effort into optimizing the code to date as we have.
>
> — [gfx-rs.github.io/2018/08/10/dota2-macos-performance.html](https://gfx-rs.github.io/2018/08/10/dota2-macos-performance.html)

> Test/Library gfx/immediate/-MT gfx/immediate/+MT gfx/deferred/+MT MoltenVK/-MT MoltenVK/+MT platform A (Intel, dual-core) frame time average 14.933781 15.989498 14.827277 15.731309 15.492961
>
> — [gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html](https://gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html)

> platform B (AMD, quad core) frame time average 14.572058 14.32026 14.479047 18.306593 18.41038
>
> — [gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html](https://gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html)

> The average frame times decreased by 4% on Intel machines, and significantly decreased by 22% on AMD machines.
>
> — [gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html](https://gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html)

> run the game Metroid Prime 2 (US), load into Sanctuary Fortress, wait for the animation to finish, and finally record 20 seconds of frame times
>
> — [gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html](https://gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html)

> Finally, a usual disclaimer that we are not benchmarking specialists, and the results here might be taken with a grain of salt.
>
> — [gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html](https://gfx-rs.github.io/2019/03/22/dolphin-macos-performance.html)

> This is a prototype library implementing [Vulkan Portability Initiative](https://www.khronos.org/blog/khronos-announces-the-vulkan-portability-initiative) using [gfx-hal]
>
> — [github.com/gfx-rs/portability/blob/6d55421ea798f23ae84ceb98e45e3f0b…](https://github.com/gfx-rs/portability/blob/6d55421ea798f23ae84ceb98e45e3f0b58d79900/README.md)

> dota-bench-orig: $(DOTA_EXE)
>
> — [github.com/gfx-rs/portability/blob/6d55421ea798f23ae84ceb98e45e3f0b…](https://github.com/gfx-rs/portability/blob/6d55421ea798f23ae84ceb98e45e3f0b58d79900/Makefile)

> As of the v0.9 release, gfx-hal is now in maintenance mode. gfx-hal development was mainly driven by [wgpu](https://github.com/gfx-rs/wgpu), which has now switched to its own GPU abstraction called [wgpu-hal]
>
> — [github.com/gfx-rs/gfx/blob/bc77309afdb0829605982370a3e17382c5968071…](https://github.com/gfx-rs/gfx/blob/bc77309afdb0829605982370a3e17382c5968071/README.md)

</details>
