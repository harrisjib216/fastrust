# kornia-rs (computer vision library, Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust, with Python bindings (PyO3); JPEG through libjpeg-turbo (C)` · `Apache-2.0` · 🟢 active

> Rust computer vision library with Python bindings whose own Jetson benchmarks beat cv2 by 1.4x-4x on most image ops, tie it on JPEG and color conversion, and overstate the rest.

| | |
|---|---|
| **Beats** | OpenCV 4.13.0 through its Python bindings (cv2), Pillow 12.2.0, and albumentations 2.0.8, called from Python on the same NumPy arrays; OpenCV 5 for the color conversions |
| **Claimed result** | Jetson Orin, 1920×1080 RGB u8, ms, kornia-rs vs OpenCV: Horizontal Flip 0.807 vs 2.428 (3.01×), Vertical Flip 1.274 vs 1.173 (0.92×), Grayscale 0.605 vs 1.005 (1.66×), Resize (half, bilinear) 0.521 vs 0.804 (1.55×), Gaussian Blur 5×5 0.991 vs 1.396 (1.41×), Rotation ±30° 6.354 vs 9.204 (1.45×), Warp Perspective 4.771 vs 9.344 (1.96×), Normalize 3.810 vs 67.76 (17.78×, the OpenCV column is NumPy arithmetic), ORB detect+compute 11.19 vs 45.51 (4.07×). Resize 1080p → 540p, kornia (antialias) vs OpenCV vs PIL: bilinear 0.49 vs 0.82 vs 19.0, lanczos 8.63 vs 6.80 vs 45.4. Bake-off vs PIL / cv2: decode PNG 7.41 vs 26.1 / 18.6 (2.5×), decode JPEG 39.64 vs 40.8 / 39.3 (0.99×), resize 1080p→720p Lanczos 1.67 vs 43.6 / 7.36 (4.4×), encode WebP 26.35 vs 693.6 / 614.1 (23.3×, lossless vs lossy). Color, 1080p f32 vs OpenCV 5: RGB→Lab 6.5 vs 10.1 (1.55×), RGB→HSV 1.5 vs 1.4 (0.91×), RGB→Luv 5.3 vs 4.6 (0.87×). Independent JPEG decode study, images/s at eight DataLoader workers on mixed social-media JPEGs (Intel, Zen 4, Zen 5, Axion): kornia 54.0, 54.4, 101.2, 76.7 vs opencv 55.3, 54.4, 103.0, 82.1; geometric mean over Pillow 1.27× vs 1.31× |
| **Workload** | kornia-rs's Python API against cv2, Pillow and albumentations on in-memory 640x480 and 1920x1080 RGB u8 arrays (uniform random pixels for the augmentation table): flips, crop, grayscale, resizes, blurs, warps, normalize, ORB and FAST, plus PNG/JPEG/WebP/TIFF encode and decode of one 1080p image and f32 color conversions; best-of-N minimum per call. The independent study decodes 324 camera-original and 1,668 social-media JPEGs from memory into RGB arrays inside a PyTorch DataLoader. |
| **Metric** | time (ms per call, best-of-N minimum); images per second in the independent decode study |
| **Hardware** | NVIDIA Jetson Orin, Cortex-A78AE 6 cores at 1.728 GHz, LPDDR5. Independent study: four 16-vCPU Google Cloud machines (Intel, AMD Zen 4, AMD Zen 5, Google Axion). |
| **OS** | JetPack R36.4.3, Linux 5.15.148-tegra |
| **Toolchain** | Rust 1.93.0, opt-level=2; Python 3.10.12, numpy 2.2.6, OpenCV 4.13.0, Pillow 12.2.0, albumentations 2.0.8; OpenCV 5 for the color table. Independent study: kornia-rs 0.1.14, opencv-python-headless 5.0.0.93, pillow 12.3.0. |
| **Measured** | 2026-06-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows; NEON kernels on aarch64 (the benchmarked target), some AVX2 paths on x86_64; optional CUDA kernels |
| **Install** | pip install kornia-rs, or cargo add kornia-imgproc kornia-io |
| **Links** | [repository](https://github.com/kornia/kornia-rs) · [documentation](https://docs.rs/kornia-imgproc) · [benchmark](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md) |

## Verdict

On the authors' Jetson Orin most 1080p ops beat cv2 by 1.4x to 3x (flip, blur, resize, warps, grayscale) and ORB by 4x, but the color conversions are at parity with OpenCV 5 (0.87x to 1.55x), JPEG decode and encode tie because both sides call libjpeg-turbo (an independent four-CPU study also puts kornia-rs level with OpenCV), and the two largest ratios compare against NumPy (Normalize, 17.78x) and against lossy WebP (23.3x). These per-op comparisons were published only for aarch64.

**Why tier A:** Public Python benchmark scripts with the board, CPU, OS, Rust version and opt-level, and every Python package version stated, but run by kornia-rs's authors on one aarch64 machine. The only independent measurement found covers JPEG decoding alone.

## Use it when

- You run a Python or Rust vision pipeline on aarch64 (Jetson, Raspberry Pi, Apple silicon) and spend time in flips, resizes, blurs, warps or ORB features.
- You want PNG decode and fast-level PNG encode faster than cv2 or Pillow, or OpenCV-like ops without linking OpenCV.

## Skip it when

- Your time is in JPEG decode or encode: kornia-rs, cv2 and Pillow all use libjpeg-turbo, and an independent study found no gain over OpenCV.
- You need the coverage of OpenCV (DNN module, calibration and video I/O breadth), or results bit-identical to cv2 for Lab or Luv.
- You are on x86_64: the published per-op comparisons are all aarch64 (the one x86 CPU table in the repository covers a single f32 color kernel), and Pillow-SIMD was left out.

## How it is fast

Hand-written NEON kernels for the common u8 paths (vld3q deinterleave for flips and grayscale, Q14 fixed-point separable resize, a binomial 5x5 blur with shifts instead of divides, exact-2x resize fast paths), rayon parallelism over row strips in every multi-pass kernel, and zero-copy wrapping of the NumPy buffer. PNG goes through the Rust png crate's fdeflate path; JPEG uses libjpeg-turbo like cv2 and Pillow.

## What it costs

- Far smaller API than OpenCV, with 0.x releases that still change.
- Lab and Luv use reduced-precision pow and cbrt (relative error about 4e-4) and are not byte-exact to cv2.

## Problems with the evidence

- First-party, on one Jetson Orin; the run is pinned to commits on feature branches, not a release.
- Normalize's 17.78x 'OpenCV' column is NumPy ((data.astype(np.float32) - mean) / std), and the WebP row compares kornia's lossless image-webp encoder with the default lossy libwebp encode in PIL and cv2.
- kornia-rs runs its kernels across all cores with rayon; cv2 uses its default threads and Pillow one thread, so the PIL columns mix threading with kernel speed.
- The augmentation table runs on uniform random pixels and the bake-off on one image; ColorJitter's OpenCV side is a hand-assembled cv2 and NumPy sequence.
- Pillow-SIMD, which the page itself says is typically 3-5x faster than Pillow on resize on x86, was not measured.
- The kornia-rs paper of May 2025 described performance 'comparable' to C++ wrapper-based libraries; the larger leads come from NEON work in 2026 on aarch64 only.
- GPU tables elsewhere in the repository compare kornia's CUDA kernels on a GTX 1650 with OpenCV on the CPU (up to 47x); those are not CPU-to-CPU comparisons.

## Evidence

<details>
<summary>38 quotes from the sources, checked 2026-12-08</summary>

> | Platform | Jetson Orin (aarch64), JetPack R36.4.3, Linux 5.15.148-tegra |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | CPU | Cortex-A78AE, 6 cores @ 1.728 GHz (max), `schedutil` governor, no thermal throttling (~52 °C nominal) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Rust | 1.93.0, opt-level=2 (LLVM bug workaround for faer) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Date | 2026-06-20 |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | OpenCV | 4.13.0 |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> ## Results — 1920×1080
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Horizontal Flip | **0.807** | 2.44 | 2.428 | **3.01× faster** ✓ |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Vertical Flip | **1.274** | 1.179 | 1.173 | **0.92× parity** ✗ (BW-bound) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Grayscale | **0.605** | — | 1.005 | **1.66× faster** ✗ (BW-bound) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Resize (half, bilinear) | **0.521** | — | 0.804 | **1.55× faster** ✗ (<2×) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Gaussian Blur 5×5 | **0.991** | — | 1.396 | **1.41× faster** ✗ (<2×) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Rotation ±30° | **6.354** | 10.56 | 9.204 | **1.45× faster** ✗ (<2×) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Warp Perspective | **4.771** | — | 9.344 | **1.96× faster** ✗ (<2×) |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | Normalize | **3.810** | — | 67.76 | **17.78× faster** ✓ |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | ORB detect+compute | **11.19** | — | 45.51 | **4.07× vs OpenCV**;
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | 1080p → 540p | bilinear | 0.49 | 0.42 | 0.82 | 19.0 | **1.97× faster** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | 1080p → 540p | lanczos  | 8.63 | 4.15 | 6.80 | 45.4 | **1.64× faster** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> on x86 hardware, Pillow-SIMD is typically 3–5× faster than vanilla PIL on resize, so the PIL column here overstates kornia's lead vs the best Python imaging baseline an x86 user would see.
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> Head-to-head ``Image`` API shootout against Pillow 12.2.0 and OpenCV 4.13.0 on the same Jetson, release build.
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | decode PNG | 26.1 | 18.6 | **7.41** | **2.5×** | **kornia** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | decode JPEG | 40.8 | 39.3 | 39.64 | 0.99× | **tied (libjpeg-turbo both)** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | resize 1080p→720p (Lanczos) | 43.6 | 7.36 | **1.67** | **4.4×** | **kornia** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | encode WebP (lossless) | 693.6 | 614.1 | **26.35** | **23.3×** | **kornia** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> PIL and cv2 here run libwebp's lossy path; kornia uses the pure-Rust ``image-webp`` crate which only does lossless and is unusually fast at it.
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | RGB→Lab | 6.5 | 10.1 | **1.55× win** |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | RGB→HSV | 1.5 | 1.4 | 0.91× | div-latency bound |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> | RGB→Luv | 5.3 | 4.6 | 0.87× | cbrt + 2 divides; near-parity |
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> rayon parallelism at the strip/row level on every multi-pass kernel
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks.md)

