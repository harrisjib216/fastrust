# yfft (small power-of-two FFT kernels, nightly x86 intrinsics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> 2017 FFT library that beat RustFFT 3 by about 2-3x in a 2020 chart, a lead current AVX-enabled RustFFT has erased; unmaintained and nightly-only.

| | |
|---|---|
| **Beats** | RustFFT 3.0.1 (and FFTW 3.3.8 in the same chart) |
| **Claimed result** | Chart only; read from the Ryzen 5 3400G panel (derived from page data): size 512 about 22,600 MFLOPS yFFT+FMA vs about 9,500 RustFFT 3.0.1 and about 36,000 FFTW 3.3.8; size 8 about 6,000 vs about 12,800 for RustFFT (derived from page data) |
| **Workload** | Single-precision 1D complex FFTs of power-of-two sizes 2 to 16384 |
| **Metric** | MFLOPS (higher is better) |
| **Hardware** | Ryzen 5 3400G 4.2GHz and Core i5 Skylake 2.9GHz (from the chart titles) |
| **Toolchain** | nightly Rust with RUSTFLAGS -Ctarget-feature=+avx,+sse3 for the AVX kernels |
| **Measured** | 2020-01 |
| **Last commit** | 2020-12-21 |
| **Platforms** | x86/x86_64 with nightly Rust; other targets fall back to slow paths |
| **Install** | cargo add yfft (nightly toolchain required) |
| **Links** | [repository](https://github.com/yvt/yfft-rs) · [documentation](https://docs.rs/yfft) · [benchmark](https://github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20b/README.md) |

## Verdict

yfft's only benchmark is a chart that compares it with RustFFT 3.0.1 on a Ryzen 5 3400G. There it reaches roughly 2-3x RustFFT 3's MFLOPS from size 32 upward while staying below FFTW at nearly every size, and RustFFT is faster at size 8. That baseline is gone: RustFFT 5 added AVX kernels in 2021 and its author reported matching or beating FFTW at every size tested, so the chart's advantage no longer applies to current RustFFT. The author says the library is not actively maintained, needs a nightly compiler, has no runtime CPU detection and relies on a lot of unsafe code.

**Why tier D:** Chart image only; versions are listed in the chart but no harness, flags or numeric output.

## Use it when

- Rarely: only for legacy code already built on it

## Skip it when

- Almost always: RustFFT 6 (stable, AVX/NEON with runtime detection) or FFTW bindings

## How it is fast

Hand-written SSE/AVX/FMA radix kernels specialised for small power-of-two single-precision sizes, with an optional swizzled output order that skips the bit-reversal pass.

## What it costs

- Only 1D, small power-of-two, f32 transforms are fast

## Problems with the evidence

- Compared with RustFFT 3.0.1, which predates RustFFT's AVX code path
- Chart-only results
- Requires nightly and compile-time target features

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Simple FFT library written purely in Rust. Requires a Nightly Rust compiler for x86 intrinsics.
>
> — [github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20…](https://github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20b/README.md)

> This library was written in 2017 for internal use (specifically, real-time game audio processing) and is not actively maintained anymore.
>
> — [github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20…](https://github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20b/README.md)

> - It does not support detecting processor features at runtime.
>
> — [github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20…](https://github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20b/README.md)

> export RUSTFLAGS='-Ctarget-feature=+avx,+sse3'
>
> — [github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20…](https://github.com/yvt/yfft-rs/blob/2ba9934e9a3213a528e7ba4573fe08b96609d20b/README.md)

> I found that, at every single size I tested, RustFFT was either equivalent in speed to FFTW, or faster.
>
> — [users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-…](https://users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-fftw/53049)

</details>
