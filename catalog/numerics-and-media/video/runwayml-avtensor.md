# avtensor (FFmpeg media decoding into PyTorch tensors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (Python bindings, linking FFmpeg and libtorch)` · `Apache-2.0` · 🟢 active

> A Rust FFmpeg wrapper that decodes video and audio straight into PyTorch tensors; it ties torchcodec on whole-clip decode and wins 1.75x-5.87x only when resizing at decode time.

| | |
|---|---|
| **Beats** | torchcodec 0.14.0 (PyTorch's official FFmpeg-based decoder), loading the same FFmpeg n7.1.1 build |
| **Claimed result** | Median of 5 runs, avtensor vs torchcodec: full 1080p H.264 1 thread 5.454 s vs 5.582 s (1.02x); auto threads 2.542 vs 2.556 s (1.01x); HEVC 2.486 vs 2.495 s (1.00x); 720p 0.903 vs 0.900 s (1.00x); 1080p to 256x144 at 1 thread 3.728 vs 6.519 s (1.75x), auto threads 0.607 vs 3.566 s (5.87x); audio 48 kHz 0.040 vs 0.032 s (0.79x), resampled to 16 kHz 0.048 vs 0.039 s (0.83x). Concurrent 720p decode at 32 workers 5460 vs 6332 frames/s. NVDEC full 1080p 4.066 s (CPU tensors) vs 1.278 s (GPU tensors) |
| **Workload** | Big Buck Bunny fixtures (30 s 1080p H.264 and HEVC, 10 s 720p H.264, AAC stereo) decoded whole, windowed, or with a decode-time resize to 256x144 into uint8 RGB tensors; audio decode and resampling; 1-32 Python worker threads decoding 720p clips; NVDEC hardware decode. Thread counts matched per scenario, page cache warm. |
| **Metric** | wall time (median of 5 runs after a warm-up) and aggregate frames per second |
| **Hardware** | Intel Xeon Platinum 8481C (208 cores) with an NVIDIA H100 |
| **OS** | Linux |
| **Toolchain** | avtensor 0.2.0 built against torch 2.11.0+cu130 and FFmpeg n7.1.1 (shared); rustc version not stated |
| **Measured** | 2026-07-08 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux x86_64 and aarch64 wheels for CPython 3.12 and a specific CUDA build of PyTorch; source builds elsewhere |
| **Install** | pip install avtensor, or the GitHub release wheels (they need the exact torch version and a shared FFmpeg 7.1), or maturin build --release |
| **Links** | [repository](https://github.com/runwayml/avtensor) · [documentation](https://pypi.org/project/avtensor/) · [benchmark](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md) |

## Verdict

The README's own summary is accurate: whole-clip software decode is a tie (1.00x-1.02x), and the wins are confined to decode-time resizing, 1.75x at one thread and 5.87x with auto threads. Elsewhere torchcodec is ahead: 16% more aggregate throughput at 32 worker threads, about 20% faster audio decode, and 3.2x faster on NVDEC full-resolution decode because it keeps frames on the GPU. The figures were measured on avtensor 0.2.0; the library is now 0.8.1.

**Why tier A:** First-party but reproducible: benchmark.py, raw JSON results and fixture preparation are in the repository, the harness checks that both libraries load the same libavcodec, and CPU, GPU and library versions are stated; avtensor's rustc version is not.

## Use it when

- Training pipelines that decode video at full resolution and immediately downscale, where the decode-time resize is the 1.75x-5.87x win
- Loading video and audio from one asset on a shared timeline, or streaming from gs:// and s3:// without a local copy

## Skip it when

- Full-resolution decode, where it is a tie with torchcodec
- Many worker threads per process (torchcodec was 5-16% faster at 8-32 workers) or audio-only decoding
- GPU decode where tensors should stay on the GPU: torchcodec's device="cuda" was 3.2x faster at full resolution

## How it is fast

Conversion-only streams skip FFmpeg's filter graph and sws_scale writes straight into the preallocated output tensor. When resizing, the graph's scale filter works in subsampled YUV with slice threading, overlapped with decoding, so 56x fewer output bytes are written; torchcodec's Resize runs on the decode thread after full-size conversion.

## What it costs

- Wheels are tied to an exact PyTorch and FFmpeg version
- No encoding, unlike torchcodec

## Problems with the evidence

- Measured on avtensor 0.2.0 against torchcodec 0.14.0 in July 2026; both have moved on
- One machine and one source video; the authors note results are machine- and content-dependent
- The NVDEC rows compare different work: CPU tensors for avtensor, GPU-resident tensors for torchcodec

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured 2026-07-08 on an Intel Xeon Platinum 8481C (208 cores) with an NVIDIA H100, torch 2.11.0+cu130, torchcodec 0.14.0+cu130, avtensor 0.2.0, FFmpeg n7.1.1 (shared, same build for both libraries).
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> | full 1080p H.264, 1 thread | 5.454 s (165 fps) | 5.582 s (161 fps) | 1.02x | | full 1080p H.264, auto threads | 2.542 s (354 fps) | 2.556 s (352 fps) | 1.01x | | full 1080p HEVC, auto threads | 2.486 s (362 fps) | 2.495 s (361 fps) | 1.00x | | full 720p H.264, 1 thread | 0.903 s (332 fps) | 0.900 s (333 fps) | 1.00x | | 1080p → 256×144, 1 thread | 3.728 s (241 fps) | 6.519 s (138 fps) | 1.75x | …
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> | audio 48 kHz (30 s) | 0.040 s | 0.032 s | 0.79x | | audio resampled to 16 kHz | 0.048 s | 0.039 s | 0.83x |
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> | 32 | 5460 | 6332 |
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> | NVDEC full 1080p | 4.066 s | 1.278 s |
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> - Wall time is the **median of 5 runs** after 1 warmup run (page cache warm   for both libraries); CPU time via `getrusage`.
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> - Concurrent throughput: equal through 4 workers; torchcodec is 5–16%   faster at 8–32 workers on this machine. - NVDEC: torchcodec's `device="cuda"` keeps frames on the GPU and is 3.2×   faster at full resolution.
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> The resize speedup relative to   torchcodec comes from ~56× smaller output writes plus scaling that   overlaps with decoding; torchcodec's `Resize` runs on the decode thread.
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/benchmarks/README.md)

> version = "0.8.1"
>
> — [github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede3…](https://github.com/runwayml/avtensor/blob/92cdf4327c4cac0c88383e18251f8ede34fcd292/Cargo.toml)

</details>
