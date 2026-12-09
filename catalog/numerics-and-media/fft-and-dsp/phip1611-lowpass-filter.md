# lowpass-filter (first-order low-pass filter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> no_std first-order low-pass filter; 1.3-1.5x biquad's throughput per sample and 1.4-6.2x on slices (up to 9x with SIMD) in its own benchmarks.

| | |
|---|---|
| **Beats** | The biquad crate's DirectForm2Transposed filter configured as Type::SinglePoleLowPass |
| **Claimed result** | Single-precision throughput in million samples/s, run / run_slice / run_slice (simd) / biquad: EPYC 9634 default 603 / 1503 / 2192 / 394; Ryzen 7 7840U native 823 / 3160 / 4893 / 548; Raspberry Pi 4 187 / 215 / 492 / 143; README summary 1.3-1.5x per sample and 1.4-6.2x with slices, up to 9x with simd |
| **Workload** | Filter one second of audio (44100 samples) with a fresh filter, f32 and f64 |
| **Metric** | Million samples per second |
| **Hardware** | AMD EPYC 9634; AMD Ryzen 7 7840U; Raspberry Pi 4 (Cortex-A72) |
| **Toolchain** | Rust 1.99; default target CPU and -C target-cpu=native |
| **Last commit** | 2026-12-01 |
| **Platforms** | no_std; any Rust target |
| **Install** | cargo add lowpass-filter (features = ["simd"] for explicit SIMD) |
| **Links** | [repository](https://github.com/phip1611/lowpass-filter) · [documentation](https://docs.rs/lowpass-filter) · [benchmark](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md) |

## Verdict

For the same first-order low-pass, the README table has lowpass-filter at 603 vs 394 million f32 samples per second per sample on an EPYC 9634 and 1503 vs 394 with its slice API, reaching 4893 vs 548 on a Ryzen 7840U with target-cpu=native and the simd feature. The Criterion harness is in the repository, uses fresh copies of the input per iteration and puts biquad in the same loop. Part of the lead is structural: biquad runs a full second-order section one sample at a time, and the README says biquad remains the better choice for steeper or other filter types.

**Why tier A:** Criterion benchmarks in the repository, Rust 1.99 and the three CPUs stated, build modes explained; first-party.

## Use it when

- Smoothing audio or sensor streams with a simple 6 dB/octave low-pass
- Processing whole buffers where run_slice can vectorise

## Skip it when

- You need steeper roll-off or high-pass, band-pass or EQ filters: use biquad

## How it is fast

A single-pole recurrence needs one multiply-add per sample instead of a biquad's five, and run_slice restructures the recurrence so the compiler or the wide crate can vectorise it.

## What it costs

- First-order only (6 dB/octave)
- The simd feature adds the wide dependency and an MSRV of Rust 1.89

## Problems with the evidence

- First-party numbers
- biquad computes a full second-order section, so it does more arithmetic per sample

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured with Rust 1.99, filtering one second of audio (44100 samples) with a fresh filter.
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> | AMD EPYC 9634, default            |   603 |        1503 |                 2192 |      394 |
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> | AMD Ryzen 7 7840U, native         |   823 |        3160 |                 4893 |      548 |
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> | Raspberry Pi 4 (Cortex-A72)       |   187 |         215 |                  492 |      143 |
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> 1.3-1.5x throughput with per-sample processing (`run`) and 1.4-6.2x with slice processing (`run_slice`), depending on the CPU, the sample type, and the enabled CPU features, as `biquad` processes samples strictly one at a time. With the `simd` feature, it is up to 9x.
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> `biquad` is the better choice for sharp frequency separation or other filter types
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/README.md)

> DirectForm2Transposed::<$t>::new(coeffs)
>
> — [github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9…](https://github.com/phip1611/lowpass-filter/blob/33c93ab903f8026cf56190434a9514777cda7049/benches/lowpass.rs)

</details>
