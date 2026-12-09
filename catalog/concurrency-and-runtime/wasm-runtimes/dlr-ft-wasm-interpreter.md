# DLR wasm-interpreter (in-place WebAssembly interpreter, on microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Minimal no_std in-place Wasm interpreter from DLR; on four MCUs it ran CoreMark 9-13x slower than WAMR's C interpreter, though with a small footprint.

| | |
|---|---|
| **Beats** | WAMR's classic and fast interpreters (C), the usual WebAssembly runtime on microcontrollers, on the same boards under Ariel OS |
| **Claimed result** | README: in-place interpretation 'allows for fast start-up times'. treVM CoreMark scores (RP2350 / ESP-WROOM-32 / nRF52840 / ESP32-C6): Wasm Interpreter 0.6 / 0.5 / 0.2 / 0.6; WAMR 6.6 / 6.7 / 1.8 / 5.3; WAMR Fast 10.8 / 11.0 / 3.8 / 8.0; Wasmi 15.5 / 17.3 / 4.8 / 14.5. On the Pico2W, 'up to 15 times slower than the next slowest runtime'. About 9-13x below WAMR's classic interpreter and 24-35x below Wasmi (derived from page data) |
| **Workload** | CoreMark (Wasm3's Wasm port) and Embench snippets compiled to WebAssembly, interpreted on four microcontroller boards running Ariel OS. |
| **Metric** | CoreMark score (higher is better) |
| **Hardware** | Raspberry Pi Pico 2 W (RP2350, Cortex-M33), nRF52840DK (Cortex-M4), ESP-WROOM-32 (Xtensa), ESP32-C6 (RISC-V) |
| **OS** | Ariel OS |
| **Toolchain** | rustc 1.93.0-nightly (b84478a1c 2025-11-30), optimized for binary size |
| **Measured** | 2026-04-30 |
| **Last commit** | 2026-10-23 |
| **Platforms** | no_std with alloc; any target |
| **Install** | cargo add dlr-wasm-interpreter |
| **Links** | [repository](https://github.com/DLR-FT/wasm-interpreter) · [documentation](https://docs.rs/dlr-wasm-interpreter) · [benchmark](https://arxiv.org/html/2604.27570v1) |

## Verdict

The README says in-place interpretation 'allows for fast start-up times'; nobody has measured start-up against another runtime. In the treVM study's CoreMark runs on four MCUs it scored 0.6, 0.5, 0.2 and 0.6 against 6.6, 6.7, 1.8 and 5.3 for WAMR's classic interpreter, about 9-13x slower. The authors dropped it for being far too slow, while noting its compelling flash and RAM footprint.

**Why tier B:** Independent academic measurement by Ariel OS researchers, not DLR,, with boards, rustc nightly version and size optimisation stated and the benchmarks published as open source; CoreMark scores only, the Embench detail for this runtime is left out of the figures.

## Use it when

- Safety-oriented or tiny deployments where minimal dependencies, fuel-based resumable execution and a small flash/RAM footprint matter more than throughput
- Short-lived modules where avoiding a translation step could matter (start-up is claimed, not measured)

## Skip it when

- Compute-heavy Wasm on MCUs: CoreMark was 0.2-0.6 against 1.8-6.7 for WAMR and 4.8-17.3 for Wasmi

## How it is fast

It interprets WebAssembly bytecode in place, following Titzer's in-place interpreter design, with no translation into an internal representation. That keeps load time and memory low but leaves every instruction to be decoded on each execution, where WAMR's fast interpreter and Wasmi pre-translate to a register-style bytecode.

## What it costs

- Lowest throughput of the runtimes tested; the authors set it aside for their VM platform

## Problems with the evidence

- The only published comparison is CoreMark scores in one study; the start-up claim is untested
- Version measured is not stated; the interpreter has been developed since

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - **In-place interpretation**: No intermediate representation, directly interprets WebAssembly bytecode. This allows for fast start-up times.
>
> — [github.com/DLR-FT/wasm-interpreter/blob/ce55e084896e99fcb58698fa0b6…](https://github.com/DLR-FT/wasm-interpreter/blob/ce55e084896e99fcb58698fa0b6284f6d604ccba/README.md)

> Wasm-interpreter [ 31 ] is a minimal in-place Wasm interpreter written in Rust by the German Aerospace Center and aimed at safety applications.
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

> The binaries were built using the nightly rust compiler rustc 1.93.0-nightly (b84478a1c 2025-11-30) and optimized for binary size.
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

> RP2350 ESP-WROOM-32 nRF52840 ESP32-C6 WAMR 6.6 6.7 1.8 5.3 WAMR Fast 10.8 11.0 3.8 8.0 Wasmi 15.5 17.3 4.8 14.5
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

> Wasm Interpreter 0.6 0.5 0.2 0.6
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

> For example, on the Pico2W we measured Wasm-interpreter to be up to 15 times slower than the next slowest runtime
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

> Our first finding is that Wasefire and Wasm-interpreter are far too slow and offer limited compensations to justify using them in our prototype. These runtimes are quite new compared to the other candidates and have a compeling flash and RAM footprint
>
> — [arxiv.org/html/2604.27570v1](https://arxiv.org/html/2604.27570v1)

</details>
