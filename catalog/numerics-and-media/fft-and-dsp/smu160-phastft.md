# PhastFT

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> In-place, low-memory power-of-two FFT in safe Rust; up to 1.9x faster than RustFFT on large transforms only when given multiple threads.

| | |
|---|---|
| **Beats** | RustFFT (single-threaded; it has no threading of its own), with FFTW3 through the fftw crate as a second series |
| **Claimed result** | PhastFT's charts, Apple M2, forward C2C, runtime relative to RustFFT: multi-threaded PhastFT, f64 large sizes 0.98 down to 0.53 and back to 0.64, f32 large sizes 1.02 down to 0.50; single-threaded PhastFT, f64 large sizes 0.97 to 1.19, f32 small sizes 1.08 down to 0.70, f64 small sizes 1.16 down to 0.73. The charts label sizes in bytes; in points, the large-size charts cover 32,768 to 16,777,216, the multi-threaded f64 low of 0.53 is at 262,144 and 524,288 points, and the single-threaded lows of 0.70 and 0.73 are at 1,024 (f32) and 512 (f64) points (derived from page data); astral4/fft-benchmark, M1, PhastFT 0.2.1 single-threaded, plan plus transform timed: f32 1024 points 4.749 μs vs RustFFT 7.707 μs (1.62x); f64 2048 points 11.66 μs vs 18.49 μs (1.59x); f64 1048576 points 15.10 ms vs 16.89 ms (1.12x); f64 8388608 points 169.6 ms vs RustFFT 149.3 ms (RustFFT 1.14x faster) (ratios derived from page data) |
| **Workload** | Complex-to-complex power-of-two FFTs in split real/imaginary arrays, forward and inverse, f32 and f64, 64 to 16,777,216 points; criterion with fresh seeded inputs, plans and scratch built outside timing; PhastFT with and without its default `parallel` feature (rayon), RustFFT single-threaded, FFTW single-threaded with ESTIMATE, MEASURE and MEASURE\|CONSERVE_MEMORY. |
| **Metric** | time (runtime relative to RustFFT's median, from chart bar labels) |
| **Hardware** | MacBook Air, Apple M2 (4 P + 4 E cores), 24 GB |
| **OS** | macOS 26.4.1 |
| **Toolchain** | criterion 0.8, RustFFT through the bench's dev-dependencies, fftw crate 0.8.0 (FFTW built from source without SIMD flags); rustc version not stated (crate MSRV 1.89) |
| **Measured** | 2026-06-07 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Pure safe Rust; SSE4.2, AVX2, NEON and WASM SIMD chosen at runtime through fearless_simd; multi-threading through rayon with the default parallel feature |
| **Install** | cargo add phastft |
| **Links** | [repository](https://github.com/smu160/PhastFT) · [documentation](https://docs.rs/phastft) · [benchmark](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/benches/README.md) |

## Verdict

PhastFT's headline charts run it multi-threaded against single-threaded RustFFT; there it is up to 1.9x faster for f64 and 2x for f32 from about 65,536 points. Run on one thread, its own charts show it 5-19% slower than RustFFT for f64 transforms of 65,536 points and up and about even to 13% slower for f32, with wins of up to 1.4x only at mid sizes (around 512-1,024 points). It is power-of-two only on its fast path, while it uses up to 5x less memory.

**Why tier C:** First-party: ratios are bar labels in published criterion charts, with public bench code and the machine and OS stated but no rustc version. An older independent single-thread run (PhastFT 0.2.1, M1) with public code and toolchain broadly agrees on mid sizes.

## Use it when

- Very large power-of-two transforms (hundreds of thousands of points and up) on a multi-core machine, where its rayon parallelism gave up to 1.9x over RustFFT
- Memory is the constraint: it works in place and allocated about a fifth of RustFFT's memory in the independent run
- Your data is already in separate real and imaginary arrays, or you want no unsafe code

## Skip it when

- You run one transform per core or otherwise single-threaded at large sizes, where RustFFT was up to 19% faster for f64
- Small transforms (64 points and below) or non-power-of-two lengths: RustFFT has dedicated kernels, and PhastFT's Bluestein path is slower
- You need FFTW-style real-to-real or DCT transforms

## How it is fast

An in-place radix-2^2 decimation-in-time Cooley-Tukey FFT on split real/imaginary arrays, preceded by a cache-optimal CO-BRAVO bit reversal. The recursion is cache-oblivious and parallelises with rayon, switching to loops at L1 size, and large plans generate twiddles on the fly to cut memory traffic. The split layout suits SIMD fused multiply-adds, and working in place keeps the footprint near the input size.

## What it costs

- The fast path is power-of-two only; other lengths go through Bluestein's algorithm with an internal convolution buffer
- Split real/imaginary layout; interleaved Complex input needs the complex-nums feature and a conversion
- Pre-1.0 API that changed across 0.2, 0.3 and 0.4

## Problems with the evidence

- The headline README charts compare multi-threaded PhastFT with RustFFT and FFTW running on one thread; the single-threaded charts are only in the benches README.
- The chart numbers are bar labels in SVGs; the x axis is input size in bytes, not points.
- The FFTW series uses the fftw crate's default source build, which configures FFTW without SIMD, so FFTW's showing (1.26x to 3.88x slower than RustFFT on the large-size charts) understates a SIMD FFTW.
- All published runs are on Apple Silicon (M2, and M1 in the independent run); no x86 results.
- The independent astral4 run used PhastFT 0.2.1, which needed nightly portable SIMD, in July 2024, and timed plan creation along with each transform for both libraries.
- The author of the competing fastfft crate timed PhastFT 0.4.1 single-threaded through its interleaved complex-number API, deinterleaving and allocating on every call, on an AMD Ryzen 7 7840HS in October 2026: across 20 power-of-two lengths it ran at 0.31x to 0.32x RustFFT 6.4.1's speed (geometric mean), and at 1,048,576 f32 points took 5.27 ms against 2.91 ms; PhastFT's split-array API, which its own charts use, was not measured.

## Evidence

<details>
<summary>34 quotes from the sources, checked 2026-12-10</summary>

> Performance competitive with other Rust implementations in a single thread, and much faster when multi-threaded
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> The plots below show PhastFT with the `parallel` feature enabled (multi-threaded) against RustFFT and FFTW3.
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> Benchmarks were carried out on a MacBook Air with Apple M2 (4 P + 4 E cores; 24 GB memory; macOS 26.4.1)
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> Higher performance for small sizes thanks to dedicated handwritten kernels for each size
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> Up to 4x lower memory usage, letting you use laptops or cheaper cloud instances for large FFTs
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> These are the single-threaded cross-library overlays: PhastFT runs on one thread (without the `parallel` feature) against RustFFT and FFTW3.
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/benches/README.md)

> Planning and reusable scratch/output allocation remain outside timing
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/benches/README.md)

