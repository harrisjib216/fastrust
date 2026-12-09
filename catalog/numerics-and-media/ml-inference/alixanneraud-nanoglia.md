# nanoglia (TensorFlow Lite runtime for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with CMSIS-NN and ESP-NN C kernels)` · `Apache-2.0` · 🟢 active

> Heapless TFLite runtime for microcontrollers that was the fastest and only bit-exact of five Rust engines on host, but was not compared with TensorFlow Lite Micro or timed against others on a chip.

| | |
|---|---|
| **Beats** | tract-tflite 0.23.9 (the general-purpose Rust TFLite runtime) and three ahead-of-time Rust TinyML engines; TensorFlow Lite Micro, the usual C++ default, was not measured |
| **Claimed result** | Host time per inference, nanoglia vs tract: keyword spotting 249.2 µs vs 1391.5 µs, visual wake words 869.9 µs vs 4367.1 µs, autoencoder 18.2 µs vs 40.2 µs (2.2 times faster); vs MicroFlow and ember-rs on keyword spotting 9.5 and 19 times faster; 4.5 to 20.5 times faster than every other engine on the two image models. Flash: nanoglia firmware 3.6 to 4.5 times larger |
| **Workload** | Int8 inference on MLPerf Tiny models (keyword spotting, visual wake words, ResNet image classification, anomaly-detection autoencoder) from golden input samples, whole call timed including input/output copies |
| **Metric** | Median time per inference (µs), output difference from LiteRT reference, firmware flash and RAM |
| **Hardware** | Linux 6.12 aarch64 virtual machine, 8 vCPUs, on an Apple silicon laptop |
| **OS** | Linux 6.12 |
| **Toolchain** | Rust 1.99.1, opt-level = 3, lto = "fat", codegen-units = 1 |
| **Measured** | 2026-11-04 |
| **Last commit** | 2026-12-09 |
| **Platforms** | no_std Cortex-M0+/M4/M7/M33, ESP32-S3, RISC-V; WebAssembly; host targets; MSRV 1.89 |
| **Install** | cargo add nanoglia |
| **Links** | [repository](https://github.com/alixanneraud/nanoglia) · [documentation](https://docs.rs/nanoglia) · [benchmark](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md) |

## Verdict

A careful public harness shows nanoglia fastest of five Rust engines on all four MLPerf Tiny models (5.6x faster than tract on keyword spotting, 2.2x on the autoencoder) and the only one bit-exact on the classifiers, but every time is from an aarch64 Linux VM running CMSIS-NN's portable C, not from a microcontroller, and TensorFlow Lite Micro, the default it replaces, was not compared because its Rust bindings no longer build. tract's outputs were wrong in this harness, which the authors say may be their own misuse.

**Why tier A:** Public comparison workspace (benchmarks/compare, mise run bench-compare) with pinned crate versions, profile, host, rustc 1.99.1 and date; first-party.

## Use it when

- You run quantized TFLite models on a microcontroller from Rust and want them loaded at run time (over the air) with outputs identical to TensorFlow Lite
- You need predictable memory: arena size known before running, no heap use per inference

## Skip it when

- Flash is tight and the model is fixed: ahead-of-time engines produced firmware 3.6 to 4.5 times smaller
- You already ship TensorFlow Lite Micro in C++: there is no head-to-head comparison

## How it is fast

It runs the models through ARM's CMSIS-NN (and ESP-NN) int8 kernels with TensorFlow Lite's fixed-point requantization, from one pre-planned arena allocated once per model; tract runs generic linalg, and the ahead-of-time engines generate plain Rust loops.

## What it costs

- Larger flash than ahead-of-time engines because every kernel is linked when the model is only known at run time (operator subsetting can reduce it)

## Problems with the evidence

- All engine-to-engine times are host times on a VM; no engine was timed on a microcontroller in the comparison
- The host runs CMSIS-NN's portable C path, not its DSP kernels
- tract produced wrong outputs in this harness, possibly from how it was driven

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | nanoglia | **249.2 µs** (249–250) | **869.9 µs** (869–870) | **779.9 µs** (778–781) | **18.2 µs** (18–18), Δ2 | | tract | 1391.5 µs (1389–1392), outputs differ | 4367.1 µs (4367–4380), outputs differ | — | 40.2 µs (40–40), outputs differ | | MicroFlow | 2355.0 µs (2352–2361), Δ6 | 7057.4 µs (7054–7058), Δ5 | — | 357.1 µs (357–357) | | embedded-nn | 1962.2 µs (1960–1965), outputs differ | 3953.1 …
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> On this host, nanoglia is the fastest on all four models: 9.5 and 19 times faster than MicroFlow and ember-rs on keyword spotting, 4.5 to 20.5 times faster than every other engine on the two image models, 2.2 times faster than tract on the autoencoder. The host runs CMSIS-NN's portable C code; on a Cortex-M the gap depends on the chip and has not been measured.
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> | Host | Linux 6.12 aarch64 virtual machine, 8 vCPUs, on an Apple silicon laptop | | Rust | 1.99.1, release profile | | C compiler (wasm32) | clang of wasi-sdk-33 | | WebAssembly runtime | wasmtime 50.0.0 | | Date | 2026-11-04 |
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> all built with the same release profile (`opt-level = 3`,   `lto = "fat"`, `codegen-units = 1`)
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> - **tract's outputs differ** on all three models it loads (another   class on every keyword-spotting sample, every value different on the   autoencoder); the quantization it reports for the keyword-spotting output   (zero point 14, scale 0.1447) is not the model's (-128, 1/256). The cause   is not established: it may lie in how our harness drives tract rather than   in tract itself.
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> [tfmicro](https://crates.io/crates/tfmicro) 0.1.0 (bindings to a 2020 TensorFlow Lite Micro) is left out: it does not build with this toolchain.
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

> - **Flash: nanoglia is 3.6 to 4.5 times larger.** Without the 53936   bytes of the model and the 1724 bytes common to every firmware, the   int8-only nanoglia is about 109 KB of code: the model verifier, the   memory planner, and every int8 kernel of CMSIS-NN and of the Rust   backend, since the model is only known at run time.
>
> — [github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d…](https://github.com/alixanneraud/nanoglia/blob/15e9e13c40e25ef3877428e32516d78dcb81f69b/documentation/reference/performance.md)

</details>
