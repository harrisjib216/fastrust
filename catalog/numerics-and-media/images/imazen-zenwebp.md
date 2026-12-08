# zenwebp (pure-Rust WebP, lossy decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-only OR LicenseRef-Imazen-Commercial` · 🟢 active

> AGPL-licensed pure-Rust fork of image-webp; measured about 2x faster than image-webp in February 2026 and now reports lossy decoding 10-17% faster than C libwebp.

| | |
|---|---|
| **Beats** | image-webp 0.2, the pure-Rust WebP decoder the image crate uses by default (zenwebp's upstream); also C libwebp 1.6.0 |
| **Claimed result** | February 2026 README, lossy decode time relative to libwebp: zenwebp 1.28x, 1.22x and 1.67x slower vs image-webp 2.78x, 2.46x and 2.98x slower on CLIC2025 photos, screenshots and CID22, reported as zenwebp 2.2x, 2.0x and 1.8x faster than image-webp. December 2026 report (Ryzen 9 5900XT, rustc 1.100.0): decoding a 4000x3000 q75 photo into an RGBA buffer took 47.13 ms vs 52.95 ms for C libwebp 1.6.0 (-11.0%), down from 122.77 ms before that commit; the four 12 MP files ran -10.2% to -13.3% against libwebp in that RGBA mode and the committed gallery photos -13.1% to -16.7%. No December figure against image-webp; if image-webp were still 2.78x libwebp's time, zenwebp would now be about 3x faster than it (derived from page data) |
| **Workload** | February: decoding lossy WebP files encoded by libwebp at quality 75 from three corpora (CLIC2025 photos, screenshots, CID22), 10 iterations per image, as time relative to libwebp. December: decoding four 4000x3000 lossy WebP files (cwebp 1.6.0, q75/q85) and five committed gallery photos into caller-provided RGBA/RGB buffers and through the allocating APIs, 12 or 16 interleaved zenbench rounds, single-threaded on both sides. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 5900XT (Zen 3) for the December report; not stated for February |
| **Toolchain** | rustc 1.100.0 (2026-11-09), default features, runtime SIMD dispatch without target-cpu=native, zenwebp 0.5.0 against libwebp 1.6.0 (December); image-webp 0.2 with rustc not stated (February) |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-04 |
| **Platforms** | x86/x86_64 (SSE2, SSE4.1, AVX2), aarch64 (NEON) and wasm32 (SIMD128) with runtime CPU detection; no_std with alloc; MSRV 1.93 |
| **Install** | cargo add zenwebp |
| **Links** | [repository](https://github.com/imazen/zenwebp) · [documentation](https://docs.rs/zenwebp) · [benchmark](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md) |

## Verdict

zenwebp very likely decodes lossy WebP well ahead of image-webp: in February 2026 its README measured it 1.8x to 2.2x faster, and its December report puts it 10% to 17% ahead of C libwebp 1.6.0, which image-webp's own README says it at best matches. But the only head-to-head with image-webp is ten months old, was removed from the README in March, and predates the rewrite behind the libwebp lead; every number is first-party, and the README's own decoder table has not caught up with the December report.

**Why tier C:** First-party throughout. The December report states the CPU, rustc version and flags and its gallery fixtures are committed with a zenbench harness, but it does not name the harness, its 12 MP witness files are not in the repository, and it compares only against libwebp. The February image-webp comparison used a public example program but stated no hardware or toolchain.

## Use it when

- You decode lossy WebP in Rust, want no C dependency and no unsafe code in the crate, and the AGPL or a commercial licence works for you.
- You also need lossy encoding, animation or metadata editing, which zenwebp implements and image-webp only partly does.

## Skip it when

- You cannot accept AGPL-3.0 and do not want to buy a commercial licence: image-webp (MIT OR Apache-2.0) is the permissive default, and zenwebp 0.1-0.3 were MIT OR Apache-2.0 but predate the speed work.
- Encoding speed matters most: the README lists the lossy encoder 1.32x to 1.35x against libwebp, with no claim that it is faster.
- WebP decoding is not a measured bottleneck; the image crate's default is a smaller, simpler dependency.

## How it is fast

It keeps image-webp's safe-Rust design but adds explicit SIMD kernels (SSE2/SSE4.1/AVX2, NEON, SIMD128) through the archmage safe-intrinsics crates with runtime dispatch, where image-webp relies on auto-vectorization. The December rewrite decodes straight into the caller's buffer without intermediate frames or padding allocations, keeps the boolean decoder in registers with lzcnt/BMI2 normalization, stores coefficients as i16, and uses 256-bit AVX2 fancy upsampling, YUV-to-RGB conversion and loop filtering.

## What it costs

- Licensed AGPL-3.0-only or under a paid Imazen commercial licence (with a $1 startup tier), not MIT/Apache like image-webp; AGPL obligations can reach network services that use it.
- The crate forbids unsafe code, but its SIMD comes from archmage, whose #[arcane] macro generates unsafe blocks to call intrinsics; image-webp and its dependencies contain no unsafe at all.
- A much larger codebase and dependency tree than image-webp (more attack surface to audit), pre-1.0, with MSRV 1.93.

## Problems with the evidence

- No current comparison with image-webp exists: the February table was replaced by a credits paragraph in March 2026, and the December report compares only against libwebp.
- The February table gave no hardware or rustc version, encoded its test files with libwebp through webpx, and averaged only 10 iterations per image.
- The December report's 'before' column has zenwebp at 122.77 ms against libwebp's 52.95 ms on the 12 MP photo, about 2.3x slower (derived from page data), so the lead over libwebp rests on one commit from 2026-12-02 on one machine.
- The README's decoder table, unchanged since March 2026, still lists ratios of 1.06x to 1.15x against libwebp without saying which side is faster, so the project's own summary and its latest report disagree.
- The report does not name its harness. The committed gallery bench times libwebp through the webp crate, whose lockfile entry links libwebp-sys 0.9.6 rather than the libwebp 1.6.0 the report names, and zenwebp decodes to RGBA while the webp crate decodes opaque images to RGB.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-05</summary>

> | Corpus | Images | Megapixels | zenwebp | image-webp | zenwebp speedup |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> | CLIC2025 | 15 | 42.6 | 1.28x slower | 2.78x slower | **2.2x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> | Screenshots | 9 | 64.4 | 1.22x slower | 2.46x slower | **2.0x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> | CID22 | 15 | 3.9 | 1.67x slower | 2.98x slower | **1.8x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> *All ratios vs libwebp (C). Lower is better. zenwebp consistently ~2x faster than image-webp.*
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> let iterations = 10;
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/examples/comprehensive_benchmark.rs)

> let webp_data = webpx::EncoderConfig::with_preset(webpx::Preset::Default, 75.0)
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/examples/comprehensive_benchmark.rs)