> <!-- C2C Forward (f64): Runtime relative to RustFFT -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f64_15_24.svg)

> <!-- 0.98 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f64_15_24.svg)

> <!-- 0.53 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f64_15_24.svg)

> <!-- 0.64 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f64_15_24.svg)

> <!-- 1.02 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f32_15_24.svg)

> <!-- 0.50 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_phastft_parallel_c2c_forward_f32_15_24.svg)

> <!-- 0.97 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_15_24.svg)

> <!-- 1.19 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_15_24.svg)

> <!-- 1.08 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f32_6_14.svg)

> <!-- 0.70 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f32_6_14.svg)

> <!-- 1.16 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> <!-- 0.73 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> <!-- Input size -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> ax.set_xlabel("Input size (bytes)")
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/benches/plot_criterion_overlay.py)

> - [`phastft`](https://crates.io/crates/phastft) v0.2.1
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 1024 | 7.291 μs / 7.374 μs | 7.707 μs / 7.624 μs | **4.749 μs** / **4.832 μs** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 2048 | 12.54 μs / 12.74 μs | 18.49 μs / 18.45 μs | **11.66 μs / 11.91 μs** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 1048576 | 20.08 ms / 19.62 ms | 16.89 ms / 16.86 ms | **15.10 ms** / **15.36 ms** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 8388608 | 217.3 ms / 215.3 ms | **149.3 ms** / **150.5 ms** | 169.6 ms / 169.6 ms |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> Benchmarked code does not contain multi-threading; computations are performed on a single thread.
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> .arg("--with-pic") .arg("--enable-static") .arg("--disable-doc") .arg(format!("--prefix={}", out_dir.display())) .args(flags)
>
> — [github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa…](https://github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa9fb4/fftw-src/build.rs)

> | f32 forward | 20 | 1.260× | 1.000× | 0.782× | 0.310× |
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

> | f64 forward | 20 | 1.332× | 1.000× | 0.987× | 0.320× |
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

> - RustFFT 6.4.1: automatic SIMD planner; preallocated scratch; `process_with_scratch`.
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

> - PhastFT 0.4.1: `complex-nums` interleaved API with reused `PlannerDit32/64`; `parallel` disabled. Each timed call deinterleaves into two temporary vectors, transforms, allocates a complex vector to recombine, and copies the result back. Allocation, conversion, copy and deallocation are included.
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

> - CPU: AMD Ryzen 7 7840HS w/ Radeon 780M Graphics; host `mini-ryzen`; CPU 2, siblings `2,10`.
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

> | 1,048,576 | 1,896,047.000 | 2,907,500.000 | 4,937,470.000 | 5,273,265.000 |
>
> — [github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573…](https://github.com/inhesrom/fastfft/blob/9936530f9e835889eaa1243b99bdc8b573e5a63b/docs/benchmarks/2026-10-16-mini-ryzen-four-library-comparison/summary.md)

</details>
