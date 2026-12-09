# sam3rs (native Rust/CUDA runtime for Meta SAM 3, against official PyTorch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Native Rust/CUDA and Metal runtime for Meta SAM 3 with no PyTorch: 24-93x faster clicks than the official Python API (mostly mask copying), 1.28x faster image encoding.

| | |
|---|---|
| **Beats** | The official facebookresearch/sam3 PyTorch implementation in BF16 on the same GPU (and the official package on PyTorch MPS on Apple silicon) |
| **Claimed result** | RTX 5090, BF16, vs official PyTorch: click to mask 1.5 ms vs 36.2 ms (24x) at 2560x1600, 5.4 ms vs 460.9 ms (85x) at 50 MP, 9.9 ms vs 924.7 ms (93x) at 108 MP; segment everything 1.46 s vs 105 s (72x); box prompt 4.0x, text prompt 3.0x; encode a new image 30.9 ms vs 39.4 ms (1.28x). Video, 720p: 34.8 ms vs 45.5 ms a frame (1.31x) for one object, 1.22x and 1.05x over the fastest other runtime. M4 Pro vs PyTorch MPS: 1.19x encode, 2.9x click |
| **Workload** | SAM 3 image segmentation from point, box and text prompts on dogs.jpg (osam protocol) and on 2-108 MP photos with masks returned to the host; click-to-track video on a 64-frame 720p clip |
| **Metric** | latency per call (median of 5, median of three runs), frames per second |
| **Hardware** | NVIDIA RTX 5090 (driver 595.99, CUDA 13.2); Apple M4 Pro (20-core GPU) for the Metal table |
| **OS** | Linux; macOS 27 for Apple silicon |
| **Toolchain** | Rust MSRV 1.96, release build; PyTorch 2.14.1; cuBLAS 13.8.2 for the large-photo runs |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Linux x86_64 with CUDA (cuBLAS 13), Apple silicon via Metal, Windows x86_64 builds untested on a GPU; Python package with numpy I/O |
| **Install** | cargo add sam3rs (or pip install "sam3rs[cuda]") |
| **Links** | [repository](https://github.com/avencera/sam3rs) · [documentation](https://docs.rs/sam3rs) · [benchmark](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md) |

## Verdict

The 'up to 93x' is a click on a 108 MP photo, where most of PyTorch's time is its predict_inst API upsampling all six candidate masks to full size as float32 and copying them to fresh host memory. Where the model's compute dominates, the gap is small: encoding an image is 1.28x faster, text and box prompts 3.0-4.0x, and video tracking 1.31x over PyTorch eager but only 1.22x and 1.05x over the fastest other runtime.

**Why tier A:** First-party, but both sides have scripts in the repository (examples/bench for sam3rs, scripts/reference.py and baseline.sh for PyTorch), the GPU, driver, CUDA and PyTorch versions are stated, and outputs are parity-checked; the Rust toolchain version is not recorded beyond MSRV 1.96.

## Use it when

- Interactive click-to-mask on large photos, where PyTorch's mask copying makes each click hundreds of milliseconds
- You want SAM 3 without a PyTorch install, from Rust or Python

## Skip it when

- Your workload is dominated by image encoding or video tracking, where the gain is 1.05x-1.31x
- You need SAM 3 features or checkpoints it does not port, or a GPU other than recent NVIDIA or Apple silicon

## How it is fast

Image features stay on the GPU between prompts, the point decoder and hole filling are a few small kernels, and only the chosen mask is downloaded at one byte per pixel, where the official predict_inst returns every candidate at full resolution as float32. Box and text prompts issue a fraction of PyTorch's kernel launches; the encoder runs BF16 cuBLAS GEMMs with fused epilogues and a fused attention kernel, which is why its margin there is small.

## What it costs

- A reimplementation that must track upstream SAM releases
- Linux needs cuBLAS 13 on the library path

## Problems with the evidence

- The largest ratios come from the reference API's output format (full-size float32 masks for all candidates), not model compute
- One RTX 5090 and one M4 Pro; single author; released November 2026
- The Windows build has not been run on a GPU

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | Click to mask, 2560x1600 image | 1.5 ms | 36.2 ms | **24x** | | Click to mask, 50 MP photo | 5.4 ms | 461 ms | **85x** | | Segment everything (16x16 clicks), 50 MP photo | 1.46 s | 105 s | **72x** | | Box prompt, 2560x1600 | 5.4 ms | 21.8 ms | **4.0x** | | Text prompt, 2560x1600 | 6.9 ms | 20.7 ms | **3.0x** | | Encode a new image | 30.9 ms | 39.4 ms | **1.28x** |
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/README.md)

> Every number here is from one RTX 5090 (driver 595.99, CUDA 13.2), except under [Apple silicon](#apple-silicon).
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> | 8160x6144 (50 MP) | 5.4 ms | 460.9 ms | 85x | 120/s | 2/s | | 12000x9000 (108 MP) | 9.9 ms | 924.7 ms | 93x | 90/s | 1/s |
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> The gap grows with the photo because PyTorch's `predict_inst` returns all three candidates of both passes at full size as float32, 24 bytes per pixel, in freshly allocated host memory. sam3rs returns one mask at one byte per pixel.
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> Encode is GEMM-bound. The backbone MLP and qkv GEMMs run at 195-210 TFLOPS, close to   the card's dense BF16 rate with FP32 accumulation, so the margin over PyTorch BF16 is   small.
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> | PyTorch 2.14.1 eager | 45.5 ms, 22 fps | 60.1 ms, 17 fps | 5.6-6.0 GB |
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> | **sam3rs `bf16`** | **34.8 ms, 29 fps** (1.31x) | **44.2 ms, 23 fps** (1.36x) | **3.4-3.7 GB** |
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> The speedups in parentheses are over PyTorch eager. Over the fastest other runtime in each column, `torch.compile` for 1 object and ComfyUI for 3, they are 1.22x and 1.05x.
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> | Encode a new image | 824 | 1071 | 982 | **1.19x** | | Click to mask | 6.2 | 6.2 | 18.1 | **2.9x** |
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/README.md)

> Milliseconds on an M4 Pro (20-core GPU, macOS 27) with the osam benchmark protocol
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/README.md)

> Measured through the Python package with both runtimes on cuBLAS 13.8.2
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

> the median over frames 8 onward of a 64-frame 720p clip (`horses`), after one warm-up run.
>
> — [github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea…](https://github.com/avencera/sam3rs/blob/0ff21ce2126fa6f18e0f616e892df792aea4241e/docs/benchmarks.md)

</details>
