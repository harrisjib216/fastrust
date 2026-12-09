# fast_morphology (image erosion/dilation, against OpenCV)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause OR Apache-2.0` · 🟢 active

> Pure-Rust morphology with arbitrary structuring elements; 3-7.5x faster than IPP-less OpenCV on large kernels, slower on x86 at 9x9.

| | |
|---|---|
| **Beats** | OpenCV imgproc::dilate through the opencv crate 0.93, with IPP and OpenCL turned off, using the same circular structuring element |
| **Claimed result** | Dilation, RGB 2731x4096, M3 Pro: 9x9 6.82ms vs 20.65ms, 61x61 118.46ms vs 890.22ms; x86 SSE/AVX RGB: 9x9 30.71ms vs 27.36ms (OpenCV faster), 61x61 149.37ms vs 1.08s; x86 RGBA 9x9 45.03ms vs 35.50ms |
| **Workload** | Dilating an RGB, RGBA or grey 2731x4096 photo with circular structuring elements from 9x9 to 61x61 |
| **Metric** | time per call (Criterion) |
| **Hardware** | Apple M3 Pro; unnamed x86 CPU (SSE/AVX) |
| **Last commit** | 2026-04-04 |
| **Platforms** | Any Rust target; NEON, SSE4.1 and AVX2 paths |
| **Install** | cargo add fast_morphology |
| **Links** | [repository](https://github.com/awxkee/fast_morphology) · [documentation](https://docs.rs/fast_morphology) · [benchmark](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/README.md) |

## Verdict

On a 2731x4096 image with circular structuring elements, fast_morphology's dilation beats OpenCV by 2.8-7.5x on an M3 Pro (e.g. 118.46 ms vs 890.22 ms at 61x61) and by 1.6-7.2x on x86 for 15x15 and larger, but it is slower than OpenCV at 9x9 on x86 (30.71 ms vs 27.36 ms RGB, 45.03 ms vs 35.50 ms RGBA) (ratios derived from page data). The harness switches off IPP, which stock x86 OpenCV builds use for morphology, so the x86 baseline is not OpenCV as shipped, and fast_morphology runs with its Adaptive thread policy. The large-kernel wins come from OpenCV having no fast path for non-rectangular kernels, so the headline only holds for big arbitrary-shaped elements.

**Why tier C:** First-party; the Criterion harness (app/benches/dilation) is public, but the x86 CPU, OpenCV build, OS and rustc version are not stated and only dilation is tabulated.

## Use it when

- Erosion, dilation, opening or closing with large non-rectangular kernels
- You want morphology without linking OpenCV

## Skip it when

- Small kernels on x86, where OpenCV was faster in the author's table
- You already ship OpenCV with IPP, which the benchmark disabled

## How it is fast

Decomposes arbitrary structuring elements into row runs evaluated with NEON/SSE/AVX min-max over whole rows, and splits the image across threads.

## What it costs

- Narrower feature set than OpenCV imgproc

## Problems with the evidence

- IPP and OpenCL disabled for OpenCV in the harness
- fast_morphology uses multiple threads (Adaptive policy); OpenCV's threading is left at its default
- x86 CPU unnamed
- Only dilation tables are published

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> In most cases performance when implemented fully in hardware faster than OpenCV.
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/README.md)

> M3 Pro, NEON dilation RGB image 2731x4096 with specified kernel size  | SE     | 9x9     | 15x15   | 21x21    | 41x41    | 61x61    | |--------|---------|---------|----------|----------|----------| | FM     | 6.82ms  | 13.52ms | 19.24ms  | 61.38ms  | 118.46ms | | OpenCV | 20.65ms | 54.43ms | 107.58ms | 418.66ms | 890.22ms |
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/README.md)

> x86 SSE/AVX dilation RGB image 2731x4096 with specified kernel size  | SE     | 9x9     | 15x15   | 21x21    | 41x41    | 61x61    | |--------|---------|---------|----------|----------|----------| | FM     | 30.71ms | 34.87ms | 39.93ms  | 81.56ms  | 149.37ms | | OpenCV | 27.36ms | 63.05ms | 112.54ms | 419.40ms | 1.08s    |
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/README.md)

> | FM     | 45.03ms | 49.03ms | 56.40ms  | 114.72ms | 206.05ms | | OpenCV | 35.50ms | 79.60ms | 147.32ms | 556.56ms | 1.33s    |
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/README.md)

> opencv::core::set_use_ipp(false).expect("Failed to disable IPP");
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/app/benches/dilation/main.rs)

> MorphologyThreadingPolicy::Adaptive,
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/app/benches/dilation/main.rs)

> let structuring_element_15 = circle_se(radius_size_7);
>
> — [github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d…](https://github.com/awxkee/fast_morphology/blob/046af2b8a32ddbb17e128c21f41d27757c743ce4/app/benches/dilation/main.rs)

</details>
