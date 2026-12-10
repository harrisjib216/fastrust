# @napi-rs/image (image transform and encoding for Node.js, against sharp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust image pipeline for Node.js (image-rs with libwebp, libavif, mozjpeg and oxipng) that beat sharp by 1.1x-1.2x at default settings in 2022, and by 1.8x only for WebP with a bigger thread pool.

| | |
|---|---|
| **Beats** | sharp 0.30 (libvips through a C++ addon), the default image-processing library for Node.js |
| **Claimed result** | Apple M1 Max, macOS 12.3.1, EXIF JPEG rotated, resized to 225 px wide and encoded, work submitted up to the CPU count: default thread pool WebP 202 ops/s against sharp 169 ops/s, AVIF 26 against 24; UV_THREADPOOL_SIZE=10 WebP 431 against 238, AVIF 36 against 32. That is 1.20x, 1.08x, 1.81x and 1.13x (derived from page data) |
| **Workload** | Decode one EXIF-rotated JPEG (with-exif.jpg), apply orientation, resize to width 225, encode WebP quality 75 or AVIF quality 70 4:2:0, with up to one job per CPU in flight |
| **Metric** | operations per second |
| **Hardware** | Apple M1 Max |
| **OS** | macOS 12.3.1 (arm64) |
| **Toolchain** | sharp ^0.30.3; @napi-rs/image and Node.js versions not recorded |
| **Measured** | 2022-04-19 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Windows, macOS, Linux (glibc and musl), FreeBSD and Android, plus a wasm32-wasi build for browsers (no HEIC there) |
| **Install** | npm install @napi-rs/image |
| **Links** | [repository](https://github.com/Brooooooklyn/Image) · [documentation](https://image.napi.rs/) · [benchmark](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md) |

## Verdict

In the project's April 2022 run on an Apple M1 Max, the Rust pipeline beat sharp by 1.20x for WebP and 1.08x for AVIF at the default libuv thread pool; the 1.8x figure needs UV_THREADPOOL_SIZE=10 and only applies to WebP. The README itself labels these as historical numbers, not a benchmark of the current release.

**Why tier B:** An independent re-run by Vercel (a competitor through its own image optimizer) with pinned sharp and @napi-rs/image versions, a stated machine and the same pipeline, plus a larger input, reproduces the first-party 2022 comparison.

## Use it when

- You want an image pipeline with prebuilt binaries and no libvips dependency, including a Wasm build
- You produce WebP thumbnails at high concurrency and can raise UV_THREADPOOL_SIZE

## Skip it when

- You already use sharp: at default settings the measured gain was 8-20%
- You need libvips's breadth of operations, colour management and streaming on very large images

## How it is fast

Decoding, resizing and encoding run in native code on the libuv thread pool with the image crate for decoding and resizing and dedicated encoders, several of them C libraries (libwebp, libavif with aom, mozjpeg) plus oxipng. sharp also runs native libvips on the thread pool, so the two are close at default settings; the 1.8x WebP result with a 10-thread pool suggests sharp's pipeline was not scaling with the extra threads in that setup, which the README does not analyse.

## What it costs

- A different API from sharp (Transformer objects, no toBuffer), so migration needs code changes
- Output sizes and visual quality differ from sharp's encoders at the same settings

## Problems with the evidence

- The README calls these 'historical results', recorded in 2022 and not re-run for 1.15+
- Node.js and package versions were not recorded; sharp was 0.30, three major versions ago
- One input image, and equal numeric quality settings do not mean equal visual quality between encoders, as the README notes
- An independent re-run by Vercel, whose @next/safe-image-optimization competes with both libraries, used @napi-rs/image's own pipeline on a 4 vCPU Xeon under Node.js 22 with @napi-rs/image 1.16.0 and sharp 0.35.5: on the 600x450 benchmark image @napi-rs/image completed 263 WebP, 337 JPEG and 25.3 AVIF images per second against sharp's 179, 251 and 14.9 (1.47x, 1.34x, 1.70x), but on a 3000x2000 photo resized to 640 px sharp was 2.1x faster for WebP and 2.9x for JPEG, because libvips decodes at a reduced DCT scale, while @napi-rs/image stayed ahead on AVIF (8.2 vs 4.6) (derived from page data).

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> These are historical results already recorded in this repository, not a new benchmark of 1.15.0.
>
> — [github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f77…](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md)

> Recorded hardware: **Apple M1 Max**, macOS **12.3.1**, arm64. Node.js and package versions were not recorded with the results.
>
> — [github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f77…](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md)

> | Default                 | WebP   |        202 ops/s | 169 ops/s | | Default                 | AVIF   |         26 ops/s |  24 ops/s | | `UV_THREADPOOL_SIZE=10` | WebP   |        431 ops/s | 238 ops/s | | `UV_THREADPOOL_SIZE=10` | AVIF   |         36 ops/s |  32 ops/s |
>
> — [github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f77…](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md)

> The 1.8× ratio applies only to the recorded WebP pipeline with a thread pool of 10. Equal numeric quality settings do not establish equal visual quality across encoders.
>
> — [github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f77…](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md)

> resizes to width 225, and encodes WebP (quality 75) or AVIF (quality 70, 4:2:0)
>
> — [github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f77…](https://github.com/Brooooooklyn/Image/blob/773a49fd2ede28d08081a30c1b126f775ac0fd05/README.md)

> "sharp": "^0.30.3",
>
> — [github.com/Brooooooklyn/Image/blob/e1e84d286bcbedde89619f1fa99043a9…](https://github.com/Brooooooklyn/Image/blob/e1e84d286bcbedde89619f1fa99043a9e5348c28/package.json)

> One run per runtime, each on a 4 vCPU Intel Xeon @ 2.90GHz (Amazon Linux 2023, x64), with the default 4 images in flight, `UV_THREADPOOL_SIZE` unset, sharp 0.35.5 (libvips 8.18.7), and `@napi-rs/image` 1.16.0.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> Inputs are a 600x450 JPEG with EXIF orientation 5 resized to 225px (the size and pipeline `@napi-rs/image`'s benchmark uses), and a 3000x2000 JPEG resized to 640px
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | sharp                                                    |      179 |      251 |     14.9 |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | `@napi-rs/image`                                         |      263 |      337 |     25.3 |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | sharp                                                    |     54.2 |     83.6 |      4.6 |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | `@napi-rs/image`                                         |     25.7 |     28.4 |      8.2 |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> **On the large JPEG input, sharp is 2.1-3.1x faster than both Rust libraries**
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

</details>
