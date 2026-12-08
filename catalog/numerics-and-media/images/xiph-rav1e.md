# rav1e (AV1 encoder, used for AVIF through ravif and the image crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust, with x86_64 and aarch64 assembly built by NASM when the asm feature is on` · `BSD-2-Clause` · 🟢 active

> Rust AV1 encoder billed as "the fastest"; a third-party AVIF test found it about 2.5x slower than libaom and 5x slower than SVT-AV1 at matched quality.

| | |
|---|---|
| **Beats** | libaom, the AV1 reference encoder in C (AOM 3.3.0 in the cited AVIF test), and SVT-AV1 |
| **Claimed result** | rav1e README: "The fastest and safest AV1 encoder." libheif AVIF test at about 40 dB and 400 kB: SVT-AV1 about 2x as fast as AOM and 5x as fast as rav1e, so rav1e 0.5.0 is about 2.5x slower than libaom 3.3.0 (derived from page data). At maximum speed settings, AOM was fastest |
| **Workload** | Encoding one 4288x2848 photo to AVIF with each encoder at the speed setting whose rate-distortion curve passes closest to 40 dB PSNR (luma) at 400 kB, plus each encoder's fastest setting; encoding time in seconds. |
| **Metric** | time |
| **Hardware** | Intel i7-4770K @ 3.50 GHz |
| **Toolchain** | Encoders driven through libheif (heif-enc); rav1e 0.5.0, AOM 3.3.0, SVT-AV1 1.2.1; build flags and thread counts not stated |
| **Measured** | 2022-10-14 |
| **Last commit** | 2026-09-01 |
| **Platforms** | All Rust targets; hand-written assembly on x86_64 (SSE through AVX-512) and aarch64 |
| **Install** | cargo add rav1e (for AVIF, cargo add ravif, or the image crate's avif feature) |
| **Links** | [repository](https://github.com/xiph/rav1e) · [documentation](https://docs.rs/rav1e) · [benchmark](https://github.com/strukturag/libheif/wiki/AVIF-Encoder-Benchmark) |

## Verdict

rav1e's README calls it "the fastest and safest AV1 encoder" and pitches it for cases where libaom is too slow, but the only text-level third-party comparison found has it slower than libaom: at matched quality and size on an AVIF still image, SVT-AV1 was about 2x as fast as AOM and 5x as fast as rav1e 0.5.0, and AOM had the fastest top speed. A newer video dataset (mendevi) also concludes SVT-AV1 is significantly faster than rav1e.

**Why tier B:** Independent of rav1e's authors: a libheif maintainer's benchmark with encoder versions, CPU and test image stated, but the ratios are approximate readings of charts on a single image.

## Use it when

- You want a memory-safe AV1 or AVIF encoder you can build with Cargo, with no C toolchain beyond optional NASM.
- You encode AVIF through ravif or the image crate and accept slower encodes than libaom or SVT-AV1.

## Skip it when

- Encode speed is the priority: SVT-AV1 or libaom (through libavif or FFmpeg bindings) was faster at matched quality in the published tests.
- You use the image crate's avif feature without its nasm feature: image depends on ravif with default features off, so rav1e's assembly is off unless you enable it.

## How it is fast

rav1e is written in Rust with hand-written assembly kernels (SSE, AVX2 and AVX-512 on x86_64, NEON on aarch64) for transforms, prediction, motion compensation and filters, tile-based multithreading, and 11 speed presets that trade rate-distortion search for time. Its README notes a further 11-13% from building with target-cpu=native or x86-64-v3.

## What it costs

- Slower than C/C++ AV1 encoders at similar quality in the published comparisons.
- Full speed needs NASM at build time and the asm feature.

## Problems with the evidence

- The libheif test is from October 2022 with rav1e 0.5.0, libaom 3.3.0 and SVT-AV1 1.2.1; rav1e is now at 0.8, and all three encoders have changed since.
- One still image, one operating point and an older 4-core CPU; the 2x and 5x are the author's summary of charts, not tabulated timings, and thread settings are not stated.
- The mendevi video dataset reports its comparison in charts only; its text conclusion compares rav1e with SVT-AV1, not with libaom.
- rav1e publishes no benchmark numbers behind its "fastest" claim.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> The fastest and safest AV1 encoder.
>
> — [github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092…](https://github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092/README.md)

> in its current form it is most suitable for cases where libaom (the reference encoder) is too slow.
>
> — [github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092…](https://github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092/README.md)

> The rust compiler can produce a binary that is about 11%-13% faster if it can use `avx2`, `bmi1`, `bmi2`, `fma`, `lzcnt` and `popcnt` in the general code
>
> — [github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092…](https://github.com/xiph/rav1e/blob/31435de9d76fddd38f6dcc31d4014574cebb2092/README.md)

> It shows that the SVT-AV1 at this operating point is about 2x as fast as AOM and 5x as fast as Rav1e.
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> the RD-curve passes as close to the point 40 dB @ 400 kB as possible.
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> We see that the fastest speeds can be obtained with AOM, but at a slightly lower quality than SVT-AV1.
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> * AOM v3.3.0 * SVT-AV1 v1.2.1 * Rav1e v0.5.0
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> All tests were run on an i7-4770K @3.50 GHz.
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> Resolution of this image is 4288x2848 pixels.
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> ![221014-avif-speed]
>
> — [raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benc…](https://raw.githubusercontent.com/wiki/strukturag/libheif/AVIF-Encoder-Benchmark.md)

> libvstav1 is significantly faster than librav1e! This difference is even more pronounced at higher throughput rates.
>
> — [mendevi.readthedocs.io/1.3.5/dataset/explore/svtav1_vs_rav1e_vs_aom…](https://mendevi.readthedocs.io/1.3.5/dataset/explore/svtav1_vs_rav1e_vs_aom.html)

> ravif = { version = "0.13", default-features = false, optional = true }
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> nasm = ["ravif?/asm"] # Enables use of nasm by rav1e (requires nasm to be installed)
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

</details>
