# @napi-rs/image (image transform and encoding for Node.js, against sharp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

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

**Why tier C:** First-party run with the script in the repository and the machine and OS stated, but Node.js and package versions were not recorded with the results, one image is used, and the numbers are from 2022.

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

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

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

</details>
