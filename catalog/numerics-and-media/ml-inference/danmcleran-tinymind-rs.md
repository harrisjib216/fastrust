# tinymind-rs (port of the tinymind C++ embedded neural-network library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A no_std Rust port of the tinymind C++ embedded neural-network library that matches its outputs bit for bit and beats its portable build on most models, but not its Cortex-M4 DSP build.

| | |
|---|---|
| **Beats** | tinymind (C++), the header-only embedded neural-network library it ports, built with gcc 13.2.1 -O3 for the same Cortex-M4F and Cortex-M0+ boards (its portable build, and its build using the Cortex-M4 SMLAD DSP instructions) |
| **Claimed result** | STM32F411 (Cortex-M4F, 100 MHz) and STM32L031 (Cortex-M0+, 32 MHz), Rust vs tinymind (C++): int8 digits classifier 191 µs vs 210 µs on the M4F, 1.12 ms vs 1.02 ms on the M0+; KWS-shaped CNN 1.89 ms and 20.3 ms, 26% and 12% fewer cycles than the C++'s portable build; MLPerf Tiny keyword spotting and ResNet-8 108 ms and 588 ms, 31% fewer cycles; residual digits CNN 287,801 and 719,369 cycles, 40% and 5% fewer; 256-point 16-bit FFT 41,991 and 91,430 cycles, 'about half and 10% fewer' than the best gcc -O3 build; MobileNetV3 1,275,193 cycles (12.8 ms), 10% fewer; detection post-processing 107,082 and 653,218 cycles, 42% and 6% more than the C++. The C++ build with SMLAD is faster than the Rust on every inference model (digits CNN in int8: 166,055 cycles) |
| **Workload** | Inference (and some on-device training) of int8, int16 and fixed-point networks ported from tinymind (C++) and TFLite, on the same two microcontroller boards with the same models, inputs and compiler settings, checking that both builds produce the same output hash and counting cycles. |
| **Metric** | cycles and time per inference |
| **Hardware** | STM32F411 (Cortex-M4F, 100 MHz) and STM32L031 (Cortex-M0+, 32 MHz, 32 KB flash, 8 KB RAM) |
| **OS** | Bare metal |
| **Toolchain** | Rust 1.100.0 (LLVM 23.1.5), opt-level = 3, lto = true, codegen-units = 1, panic = abort, -C target-cpu=cortex-m4 / cortex-m0plus; C++ with gcc 13.2.1 -O3 -mcpu matched |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-07 |
| **Platforms** | no_std; CI builds for thumbv7em-none-eabihf (Cortex-M4F) and thumbv6m-none-eabi (Cortex-M0+); also runs on desktop hosts |
| **Install** | cargo add tinymind |
| **Links** | [repository](https://github.com/danmcleran/tinymind-rs) · [documentation](https://docs.rs/tinymind) · [benchmark](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md) |

## Verdict

On real STM32 boards with matched compiler settings and bit-identical outputs, the Rust port takes fewer cycles than tinymind (C++)'s portable build on most models, 5% to 40% fewer on the int8 CNNs and about half on the 16-bit FFT, but it is slower on the M0+ digits classifier (1.12 vs 1.02 ms), uses 42% more cycles for detection post-processing on the M4F, and the C++ build with the Cortex-M4 DSP instructions is faster than the Rust on every inference model measured.

**Why tier A:** First-party, but the board harness and model generators are public, both compilers and their flags are pinned (Rust 1.100.0 with LLVM 23.1.5, gcc 13.2.1 -O3) and matched setting by setting, results are cross-checked by output hashes, and the dates of each row are stated.

## Use it when

- You want tinymind-style quantized inference or on-device learning in a no_std Rust firmware without a C++ toolchain
- Your target lacks DSP extensions (Cortex-M0+) or you compare against tinymind's portable build

## Skip it when

- You can use tinymind (C++)'s SMLAD build on a Cortex-M4: it was faster than the Rust on every inference model measured
- Your workload is dominated by double-precision code on the M4F, such as detection post-processing, where Rust's software float routines were about half as fast as the C++ toolchain's

## How it is fast

Same algorithms and fixed-point arithmetic as the C++, verified by output hashes, built with compiler settings matched flag by flag, so the cycle differences come from the Rust code and LLVM's code generation rather than from options. The C++ build that uses the Cortex-M4's SMLAD dual multiply-accumulate instructions explicitly is faster than the Rust on every inference model.

## What it costs

- API not stable before 1.0
- Slower than tinymind (C++)'s DSP-instruction build on Cortex-M4 parts

## Problems with the evidence

- First-party; the baseline is the same author's C++ library, and the main comparison is against its portable build rather than its fastest one
- Target tuning matters: -C target-cpu=cortex-m4 makes int8 networks up to a third faster but small Q16.16 networks about a third slower through an LLVM scheduler issue
- A partial port; only the ported paths are compared

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> It has also run on two boards, an STM32F411 (Cortex-M4F, 100 MHz) and an STM32L031 (Cortex-M0+, 32 MHz, 32 KB flash, 8 KB RAM), next to tinymind (C++) built for the same boards with the same models, inputs and compiler settings:
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> - tinymind (C++)'s int8 digits classifier: the Rust build gives the same output   hash as the C++ build, in 191 µs per inference on the M4F (C++: 210 µs) and   1.12 ms on the M0+ (C++: 1.02 ms). - tinymind (C++)'s KWS-shaped convolutional network: the same output hash, in   1.89 ms on the M4F and 20.3 ms on the M0+, 26% and 12% fewer cycles than the   C++'s portable build.
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> (ResNet-8) models, translated from TFLite: the C++'s output hashes, in 108 ms   and 588 ms, 31% fewer cycles than the C++'s portable build for each.
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> A 256-point 16-bit FFT (`int8::QFft1D`) gives tinymind (C++)'s spectrum hash, in 41,991 cycles   on the M4F and 91,430 on the M0+: about half and 10% fewer than the best   gcc `-O3` build of the C++.
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> In int8, 287,801 cycles   on the M4F and 719,369 on the M0+, 40% and 5% fewer than the C++'s portable   build
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> (`tflite_mobilenet_v3_int8`): TFLite Micro's output hash, in 1,275,193   cycles (12.8 ms), 10% fewer than the C++'s portable build.
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> - Detection post-processing (192 anchors, fast NMS): the C++'s hash in   107,082 cycles on the M4F and 653,218 on the M0+, 42% and 6% more than the   C++. On the M4F its double arithmetic runs in Rust's software routines,   about half as fast as the C++ toolchain's
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> On the M4F, tinymind (C++)'s build with the Cortex-M4's DSP instructions (SMLAD) is faster than the Rust on every inference model measured (the digits CNN in int8: 166,055 cycles).
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> tuning for the core (`-C target-cpu=cortex-m4`, set by your application) makes the int8 networks up to a third faster but small Q16.16 networks such as the anomaly demo about a third slower
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/README.md)

> with Rust 1.100.0 (LLVM 23.1.5) and the build settings below (the real-input FFT rows on 2026-11-15, the log-mel and anomaly-score rows on 2026-11-25, the digits and MobileNetV3 rows on 2026-12-01, with the same compiler)
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/bench/README.md)

> C++ figures are tinymind (C++)'s own (`docs/benchmarks.md`, gcc 13.2.1 `-O3`), measured on these same boards.
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/bench/README.md)

> | Optimisation | `-O3` | `opt-level = 3` | `Cargo.toml` | | Core | `-mcpu=cortex-m4` / `-mcpu=cortex-m0plus` | `-C target-cpu=cortex-m4` / `cortex-m0plus` | `.cargo/config.toml` |
>
> — [github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab8…](https://github.com/danmcleran/tinymind-rs/blob/e9e7675e8d1a3f0dbefc6acfbab87d72013b378e/bench/README.md)

</details>