> However, our SIMD acceleration depends on the `archmage` crate, whose `#[arcane]` proc macro generates `unsafe` blocks internally (to call CPU intrinsics).
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> Both this crate and all of its dependencies currently contain no unsafe code.
>
> — [github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0…](https://github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0c7be20c6c/README.md)

> Peer: C `libwebp v1.6.0` (SSE2/SSE4.1 VP8 DSP, AVX2 VP8L DSP).
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> Toolchain: `rustc 1.100.0 (0ef1bc386 2026-11-09)`, default features, no `-C target-cpu=native`.
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> Host: AMD Ryzen 9 5900XT (Zen 3, AVX2+FMA+BMI2).
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> Four 4000x3000 lossy WebP witnesses encoded with `cwebp 1.6.0` (`-q 75` / `-q 85`).
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `photo-4000-q75` (663 KB) | 122.77 ms | **47.13 ±0.22 ms** | 52.95 ±0.15 ms | **2.60x** (-61.6%) | **-11.0%** | 0/12 |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `screen-4000-q75` (494 KB) | 106.89 ms | **35.16 ±0.40 ms** | 39.14 ±0.07 ms | **3.04x** (-67.1%) | **-10.2%** | 0/12 |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `map-4000-q75` (1.1 MB) | 136.93 ms | **58.00 ±0.14 ms** | 66.88 ±0.14 ms | **2.36x** (-57.6%) | **-13.3%** | 1/12 |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `gallery-3` (1280x720) | 10.887 ms | **8.275 ±0.026 ms** | 9.936 ±0.070 ms | **-16.7%** | **8.223** / 9.899 ms (**-16.9%**) |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `gallery-5` (1024x752) | 5.463 ms | **4.172 ±0.024 ms** | 4.803 ±0.016 ms | **-13.1%** | **4.146** / 4.808 ms (**-13.8%**) |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> Decoding speed is generally in the range of **70-100%** of the speed of libwebp.
>
> — [github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0…](https://github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0c7be20c6c/README.md)

> | Photos (CLIC2025, 2K) | 1.09–1.12x |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> | m4 (default) | 1.35x | 1.01x |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> No C dependencies, `#![forbid(unsafe_code)]`, and `no_std`-compatible (just `alloc`).
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> if you don't need lossy encoding, animation, or SIMD, their crate is a smaller, simpler dependency.
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> **AGPL v3** — Free and open. Share your source if you distribute.
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> Versions 0.1.x–0.3.x of zenwebp were MIT OR Apache-2.0.
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/README.md)

> b.iter(move || black_box(webp::Decoder::new(black_box(bytes)).decode().unwrap()))
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benches/support/gallery.rs)

> name = "webp" version = "0.3.1"
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/Cargo.lock)

> "libwebp-sys 0.9.6",
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/Cargo.lock)

</details>
