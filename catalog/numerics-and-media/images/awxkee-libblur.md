# libblur (SIMD Gaussian, stack and box blurs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR BSD-3-Clause` · 🟢 active

> Pure-Rust SIMD blur library whose Gaussian blur ran 2.1x to 4.2x faster than OpenCV's (up to 8.8x in fixed point) and stack blur 1.6x to 2.0x faster, in its author's unnamed-hardware tests.

| | |
|---|---|
| **Beats** | OpenCV GaussianBlur and stackBlur through the opencv crate, multithreaded; the README also says it is much faster than the image crate's blur but publishes no numbers for that |
| **Claimed result** | Gaussian, kernel 151, multithreaded, NEON / AVX: 3000x4000 RGB exact 49.40ms / 43.41ms, fixed point 26.68ms / 30.72ms, OpenCV 180.56ms / 182.44ms; 2828x4242 RGBA exact 65.13ms / 51.40ms, fixed point 33.99ms / 38.91ms, OpenCV 134.60ms / 185.30ms; 3000x4000 single plane exact 17.59ms / 15.51ms, fixed point 8.50ms / 11.45ms, OpenCV 74.73ms / 64.20ms. Stack blur, radius 77, NEON / SSE: RGB 4.95ms / 5.30ms vs OpenCV 8.43ms / 10.36ms; RGBA 4.97ms / 5.48ms vs 8.00ms / 8.55ms. Exact Gaussian is 2.1x to 4.2x, fixed point 4.0x to 8.8x and stack blur 1.6x to 2.0x faster than OpenCV (derived from page data). |
| **Workload** | Blurring 8-bit 3000x4000 RGB, 2828x4242 RGBA and 3000x4000 single-plane images, multithreaded: Gaussian with a 151-tap kernel, stack blur with radius 77 |
| **Metric** | time |
| **Measured** | 2024-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; SIMD paths for NEON, SSE, AVX/AVX-512 and SVE, partial WASM; MSRV 1.89 |
| **Install** | cargo add libblur |
| **Links** | [repository](https://github.com/awxkee/libblur) · [documentation](https://docs.rs/libblur) · [benchmark](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md) |

## Verdict

On 12-megapixel 8-bit images with a 151-wide kernel, libblur's exact Gaussian took 43 to 65 ms against 135 to 185 ms for OpenCV, 2.1x to 4.2x faster, and its fixed-point mode (1-3% error) 4.0x to 8.8x faster. Stack blur at radius 77 was 1.6x to 2.0x faster than OpenCV's. The machines, OpenCV version and build are not named, and the claim against the image crate is unquantified.

**Why tier C:** First-party; criterion benches that call OpenCV are in the repository, but the README names neither the NEON and AVX machines nor the OpenCV or rustc versions.

## Use it when

- Large-radius Gaussian or stack blurs on 8-bit images in Rust, where it beat OpenCV without a C++ dependency
- You can accept 1-3% error for roughly twice the speed of the exact Gaussian

## Skip it when

- You already use OpenCV for other processing and blur is not the bottleneck
- Small kernels: only 151-tap Gaussians and radius-77 stack blurs were published

## How it is fast

Separable convolutions with hand-written NEON, SSE/AVX and SVE kernels, an optional fixed-point path that works in integer arithmetic instead of floats, and row and column passes split across threads; stack, box and 'fast Gaussian' approximations run in O(1) per pixel regardless of radius.

## What it costs

- Fixed-point mode adds 1-3% error
- Stack and fast-Gaussian approximations are not true Gaussians and the README says they are unsuitable for analysis

## Problems with the evidence

- No CPU, OS, rustc or OpenCV version on the page for either the NEON or the x86 machine
- The claim of being much faster than the image crate's blur has no published numbers
- Gaussian numbers date from 2024 and the stack-blur table from 2025; the library has changed since

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Example comparison time for blurring image 3000x4000 RGB 8-bit in multithreaded mode with 151 kernel size.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> | libblur(Exact)      |  49.40ms   |  43.41ms  |  | libblur(FixedPoint) |  26.68ms   |  30.72ms  |  | OpenCV              |  180.56ms  | 182.44ms  |
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> Example comparison time for blurring image 2828x4242 RGBA 8-bit in multithreaded mode with 151 kernel size.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> | libblur(Exact)      |  65.13ms   |  51.40ms  | | libblur(FixedPoint) |  33.99ms   |  38.91ms  | | OpenCV              |  134.60ms  | 185.30ms  |
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> Example comparison time for blurring image 3000x4000 single plane 8-bit in multithreaded mode with 151 kernel size.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> | libblur(Exact)      |  17.59ms   |    15.51ms    | | libblur(FixedPoint) |   8.50ms   |    11.45ms    | | OpenCV              |  74.73ms   |    64.20ms    |
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> Example comparison time for blurring image 3000x4000 RGB 8-bit in multithreaded mode with 77 radius.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> | libblur |   4.95ms   |  5.30ms   | | OpenCV  |   8.43ms   |  10.36ms  |
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> | libblur |   4.97ms   |  5.48ms   | | OpenCV  |   8.00ms   |  8.55ms   |
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> approximation in fixed point adds 1-3% of error. However, it is about two times faster.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> Much faster than `image` default blur.
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/README.md)

> opencv::imgproc::gaussian_blur(
>
> — [github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daa…](https://github.com/awxkee/libblur/blob/15cce4695bcbb7517cde0ff3ba2fec008daad08d/app/benches/gauss/main.rs)

</details>
