# lazy-image (Rust image engine for Node.js, against sharp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (napi-rs) with a JavaScript API` · `MIT` · 🟢 active

> Self-contained Rust image engine for Node; launched as faster than sharp, but its own July 2026 benchmark has sharp faster in 6 of 8 cases. Smaller JPEGs via mozjpeg.

| | |
|---|---|
| **Beats** | sharp 0.34.5 (libvips) on Node.js |
| **Claimed result** | Launch post: pipeline 193ms vs 273ms (1.41x Faster); PNG → AVIF 4,773ms vs 11,652ms (2.44x Faster). Canonical baseline (2026-07-17), lazy-image vs sharp: PNG→AVIF 13,440ms vs 5,849ms (0.44x); PNG→JPEG 712ms vs 765ms (1.07x); PNG→WebP 4,379ms vs 964ms (0.22x); 800px resize JPEG 114ms vs 78ms (0.68x), WebP 190ms vs 82ms (0.43x), AVIF 483ms vs 168ms (0.35x); resize+rotate+grayscale 76ms vs 117ms (1.54x). JPEG output 17.0-20.0% smaller |
| **Workload** | Converting a 4.5 MB 5000x5000 PNG to JPEG (q80), WebP (q80) and AVIF (q60), with and without an 800 px resize |
| **Metric** | time per conversion (ms) and output bytes |
| **Hardware** | Apple M4 |
| **OS** | macOS 26.3 |
| **Toolchain** | lazy-image 0.16.0, sharp 0.34.5, Node.js 24.2.0 |
| **Measured** | 2026-07-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js 22+ on macOS arm64/x64, Linux x64 and arm64, Windows x64; separate Wasm package |
| **Install** | npm install @alberteinshutoin/lazy-image |
| **Links** | [repository](https://github.com/albert-einshutoin/lazy-image) · [benchmark](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/TRUE_BENCHMARKS.md) |

## Verdict

The December 2025 launch post claimed lazy-image was 1.41x faster than sharp on a resize pipeline and 2.44x faster on PNG to AVIF. The project's own canonical benchmark, recorded in July 2026 on an Apple M4, shows the reverse: sharp was faster in six of eight scenarios, including AVIF by 2.3x without resizing (0.44 speed ratio) and WebP by 4.5x (0.22), and lazy-image won only PNG to JPEG without resize (712 vs 765 ms) and a rotate-plus-grayscale pipeline (1.54x). Its documentation now says it does not establish a universal speed advantage; the durable win is 17-20% smaller JPEGs from mozjpeg.

**Why tier C:** First-party; versions, machine and commands are stated and the bench scripts are in the repository, but each figure is a single recorded scenario on one 5000x5000 PNG.

## Skip it when

- You want faster image conversion in Node: sharp was faster in most of the project's own scenarios
- You need AVIF or WebP throughput or the smallest AVIF/WebP files

## How it is fast

Statically linked Rust codecs (mozjpeg, libwebp, libavif) behind napi-rs, with a copy-on-write pipeline that avoids staging input in the V8 heap; that saves memory more than time.

## What it costs

- Smaller JPEGs at the same quality setting; no libvips system dependency

## Problems with the evidence

- Launch-post numbers were superseded by the project's canonical benchmark
- Single image, single machine, one run per scenario
- Equal numeric quality settings are not equal perceptual quality

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Yes. In fact, for many web-optimization tasks, it beats the competition.
>
> — [dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fi…](https://dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fix-sharps-deployment-headaches-2o61)

> Pipeline Speed 193ms 273ms 1.41x Faster
>
> — [dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fi…](https://dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fix-sharps-deployment-headaches-2o61)

> PNG → AVIF 4,773ms 11,652ms 2.44x Faster
>
> — [dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fi…](https://dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fix-sharps-deployment-headaches-2o61)

> (Tested with 66MB PNG input, resized to 800px)
>
> — [dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fi…](https://dev.to/alberteinshutoin/i-built-a-nodejs-image-engine-in-rust-to-fix-sharps-deployment-headaches-2o61)

> The values below are a historical baseline recorded on 2026-07-17 with lazy-image v0.16.0, Node.js v24.2.0, sharp v0.34.5, and macOS 26.3 on an Apple M4 (arm64).
>
> — [github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a067…](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/TRUE_BENCHMARKS.md)

> | **PNG → AVIF** | 13,440ms | 5,849ms | 0.44x speed ratio | +33.2% | | **PNG → JPEG** | 712ms | 765ms | 1.07x speed ratio | **-17.0%** ✅ | | **PNG → WebP** | 4,379ms | 964ms | 0.22x speed ratio | +2.4% |
>
> — [github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a067…](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/TRUE_BENCHMARKS.md)

> | **PNG → JPEG resize 800px** | 114ms / 31,518 bytes | 78ms / 39,416 bytes | 0.68x speed ratio | **-20.0%** ✅ | | **PNG → WebP resize 800px** | 190ms / 32,448 bytes | 82ms / 29,686 bytes | 0.43x speed ratio | +9.3% | | **PNG → AVIF resize 800px** | 483ms / 28,678 bytes | 168ms / 22,227 bytes | 0.35x speed ratio | +29.0% | | **Resize + rotate + grayscale → JPEG** | 76ms / 27,129 bytes | 117ms / 24,…
>
> — [github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a067…](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/TRUE_BENCHMARKS.md)

> > *Speed ratio is `sharp time / lazy-image time`; values below 1.0 mean sharp was faster.*
>
> — [github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a067…](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/TRUE_BENCHMARKS.md)

> this page does not establish a universal speed, quality, size or memory advantage.
>
> — [github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a067…](https://github.com/albert-einshutoin/lazy-image/blob/9dde5995335b80e060a0670788ab5be7aaf9382c/docs/PERFORMANCE.md)

</details>
