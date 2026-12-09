# idsp (fixed- and floating-point IIR biquads and DSP for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> no_std DSP crate with fixed-point biquads at ~9-11 cycles/sample on Cortex-M7; its own benchmark shows f32 ties or trails the biquad crate.

| | |
|---|---|
| **Beats** | The biquad crate (biquad-rs) DF1 and DF2T filters, run in the same Cortex-M7 cycle-count harness |
| **Claimed result** | README: 'TL;DR: idsp is as fast or faster', and 'one i32 sample every 8.5 cycles and one f32 sample every 12 cycles on a Cortex-M7'. Cycles per sample [single, chunk of 4, slice of 1024, chunk inplace, slice inplace]: idsp f32 [49.0, 20.25, 13.657227, 19.75, 13.404297] vs biquad df1 f32 [56.0, 20.0, 13.658203, 20.75, 13.657227]; idsp df2t f32 [40.0, 18.75, 11.905273, 17.5, 12.024414] vs biquad df2t f32 [45.0, 17.5, 11.152344, 16.5, 11.025391]; idsp df2t f64 [66.0, 50.25, 40.674805, 52.0, 40.67285] vs biquad df2t f64 [62.0, 49.75, 41.301758, 52.25, 41.685547]; idsp q32 [41.0, 15.75, 10.567383, 17.75, 8.597656]. On slices, biquad-rs DF2T f32 is about 7% faster and DF1 f32 ties (derived from page data) |
| **Workload** | Second-order IIR (biquad) filtering of a single sample, chunks of 4 and slices of 1024 samples, in and out of place, with cycle counting on target. |
| **Metric** | CPU cycles per sample |
| **Hardware** | STM32H743 (Cortex-M7), code loaded to and run from RAM, caches disabled |
| **OS** | bare metal |
| **Toolchain** | release profile: opt-level 2, LTO, codegen-units 1; rustc version not stated |
| **Last commit** | 2026-10-17 |
| **Platforms** | no_std on any target; benchmarked on Cortex-M7 |
| **Install** | cargo add idsp |
| **Links** | [repository](https://github.com/quartiq/idsp) · [documentation](https://docs.rs/idsp) · [benchmark](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md) |

## Verdict

The README says idsp is 'as fast or faster' than biquad-rs. Its own published Cortex-M7 results show a tie for f32 DF1 (13.657 vs 13.658 cycles per sample on a slice). biquad-rs is faster for f32 DF2T (11.152 vs 11.905, about 7%), and the f64 cases split. The real advantage is features: fixed-point biquads at 8.6 to 10.6 cycles per sample, which biquad-rs does not offer.

**Why tier A:** Public, runnable on-target benchmark with chip, memory placement, cache state and release profile stated; rustc version not given. First-party, but the numbers do not favour the authors.

## Use it when

- Fixed-point IIR filtering on MCUs (lock-in amplifiers, servo loops): q32 at 10.6 cycles per sample on a slice, 8.6 in place
- You need clamping, noise shaping, wide accumulators or PI²D² design helpers, which biquad-rs lacks

## Skip it when

- You only need f32 biquads: the biquad crate measured the same or up to 7% faster in idsp's own harness

## How it is fast

Filters process slices and fixed-size chunks so state stays in registers across samples, and fixed-point variants use 32x32-to-64-bit multiply-accumulate with guard bits instead of floating point. For f32 both crates compile to essentially the same FPU loop, which is why the times match.

## What it costs

- Larger API surface and more configuration types than biquad-rs
- Fixed-point use requires choosing Q formats and guard bits

## Problems with the evidence

- Single chip with caches off and code in RAM; results with flash execution and caches will differ
- The comparison is published by idsp's authors, though it does not favour them on f32

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> TL;DR: `idsp` is as fast or faster, and offers more features.
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/README.md)

> `idsp`'s biquad can process one `i32` sample every 8.5 cycles and one `f32` sample every 12 cycles on a Cortex-M7.
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/README.md)

> * Target: stm32h743 * load-to-ram, run-from-ram * Caches disabled as ram is single cycle
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md)

> [INFO ] Units: cycles per sample, chunk size: 4, slice size: 1024
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md)

> [INFO ] idsp q32              [41.0, 15.75, 10.567383, 17.75, 8.597656]
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md)

> [INFO ] idsp f32              [49.0, 20.25, 13.657227, 19.75, 13.404297] [INFO ] biquad df1 f32        [56.0, 20.0, 13.658203, 20.75, 13.657227] [INFO ] idsp df2t f32         [40.0, 18.75, 11.905273, 17.5, 12.024414] [INFO ] biquad df2t f32       [45.0, 17.5, 11.152344, 16.5, 11.025391]
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md)

> [INFO ] idsp df2t f64         [66.0, 50.25, 40.674805, 52.0, 40.67285] [INFO ] biquad df2t f64       [62.0, 49.75, 41.301758, 52.25, 41.685547]
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/README.md)

> [profile.release] debug = 'full' codegen-units = 1 incremental = false lto = true opt-level = 2
>
> — [github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1…](https://github.com/quartiq/idsp/blob/72b9961da473e2b407c4df6203906a1b1021f1cd/tests/embedded/Cargo.toml)

</details>
