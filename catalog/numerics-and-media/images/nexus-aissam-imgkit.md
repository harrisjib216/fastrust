# imgkit (napi-rs image processing for Bun and Node.js, formerly bun-image-turbo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (napi-rs) over libjpeg-turbo, libwebp and libheif` · `MIT` · 🟢 active

> A napi-rs image library for Bun and Node.js whose 950x headline is header-only metadata reading; resizing and transforms are 1.2-1.6x faster than sharp.

| | |
|---|---|
| **Beats** | sharp (libvips), the standard Node.js image-processing library |
| **Claimed result** | WebP metadata 0.004ms vs 3.4ms (950x); JPEG metadata 0.003ms vs 0.1ms (38x); 50 concurrent ops 62ms vs 160ms (2.6x); transform pipeline 12.2ms vs 19.1ms (1.6x); 1MB JPEG to 800px 12.6ms vs 20.3ms (1.6x); thumbnail (200px) 8.8ms vs 10.7ms (1.2x); WebP resize 800x600 to 200px 1.40x, 4000x3000 to 400px 32.4ms vs 33.1ms (1.02x) |
| **Workload** | Metadata reads, resize/thumbnail/transform pipelines on 1 MB JPEG and WebP inputs, and 50 concurrent operations, run under Bun |
| **Metric** | time per operation |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | Bun 1.3.3; release profile lto = true; napi 3.8 |
| **Last commit** | 2026-09-14 |
| **Platforms** | Node.js and Bun native addon; WebAssembly fallback build |
| **Install** | npm install imgkit (or bun add imgkit) |
| **Links** | [repository](https://github.com/nexus-aissam/imgkit) · [documentation](https://www.npmjs.com/package/imgkit) · [benchmark](https://github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf390f7295783/docs/guide/performance.md) |

## Verdict

The 950x headline is WebP metadata reading (0.004 ms vs 3.4 ms), a header parse that sharp also does without decoding pixels; the operations that resize or transform images are 1.2-1.6x faster, and WebP resizing narrows to 1.02x at 4000x3000. The codecs underneath are the same C libraries sharp/libvips use (libjpeg-turbo, libwebp, libheif), with Rust doing the orchestration and resampling.

**Why tier C:** First-party; benchmark scripts are in the repository and the CPU (Apple M1 Pro) and Bun version are stated, but not the sharp version or the date.

## Use it when

- Bun projects or single-binary builds where sharp's libvips packaging is a problem
- Workloads dominated by metadata reads or many small concurrent thumbnails

## Skip it when

- You need libvips's breadth of operations, colour management or streaming of very large images
- You expect large speedups on actual resizing: the gain there is 1.0-1.6x

## How it is fast

Metadata comes from a hand-written header parser; JPEG and WebP thumbnails decode at reduced scale through libjpeg-turbo and libwebp (shrink-on-load, as sharp also does), resizing uses fast_image_resize with SIMD, and async calls run off the JavaScript thread through napi.

## What it costs

- A younger library with a smaller feature set than sharp
- Still depends on C codec libraries for JPEG, WebP and HEIC

## Problems with the evidence

- sharp's version is not stated
- The metadata comparison sets a minimal header parse against sharp's fuller metadata object
- Single-machine, single-run style tables

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - **950x faster** metadata extraction - **1.9x faster** thumbnail generation - **2.6x faster** concurrent operations
>
> — [github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf39…](https://github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf390f7295783/README.md)

> Tested on Apple M1 Pro with Bun 1.3.3:  | Operation | imgkit | sharp | Speedup | |-----------|---------------:|------:|:-------:| | WebP Metadata | 0.004ms | 3.4ms | **950x** | | JPEG Metadata | 0.003ms | 0.1ms | **38x** | | 50 Concurrent Ops | 62ms | 160ms | **2.6x** | | Transform Pipeline | 12.2ms | 19.1ms | **1.6x** | | 1MB JPEG → 800px | 12.6ms | 20.3ms | **1.6x** | | Thumbnail (200px) | 8.8ms…
>
> — [github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf39…](https://github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf390f7295783/docs/guide/performance.md)

> | Source Size | Target | imgkit | sharp | Speedup | |-------------|--------|---------------:|------:|:-------:| | 800x600 | 200px | **3.1ms** | 4.3ms | **1.40x** | | 1600x1200 | 200px | **6.4ms** | 8.0ms | **1.24x** | | 2000x1500 | 200px | **8.6ms** | 10.1ms | **1.18x** | | 3000x2000 | 200px | **14.7ms** | 16.1ms | **1.10x** | | 4000x3000 | 400px | **32.4ms** | 33.1ms | **1.02x** |
>
> — [github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf39…](https://github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf390f7295783/docs/guide/performance.md)

> This is why metadata is 950x faster than sharp for WebP.
>
> — [github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf39…](https://github.com/nexus-aissam/imgkit/blob/4ebe2ddda3e6f0816ce0f38aaf3cf390f7295783/docs/guide/architecture.md)

> Fast access to (uncached) image metadata without decoding any compressed pixel data.
>
> — [sharp.pixelplumbing.com/api-input/](https://sharp.pixelplumbing.com/api-input/)

</details>
