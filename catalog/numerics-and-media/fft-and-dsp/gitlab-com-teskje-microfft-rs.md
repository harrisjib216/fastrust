# microfft (no_std FFT for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Allocation-free, table-driven radix-2 FFT for microcontrollers; fewer cycles than the Fourier crate on a Cortex-M4, by 8.5x at 4 points and 1.08x at 512.

| | |
|---|---|
| **Beats** | The fourier crate built for no_std (in 2020 the only other Rust FFT with no_std support); RustFFT itself needs std |
| **Claimed result** | CPU cycles, STM32F3DISCOVERY (Cortex-M4F), microfft CFFT vs Fourier CFFT: 4 points 66 vs 564; 256 points 37,477 vs 42,724; 512 points 89,804 vs 97,380; Fourier overflowed the stack at 1024 points and above, where microfft took 205,261 cycles. That is 8.5x, 1.14x and 1.08x fewer cycles (derived from page data). microfft's real FFT (RFFT) at 512 points: 47,695 cycles |
| **Workload** | In-place radix-2 FFTs of f32 complex (CFFT), inverse (IFFT) and real (RFFT) input, 4 to 4096 points, each size built as its own firmware image, flashed and run on the board, counting CPU cycles. |
| **Metric** | CPU cycles |
| **Hardware** | STM32F3DISCOVERY board (STM32F303VC, ARM Cortex-M4F) |
| **OS** | Bare metal (no_std) |
| **Toolchain** | thumbv7em-none-eabihf target, release profile with lto = true and codegen-units = 1; rustc version not stated |
| **Measured** | 2022-08-28 |
| **Last commit** | 2026-08-02 |
| **Platforms** | no_std, no allocation; f32 only; power-of-two sizes up to 32768 chosen through size-* features |
| **Install** | cargo add microfft |
| **Links** | [repository](https://gitlab.com/teskje/microfft-rs) · [documentation](https://docs.rs/microfft) · [benchmark](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md) |

## Verdict

On a Cortex-M4F board microfft's complex FFT took 8.5x fewer cycles than Fourier at 4 points, but the gap narrows with size to 1.14x at 256 and 1.08x at 512 points; Fourier overflowed the stack from 1,024 points. The two sets of numbers were measured two years apart (Fourier in 2020, microfft in 2022), Fourier can no longer be built without std, and there is no comparison with CMSIS-DSP, the usual Cortex-M FFT.

**Why tier C:** First-party cycle counts on a named board with public bench code and release profile (LTO, one codegen unit), but no rustc version, and the baseline column is a 2020 run of a different crate version kept from an older table.

## Use it when

- You need a small, allocation-free f32 FFT on a no_std microcontroller and can spare flash for its sine table
- Your input is real-valued: its RFFT took about half the cycles of its complex FFT on the Cortex-M4

## Skip it when

- Flash is tight: tables reach 4,092 bytes at size-4096 (12,284 with bit-reversal tables) plus code that grows with size
- You need f64, non-power-of-two lengths or more than 32768 points
- You are on a Cortex-M with CMSIS-DSP available and want its assembly-tuned FFTs; no comparison with it is published

## How it is fast

Twiddle factors come from a precomputed sine table in flash instead of being computed, sizes are fixed at compile time so the butterflies can be specialised and unrolled, and everything runs in place on the input buffer with no allocation. Real input is packed into a half-length complex FFT, roughly halving the cycles of a real transform.

## What it costs

- Precomputed sine (and optional bit-reversal) tables cost read-only memory that grows linearly with the maximum size
- Radix-2 only, so it does more arithmetic than radix-4 or split-radix designs

## Problems with the evidence

- The Fourier column dates from 2020-03-08 and the microfft columns from 2022-08-28, so the two were not run with the same compiler.
- Fourier was dropped from the benchmark because its current version no longer builds without std, so the comparison cannot be rerun as published.
- Cycle counts are from one board (Cortex-M4F with FPU); cores without an FPU or with caches behave differently.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Speed is achieved mainly by maintaining a pre-computed sine table that is used to look up the necessary twiddle factors.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/README.md)

> This code is used to run benchmarks on an embedded ARM Cortex-M4 system, specifically the [STM32F3DISCOVERY][1] board.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> Unfortunately, the current version of Fourier refuses to compile without the `std` feature, so it had to be removed from the benchmark code.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> The following table lists the `microfft` benchmark results from 2022-08-28 together with the `fourier` benchmark results from 2020-03-08.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> Measurements are in CPU cycles, so lower is better.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> | **4** | 66 | 87 | 12 | 564 |
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> | **256** | 37,477 | 42,218 | 19,761 | 42,724 |
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> | **512** | 89,804 | 98,817 | 47,695 | 97,380 |
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> | **1024** | 205,261 | 221,592 | 106,855 | s/o\* |
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> FFT cannot be computed due to stack overflow.
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/README.md)

> [profile.release] codegen-units = 1 lto = true
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/bench/Cargo.toml)

> | `size-4096` | 4,092 | 12,284 |
>
> — [gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d…](https://gitlab.com/teskje/microfft-rs/-/raw/c3254506ce922aa508c5d79fc7e470d35c92d664/README.md)

</details>
