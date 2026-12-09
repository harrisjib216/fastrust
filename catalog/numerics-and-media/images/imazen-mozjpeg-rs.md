# mozjpeg-rs (safe Rust port of the mozjpeg encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Safe Rust mozjpeg encoder with byte-identical output; 6% faster than C with trellis on one synthetic image, 4.6x slower without it.

| | |
|---|---|
| **Beats** | C mozjpeg through mozjpeg-sys 2.2 (the encoder the mozjpeg crate wraps) |
| **Claimed result** | README: Trellis (AC + DC) 197 ms Rust vs 210 ms C mozjpeg, "**6% faster**"; Baseline (huffman opt) 42 ms vs 9 ms, "4.6x slower". Trellis modes also make files 0.05% to 0.47% smaller at Q95 to Q75 on CID22 (Baseline+Trellis). |
| **Workload** | Encode one synthetic 2048x2048 RGB image (gradients plus a periodic noise term) 30 times with each encoder, 4:2:0, trellis AC+DC or baseline with optimized Huffman tables; mean time per encode. |
| **Metric** | time per encode (mean of 30) |
| **Toolchain** | cargo test --release (rustc version not stated); AVX2 or NEON |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; SIMD on x86_64 (AVX2) and aarch64 (NEON); forbid(unsafe_code) |
| **Install** | cargo add mozjpeg-rs |
| **Links** | [repository](https://github.com/imazen/mozjpeg-rs) · [documentation](https://docs.rs/mozjpeg-rs) · [benchmark](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md) |

## Verdict

The headline "6% faster" than C mozjpeg is one configuration (trellis quantization on AC and DC) on one synthetic 2048x2048 gradient image: 197 ms against 210 ms. In the same table baseline Huffman-optimized encoding is 4.6x slower (42 ms against 9 ms), which the README states plainly. No CPU, OS or compiler is given, and the image is generated noise-and-gradient, not photographs.

**Why tier C:** First-party, reproducible with a committed test that times both encoders in one process, but no hardware or toolchain is stated and the input is synthetic.

## Use it when

- You want mozjpeg-quality JPEG encoding (trellis quantization) without a C toolchain or unsafe code
- You need byte-for-byte parity with C mozjpeg output in baseline and progressive modes

## Skip it when

- You encode with baseline settings and speed matters: C mozjpeg (or libjpeg-turbo) was 4.6x faster
- You need decoding too; this is an encoder only

## How it is fast

The trellis quantization search, which dominates mozjpeg's time at its quality settings, is written with safe SIMD (archmage) for AVX2 and NEON, which in this test outran C mozjpeg's mostly scalar trellis code. Baseline encoding is bound by Huffman entropy coding, where C mozjpeg inherits libjpeg-turbo's hand-tuned SIMD and this port is behind.

## What it costs

- Encoder only; no arithmetic coding or multipass trellis
- Baseline entropy coding is markedly slower than C

## Problems with the evidence

- One synthetic image, one size, no CPU stated; timings added in February 2026
- The 6% margin is within what a different CPU or compiler could reverse
- First-party; no independent benchmark found

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on 2048x2048 image (4 megapixels), 30 iterations, release mode with AVX2/NEON:
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> | Trellis (AC + DC) | 197 ms | 210 ms | **6% faster** | | Baseline (huffman opt) | 42 ms | 9 ms | 4.6x slower |
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> **With trellis quantization (recommended for quality), Rust is faster than C mozjpeg.** Baseline-only encoding is slower due to entropy coding; future releases will address this gap.
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> | Baseline+Trellis | 75 | -0.47% | 1.26% |
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> Tested on CID22 corpus (validation subset), 4:2:0 subsampling, exact color match (default). Positive delta = Rust files are larger.
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> | Baseline+Trellis | 95 | -0.05% | 0.64% |
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> - Maximum baseline encoding speed (hand-tuned SIMD entropy coding)
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/README.md)

> let noise = ((x * 7 + y * 13) % 50) as u8;
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/tests/bench_2k.rs)

> let iterations = 30u32;
>
> — [github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28…](https://github.com/imazen/mozjpeg-rs/blob/93c4b85d7cb008ba9994fa28fba080c28a385aa6/tests/bench_2k.rs)

</details>
