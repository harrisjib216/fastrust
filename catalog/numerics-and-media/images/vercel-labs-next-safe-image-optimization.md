# @next/safe-image-optimization (sandboxed Rust image pipeline for next/image, against sharp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (worker) with a TypeScript wrapper` · `MIT` · 🟢 active

> Vercel's memory-safe, process-isolated image optimizer for next/image: slightly faster than sharp on small images, less than half its throughput on photo-sized ones.

| | |
|---|---|
| **Beats** | sharp 0.35.5 (libvips 8.18.7), the image library Next.js's optimizer uses, with @napi-rs/image 1.16.0 also measured |
| **Claimed result** | 4 vCPU Intel Xeon @ 2.90GHz, Node.js v22.23.4, 4 images in flight, images per second. 600x450 JPEG to 225px: WebP q75 210 against sharp 179 and @napi-rs/image 263; JPEG q75 298 against sharp 251. 3000x2000 JPEG to 640px: WebP 23.7 against sharp 54.2; JPEG 26.8 against sharp 83.6. That is 1.17x and 1.19x sharp on the small image but 0.44x and 0.32x on the large one (derived from page data) |
| **Workload** | Next.js's optimizer pipeline (auto-orient from EXIF, resize to a width, encode) on one generated 600x450 JPEG and one 3000x2000 JPEG, with a fixed number of images in flight |
| **Metric** | completed images per second (and per-image latency at concurrency 1) |
| **Hardware** | 4 vCPU Intel Xeon @ 2.90GHz (shared cloud VM) |
| **OS** | Amazon Linux 2023, x64 |
| **Toolchain** | Node.js v22.23.4; @next/safe-image-optimization 0.0.1 prebuilt release worker from npm; sharp 0.35.5 with libvips 8.18.7; @napi-rs/image 1.16.0 |
| **Measured** | 2026-11-02 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js and Bun with prebuilt worker binaries; seccomp sandboxing on Linux |
| **Install** | npm install @next/safe-image-optimization |
| **Links** | [repository](https://github.com/vercel-labs/next-safe-image-optimization) · [documentation](https://www.npmjs.com/package/@next/safe-image-optimization) · [benchmark](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md) |

## Verdict

The project sells safety rather than speed, and its own benchmark is candid: on a 600x450 JPEG it completes about 1.2x as many images per second as sharp, but on a 3000x2000 photo resized to 640px it manages less than half of sharp's WebP throughput and a third of its JPEG throughput.

**Why tier A:** Benchmark harness in the repository, with the machine, OS, Node.js, sharp, libvips and @napi-rs/image versions stated, a release worker, and the authors' own list of what the numbers don't show; it is still first-party and one run on a shared cloud VM.

## Use it when

- You serve next/image from untrusted uploads and want decoder bugs kept out of the Node.js process
- Your images are small (thumbnails, avatars), where it keeps pace with or beats sharp

## Skip it when

- You resize large photos and care about throughput: sharp did 2x to 3x more images per second on 3000x2000 inputs
- You need AVIF output: it has no AVIF encoder

## How it is fast

It is built for isolation, not speed: each image is decoded by memory-safe Rust decoders in a single-threaded worker process under seccomp, and throughput comes from running several workers at once. sharp's libvips decodes JPEGs at a reduced DCT scale when shrinking (shrink-on-load) and splits one image across threads, which is why it pulls ahead on large inputs; the per-image worker replacement and the copy into and out of the worker cost the rest, as the gap between the default and replaceWorkerAfter: 64 rows shows.

## What it costs

- A worker process per image (by default) for isolation, which costs throughput
- A small feature set: no AVIF encoding, SVG input disabled by default

## Problems with the evidence

- The authors warn that encoders, amounts of work and metadata differ between libraries, so equal quality settings are not equal outputs
- One run per runtime on shared cloud VMs, one generated image per size; the README says to treat the ratios as approximate
- The default JPEG encoder is the pure-Rust jpeg-encoder, not mozjpeg or libjpeg-turbo
- No stable API yet; features may be removed to reduce binary size

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> A Node.js library built for [Next.js]'s image optimizer ([`next/image`]) with a small feature set, small binary size, and a focus on security.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/README.md)

> Untrusted images are processed using memory-safe decoders, process-level isolation, and Linux [seccomp] sandboxing.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/README.md)

> One run per runtime, each on a 4 vCPU Intel Xeon @ 2.90GHz (Amazon Linux 2023, x64), with the default 4 images in flight, `UV_THREADPOOL_SIZE` unset, sharp 0.35.5 (libvips 8.18.7), and `@napi-rs/image` 1.16.0.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> Node.js v22.23.4, `@next/safe-image-optimization` 0.0.1 (the prebuilt release worker from npm
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | sharp                                                    |      179 |      251 |     14.9 | | `@napi-rs/image`                                         |      263 |      337 |     25.3 | | `@next/safe-image-optimization`                          |      210 |      298 |        — |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> | sharp                                                    |     54.2 |     83.6 |      4.6 | | `@napi-rs/image`                                         |     25.7 |     28.4 |      8.2 | | `@next/safe-image-optimization`                          |     23.7 |     26.8 |        — |
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> Inputs are a 600x450 JPEG with EXIF orientation 5 resized to 225px (the size and pipeline `@napi-rs/image`'s benchmark uses), and a 3000x2000 JPEG resized to 640px (closer to a photo someone would upload). Output formats are WebP (quality 75), JPEG (quality 75), and AVIF (quality 70, 4:2:0).
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> libvips decodes a JPEG at a reduced DCT scale when the result is going to be shrunk (shrink-on-load)
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> This library pays for a worker process per image (and for copying the image in and out of it) in exchange for keeping a decoder bug out of the Node.js process.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

> `@next/safe-image-optimization` has no AVIF encoder at all.
>
> — [github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7…](https://github.com/vercel-labs/next-safe-image-optimization/blob/00b6fcb3a7d769cc8560eae0b66527f7a14b06aa/packages/bench/README.md)

</details>
