# MicroFlow (TinyML inference engine for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (compile-time code generation from TFLite models, no_std runtime)` · `MIT OR Apache-2.0` · 🟢 active

> Rust compile-time TinyML engine; 10x faster than TFLM only on a tiny model, 9-15% on a speech model, about 6% slower on MobileNet, but consistently smaller in flash and RAM.

| | |
|---|---|
| **Beats** | TensorFlow Lite for Microcontrollers (TFLM, C++ interpreter), with CMSIS-NN kernels on the nRF52840 |
| **Claimed result** | Inference time vs TFLM: sine predictor ten times faster on both MCUs; speech command recognizer 9% better on ESP32 and 15% better on nRF52840; person detector TFLM faster by close to 6%. Memory: more than 15% saved on the person detector |
| **Workload** | Run three quantized models (sine predictor, speech command recognizer, MobileNet person detector) for 100 inference cycles on ESP32 and nRF52840 boards, timed with on-chip timers (median with 95% interval); flash and RAM of the compiled binaries on several MCUs. |
| **Metric** | time per inference; flash and RAM |
| **Hardware** | ESP32 and nRF52840 microcontrollers (memory also on ATmega328, LM3S6965 and others) |
| **OS** | Bare metal (no_std) |
| **Measured** | 2024-09 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Bare-metal MCUs: Xtensa ESP32, Arm Cortex-M (nRF52840, LM3S6965), AVR ATmega328 |
| **Install** | cargo add microflow |
| **Links** | [repository](https://github.com/matteocarnelos/microflow-rs) · [documentation](https://docs.rs/microflow) · [benchmark](https://arxiv.org/html/2409.19432v3) |

## Verdict

The MicroFlow paper's headline is memory, not speed. On inference time it was 10x faster than TFLM only on a tiny sine-predictor model, where TFLM's interpreter overhead dominates; on a speech-command model it was 9% faster on ESP32 and 15% on nRF52840, and on the MobileNet person detector TFLM was about 6% faster thanks to vendor-optimized CMSIS-NN kernels. It used less flash and RAM than TFLM on every model, still saving more than 15% on the person detector, and it fits MCUs TFLM cannot.

**Why tier C:** First-party (MicroFlow's authors); the boards are named and code is public, but timings are in figures and summarized as ratios in the text, with no toolchain versions.

## Use it when

- Very small models on tight MCUs, where interpreter overhead dominates
- You need to fit a model into an 8-bit or very low-memory MCU that TFLM does not support

## Skip it when

- Convolution-heavy models on Arm Cortex-M, where TFLM's CMSIS-NN kernels made it slightly faster
- You need operators MicroFlow does not implement yet

## How it is fast

A procedural macro compiles the TFLite model at build time into Rust code with weights in flash, storing only the operator versions the model uses and planning memory statically; this removes TFLM's interpreter and dynamic allocation, which matters most when the model is small.

## What it costs

- Model is fixed at compile time; changing it needs a rebuild
- No vendor-optimized kernels such as CMSIS-NN

## Problems with the evidence

- First-party benchmark from the MicroFlow authors (a master's thesis project)
- Timings are read from figures; the text gives only ratios
- 2024 measurements against the then-current TFLM

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> For the sine predictor, the plot shows that MicroFlow was ten times faster than TFLM on both the MCUs.
>
> — [arxiv.org/html/2409.19432v3](https://arxiv.org/html/2409.19432v3)

> Indeed, for the speech command recognizer, Fig. 11 shows less differences between the two inference engines, although MicroFlow’s performance is still 9 % 9\% better on the ESP32 and 15 % 15\% better on the nRF52840 compared to TFLM.
>
> — [arxiv.org/html/2409.19432v3](https://arxiv.org/html/2409.19432v3)

> Finally, the outcome for the person detector experiment, also illustrated in Fig. 11 , shows that TFLM performed slightly better than MicroFlow, although the gap is relatively small, close to 6 % 6\% .
>
> — [arxiv.org/html/2409.19432v3](https://arxiv.org/html/2409.19432v3)

> Indeed, even on the more complex person detector, MicroFlow still saved more than 15 % 15\% of memory compared to TFLM.
>
> — [arxiv.org/html/2409.19432v3](https://arxiv.org/html/2409.19432v3)

> The firmware used consists of a minimal program that cyclically performed inference on a given model for 100 iterations, using the MCU’s timers to measure the execution time of each cycle.
>
> — [arxiv.org/html/2409.19432v3](https://arxiv.org/html/2409.19432v3)

> MicroFlow is a robust and efficient TinyML inference engine designed for deploying machine learning models on embedded systems.
>
> — [github.com/matteocarnelos/microflow-rs/blob/89ad16ddab9891312690996…](https://github.com/matteocarnelos/microflow-rs/blob/89ad16ddab98913126909965151127d744a92572/README.md)

</details>
