# tlottie (Lottie animation renderer, Rust, SIMD)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Dependency-light Lottie renderer with SIMD rasterization; 23%-70% lower frame time than Telegram's rlottie across four platforms and below ThorVG on almost every sticker pack at small sizes.

| | |
|---|---|
| **Beats** | rlottie (Telegram's 2019 fork, the renderer Telegram ships for animated stickers) and ThorVG |
| **Claimed result** | Frame time vs rlottie2019: Samsung Fold7 -64.7% at 64px, -55.8% at 320px, -52.0% at 720px; Samsung F15 -62.7% / -42.0% / -23.0%; macOS arm -61.5% / -47.6% / -27.3%; Linux x86 -70.0% / -50.2% / -36.4%. Linux 64px example (ABCEmoji pack), mean ms tlottie 0.034, rlottie 0.164, rlottie_2019 0.093, thorvg 0.043. |
| **Workload** | Rendering every frame of 17k+ Telegram animated stickers (TGS/Lottie) at 64, 320 and 720 px, grouped by sticker pack, with an accuracy check against reference renders |
| **Metric** | mean frame render time (ms) per pack, relative change vs rlottie 2019 |
| **Hardware** | AMD Ryzen Threadripper PRO 9995WX 96-Cores (Linux); Samsung Galaxy Z Fold7 and Galaxy F15; an Apple-silicon Mac |
| **OS** | Linux 6.17.0-40-generic; Android; macOS |
| **Toolchain** | tools/benchmark.py --sizes 64,320,720 --frames 0 --reps 3 --jobs 96 |
| **Last commit** | 2026-12-04 |
| **Platforms** | ARM NEON, x86_64 SSE2/AVX2/AVX-512, WASM; C API static library |
| **Install** | cargo rustc --release --features c-api --lib --crate-type staticlib (C header in include/tlottie.h); as a Rust dependency via git (not published on crates.io) |
| **Links** | [repository](https://github.com/dkaraush/tlottie) · [documentation](https://github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81acc57e1/README.md) · [benchmark](https://dkaraush.github.io/tlottie/benchmarks/linux.html) |

## Verdict

On 17k+ Telegram sticker animations, the README reports per-frame time 23%-70% lower than Telegram's rlottie 2019 across two Android phones, macOS arm and Linux x86, larger at small sizes (-70.0% at 64px on Linux, -36.4% at 720px). The Linux results page also lists ThorVG: tlottie's mean frame time was lower than ThorVG's on 336 of 337 sticker packs at 64px (geometric mean about 0.68x of ThorVG's) and about 0.76x at 320px (derived from page data). Not uniform: on the 1,857-file StaticEmoji pack at 720px tlottie was 8.1% slower than rlottie 2019.

**Why tier C:** First-party; per-pack tables with the exact tools/benchmark.py command line and CPU/OS for each platform are published, but the sticker corpus is Telegram's, versions of the compared renderers are not listed, and the Linux run used 96 parallel jobs.

## Use it when

- You render many small Lottie/TGS animations (stickers, emoji, icons) on mobile, desktop or the web

## Skip it when

- You need full Lottie feature coverage beyond what Telegram stickers use; check its accuracy results for your files
- Large static images, where its lead narrows or reverses (StaticEmoji at 720px)

## How it is fast

Micro-optimized rasterization with SIMD paths for NEON, SSE2, AVX2, AVX-512 and WASM, no dependencies beyond hashbrown, and rendering straight into RGBA or alpha-only bitmaps.

## What it costs

- Younger and less feature-complete than rlottie or ThorVG for arbitrary Lottie files

## Problems with the evidence

- Headline percentages are against rlottie 2019, not the current Samsung rlottie or ThorVG
- The thorvg comparison is derived from per-pack tables, not stated by the author
- Linux run used --jobs 96 on a 96-core machine; renderer versions not listed
- Sticker corpus is Telegram's, not general Lottie content

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Micro-optimized and [benchmarked](#benchmarks) across 17k+ animations from Telegram, against [rlottie](https://github.com/Samsung/rlottie) and [thorvg](https://github.com/thorvg/thorvg).
>
> — [github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81a…](https://github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81acc57e1/README.md)

> Frame time, mainly compared to [rlottie2019](https://github.com/TelegramMessenger/rlottie).
>
> — [github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81a…](https://github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81acc57e1/README.md)

> - [android arm, Samsung Fold7](https://dkaraush.github.io/tlottie/benchmarks/android-fold.html): **-64.7%** at 64px, **-55.8%** at 320px, **-52.0%** at 720px - [android arm, Samsung F15](https://dkaraush.github.io/tlottie/benchmarks/android-f15.html): **-62.7%** at 64px, **-42.0%** at 320px, **-23.0%** at 720px - [macOS arm](https://dkaraush.github.io/tlottie/benchmarks/macos.html): **-61.5%** at …
>
> — [github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81a…](https://github.com/dkaraush/tlottie/blob/b6488610e87b568b58786af51c06d6c81acc57e1/README.md)

> tools/benchmark.py --sizes 64,320,720 --frames 0 --reps 3 --jobs 96
>
> — [dkaraush.github.io/tlottie/benchmarks/linux.html](https://dkaraush.github.io/tlottie/benchmarks/linux.html)

> CPU AMD Ryzen Threadripper PRO 9995WX 96-Cores; OS Linux 6.17.0-40-generic; arch x86_64
>
> — [dkaraush.github.io/tlottie/benchmarks/linux.html](https://dkaraush.github.io/tlottie/benchmarks/linux.html)

> tlottie rlottie rlottie_2019 rlottie_2019_patched thorvg
>
> — [dkaraush.github.io/tlottie/benchmarks/linux.html](https://dkaraush.github.io/tlottie/benchmarks/linux.html)

> ABCEmoji 56/56 -63.3% 0.343 0.034 44.410 / 44.836 n/a 15.649 0.164 117.359 / 122.559 n/a 0.268 0.093 163.943 / 164.016 n/a 0.306 0.050 218.557 / 218.578 n/a 0.307 0.043 273.254 / 273.281 n/a
>
> — [dkaraush.github.io/tlottie/benchmarks/linux.html](https://dkaraush.github.io/tlottie/benchmarks/linux.html)

> StaticEmoji 1857/1857 +8.1% 2.659 0.983 607.004 / 611.082 n/a 3.284 1.733 747.303 / 799.809 n/a 2.886 0.909 721.390 / 781.395 n/a 2.862 0.958 777.868 / 821.402 n/a 2.631 1.979 831.381 / 841.305 n/a
>
> — [dkaraush.github.io/tlottie/benchmarks/linux.html](https://dkaraush.github.io/tlottie/benchmarks/linux.html)

</details>