> "opencv": bench("opencv", lambda: (data.astype(np.float32) - mean_arr) / std_arr),
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks/bench_augmentations.py)

> data = np.random.randint(0, 256, (h, w, 3), dtype=np.uint8)
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/kornia-py/benchmarks/bench_augmentations.py)

> turbojpeg = { version = "1.4", optional = true }
>
> — [github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769…](https://github.com/kornia/kornia-rs/blob/093606bd2dc351f8d33be5bf85dfd6c769f40563/crates/kornia-io/Cargo.toml)

> while offering comparable performance to C++ wrapper-based libraries
>
> — [arxiv.org/html/2505.12425v1](https://arxiv.org/html/2505.12425v1)

> We test ajpegli , imagecodecs , imageio , jpeg4py , kornia-rs , OpenCV, Pillow, PyVips, scikit-image, simplejpeg , torchvision , and turbojpeg .
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

> Decoder Intel Zen 4 Zen 5 Axion Geo. mean simplejpeg
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

> opencv 55.3 ± 1.1 55.3\pm 1.1 54.4 ± 1.7 54.4\pm 1.7 103.0 ± 2.5 103.0\pm 2.5 82.1 ± 0.8 82.1\pm 0.8 1.31 × \times
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

> kornia 54.0 ± 1.0 54.0\pm 1.0 54.4 ± 0.7 54.4\pm 0.7 101.2 ± 1.2 101.2\pm 1.2 76.7 ± 1.0 76.7\pm 1.0 1.27 × \times
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

> Table 2: FODB-mixed DataLoader throughput in images/s at eight workers.
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

> kornia-rs 0.1.14 opencv-python-headless 5.0.0.93
>
> — [arxiv.org/html/2605.08731v3](https://arxiv.org/html/2605.08731v3)

</details>
