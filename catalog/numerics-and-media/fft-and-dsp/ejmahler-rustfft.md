# RustFFT

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust FFT of any length; beat a non-SIMD FFTW build on Apple Silicon at large sizes, but there is no published comparison with a SIMD FFTW.

| | |
|---|---|
| **Beats** | FFTW3 (C), linked through the fftw crate; in both measured comparisons that crate's default source build compiled FFTW 3.3.8 with no SIMD configure flags |
| **Claimed result** | PhastFT's criterion charts, Apple M2, single-threaded forward transforms, FFTW_MEASURE runtime relative to RustFFT: f32 from 3.38 down to 2.31 and f64 from 1.98 down to 1.26 on the large-size charts; f64 from 0.71 to 1.48 on the small-size chart. The charts label sizes in bytes: the large-size charts cover 32,768 to 16,777,216 points, and on the small-size chart FFTW_MEASURE beats RustFFT for f64 from 64 to 2,048 points (derived from page data); astral4/fft-benchmark, M1, plan plus transform timed: f32 8388608 points FFTW 193.3 ms vs RustFFT 103.9 ms (1.86x); f64 1048576 points 20.08 ms vs 16.89 ms (1.19x); f32 4096 points FFTW 21.20 μs vs RustFFT 45.33 μs (FFTW 2.14x faster); f64 2048 points 12.54 μs vs 18.49 μs (FFTW 1.47x faster) (ratios derived from page data). The author's claim of "equivalent in speed to FFTW, or faster" gives no numbers. |
| **Workload** | Complex-to-complex power-of-two FFTs, forward (and inverse in the astral4 run), f32 and f64, single-threaded. PhastFT's suite: 64 to 16,777,216 points, criterion with fresh inputs, plans built outside timing, FFTW with ESTIMATE, MEASURE and MEASURE\|CONSERVE_MEMORY in separate processes. astral4: 8 to 8,388,608 points, divan medians, each iteration builds a fresh plan (FFTW_ESTIMATE) and runs one transform. |
| **Metric** | time (runtime relative to RustFFT in PhastFT's charts; divan median in astral4's tables) |
| **Hardware** | PhastFT charts: MacBook Air, Apple M2 (4 P + 4 E cores), 24 GB; astral4: M1 MacBook Pro |
| **OS** | macOS 26.4.1 (PhastFT charts); macOS (astral4) |
| **Toolchain** | astral4: rustc 1.80.0-nightly (2024-05-03), FFTW 3.3.8 built with Apple clang 15.0.0, fftw crate 0.8.0, RustFFT 6.2.0, lto = true; PhastFT charts: criterion 0.8, fftw crate 0.8.0, rustc version not stated |
| **Measured** | 2024-07-14 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Pure Rust; SIMD paths chosen at runtime for AVX/FMA and SSE4.1 on x86-64, always on for NEON on AArch64, and WASM SIMD with a feature |
| **Install** | cargo add rustfft |
| **Links** | [repository](https://github.com/ejmahler/RustFFT) · [documentation](https://docs.rs/rustfft) · [benchmark](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md) |

## Verdict

The author's 2020 claim that RustFFT is equivalent to or faster than FFTW at every size came with no published numbers. The two comparisons that publish numbers both ran on Apple Silicon against an FFTW built by the fftw crate without SIMD codelets. There, with planning outside the timed region, RustFFT was 2.3-3.4x faster for f32 and 1.26-1.98x faster for f64 from 32,768 points up, but FFTW_MEASURE was faster for f64 transforms of 64 to 2,048 points. Nothing published compares it with a SIMD-enabled FFTW or on x86.

**Why tier B:** Two runs not by RustFFT's author: an independent single-thread divan comparison with public code, rustc and clang versions and the machine named (but planning inside the timed loop), and PhastFT's criterion comparison, whose ratios are bar labels in published charts with public bench code and the machine stated. The author's own claim has no data.

## Use it when

- You want FFTs of any length without linking a C library or taking on FFTW's GPL
- You need many small transforms (up to a few thousand points), where its per-size kernels matched or beat FFTW in PhastFT's f32 runs
- You target AArch64 or WASM and would otherwise link an FFTW built without SIMD

## Skip it when

- You already link a SIMD-enabled FFTW or MKL and need its multi-threading or real/DCT transforms; nothing published shows RustFFT beating that
- Memory is tight for very large transforms: PhastFT allocated about 5x less in astral4's runs

## How it is fast

A planner picks per length among mixed-radix, Rader's, Bluestein's and Good-Thomas algorithms, with hand-written butterflies for small sizes, and switches at runtime to AVX/FMA, SSE, NEON or WASM SIMD implementations. Plans are cached and reused, so repeated transforms of one length pay planning once.

## What it costs

- Out-of-place algorithms with scratch buffers use more memory than in-place FFTs: 41.94 MB allocated for a 1M-point f32 transform in astral4's run
- No built-in multi-threading, real-to-complex transform (use realfft) or DCT (use rustdct)

## Problems with the evidence

- Both comparisons used the fftw crate's default `source` feature, whose build script runs FFTW's configure without --enable-sse2/--enable-avx/--enable-neon; FFTW's SIMD codelets are opt-in, so FFTW ran without SIMD while RustFFT used NEON.
- Both ran on Apple Silicon (M1 and M2); no x86 result with AVX, where the author made the 2020 claim, is published.
- astral4's bench builds a new plan inside every timed iteration for all libraries, so its small-size FFTW times (about 1.4 μs even at 8 points) are mostly FFTW_ESTIMATE planning.
- PhastFT's charts are by PhastFT's authors, who compete with RustFFT; the RustFFT and FFTW columns are their baseline series.
- The "faster than FFTW" sentence was in RustFFT's crate docs at the 5.0 release but is no longer in the README or lib.rs.
- The PhastFT charts quoted here were committed in May 2026 (PhastFT 0.4 era); astral4's tables date from July 2024 and RustFFT 6.2.0.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> I found that, at every single size I tested, RustFFT was either equivalent in speed to FFTW, or faster.
>
> — [users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-…](https://users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-fftw/53049)

> To make the comparison, I used the Fourier crate's very useful benchmarks, which compare the performance of RustFFT, Fourier, and FFTW.
>
> — [users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-…](https://users.rust-lang.org/t/rustfft-5-0-0-experimental-1-now-faster-than-fftw/53049)

> - [`fftw`](https://crates.io/crates/fftw) v0.8.0 (bindings to [FFTW](http://www.fftw.org) v3.3.8)
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> All measurements were taken on an M1 MacBook Pro with `rustc 1.80.0-nightly (d2d24e395 2024-05-03)`. FFTW was compiled with `Apple clang version 15.0.0 (clang-1500.0.40.1)`.
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 8388608 | 193.3 ms / 192.9 ms | **103.9 ms** / **103.6 ms** | 109.0 ms / 108.5 ms |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 1048576 | 20.08 ms / 19.62 ms | 16.89 ms / 16.86 ms | **15.10 ms** / **15.36 ms** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 4096 | 21.20 μs / 21.16 μs | 45.33 μs / 31.66 μs | **18.62 μs** / **18.87 μs** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 2048 | 12.54 μs / 12.74 μs | 18.49 μs / 18.45 μs | **11.66 μs / 11.91 μs** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 8 | 1.374 μs / 1.458 μs | 83.69 ns / 83.19 ns | **82.68 ns** / **69.33 ns** | 368 B | **32 B** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> | 1048576 | 14.20 ms / 13.13 ms | 12.49 ms / 12.58 ms | **10.21 ms** / **10.25 ms** | 41.94 MB | **8.388 MB** |
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/README.md)

> .bench_refs(|(planner, nums)| planner.plan_fft_forward(nums.len()).process(nums));
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/benches/rustfft.rs)

> Flag::DESTROYINPUT | Flag::ESTIMATE,
>
> — [github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29…](https://github.com/astral4/fft-benchmark/blob/ef25310e30b9a7e8368593eda1f29236d97ae3f0/benches/fftw.rs)

> Benchmarks were carried out on a MacBook Air with Apple M2 (4 P + 4 E cores; 24 GB memory; macOS 26.4.1)
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/README.md)

> Planning and reusable scratch/output allocation remain outside timing
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/benches/README.md)

> <!-- C2C Forward (f32): Runtime relative to RustFFT -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f32_15_24.svg)

> <!-- 3.38 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f32_15_24.svg)

> <!-- 2.31 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f32_15_24.svg)

> <!-- 1.98 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_15_24.svg)

> <!-- 1.26 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_15_24.svg)

> <!-- 0.71 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> <!-- 1.48 -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> <!-- FFTW Measure -->
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/assets/criterion_overlay_c2c_forward_f64_6_14.svg)

> fftw = "0.8.0"
>
> — [github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d…](https://github.com/smu160/PhastFT/blob/eb871aeeb821d032a509f693e5c7ba360e6d70b6/Cargo.toml)

> default = ["source"]
>
> — [github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa…](https://github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa9fb4/fftw/Cargo.toml)

> .arg("--with-pic") .arg("--enable-static") .arg("--disable-doc") .arg(format!("--prefix={}", out_dir.display())) .args(flags)
>
> — [github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa…](https://github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa9fb4/fftw-src/build.rs)

> build_fftw(&["--enable-single"], &out_src_dir, &out_dir);
>
> — [github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa…](https://github.com/rust-math/fftw/blob/496d3e0d8a13ad4f3d68c4c43d7db73cdcaa9fb4/fftw-src/build.rs)

> --enable-neon (single, double on aarch64)
>
> — [fftw.org/fftw3_doc/Installation-on-Unix.html](https://www.fftw.org/fftw3_doc/Installation-on-Unix.html)

> Enable various SIMD instruction sets.
>
> — [fftw.org/fftw3_doc/Installation-on-Unix.html](https://www.fftw.org/fftw3_doc/Installation-on-Unix.html)

</details>
