# Ariel-ML (IREE-compiled TinyML inference on Ariel OS, multicore)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (with the IREE C runtime through FFI)` · 🟢 active

> TinyML pipeline that runs IREE-compiled models on Ariel OS; 2.6x faster than RIOT-ML on a dual-core RP2040, but via IREE and the second core, with 2-4x the RAM and flash.

| | |
|---|---|
| **Beats** | RIOT-ML: microTVM-compiled models on the RIOT OS, in C, on the same boards; the authors also built RIOT+IREE (IREE on RIOT, single core) to separate compiler, language and scheduler effects |
| **Claimed result** | Paper: 'Compared to RIOT-ML on the same hardware, inference speed tops 200% with Ariel-ML.' Inference time in ms, RIOT-ML vs RIOT+IREE vs Ariel-ML: LeNet-5 nRF52840 66.088 / 64.573 / 63.721; ESP32-C3 54.953 / 42.138 / 44.17; RP2040 70.117 / 50.557 / 46.757, and 31.543 (1.5x) using both cores. MCUNet nRF52840 1682.124 / 990.638 / 981.870; RP2040 1751.570 / 1055.623 / 1057.223, and 661.530 (1.6x) multicore. RAM for LeNet-5 on nRF52840: 11.348 / 28.308 / 42.728 kB; flash 61.332 / 145.312 / 153.548 kB. Single-core Ariel-ML vs RIOT+IREE within about 8% either way; multicore MCUNet on RP2040 2.6x faster than RIOT-ML; RAM 3.8x and flash 2.5x RIOT-ML on nRF52840 (derived from page data) |
| **Workload** | Int8-quantized LeNet-5 (handwritten digits) and MCUNet (visual wake words) inference, average over ten runs, timer around model inference; RAM and flash of the full firmware. |
| **Metric** | inference latency (ms); RAM and flash (kB) |
| **Hardware** | nRF52840 (Cortex-M4, 64 MHz); ESP32-C3 (RISC-V, 160 MHz); RP2040 (dual Cortex-M0+, 133 MHz); RP2350 (dual Cortex-M33, 150 MHz) |
| **OS** | Ariel OS vs RIOT |
| **Toolchain** | All programs compiled at O2; IREE 3.8.0 (patched); rustc version not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-03-26 |
| **Platforms** | Microcontrollers supported by Ariel OS: Cortex-M4/M0+/M33 and RISC-V ESP32-C3, multicore on RP2040 and RP2350 |
| **Install** | Build from a clone with Ariel OS's laze build system, the patched eerie IREE bindings and iree-base-compiler 3.8.0 |
| **Links** | [repository](https://github.com/ariel-os/ariel-ml) · [benchmark](https://arxiv.org/html/2512.09800v2) |

## Verdict

Ariel-ML is faster than RIOT-ML, but the gain comes from the IREE compiler and from using a second core, not from Rust. On one core it is within about 8% of RIOT+IREE either way (LeNet-5 on nRF52840 63.721 vs 64.573 ms, on ESP32-C3 44.17 vs 42.138 ms; MCUNet on RP2040 1057.223 vs 1055.623 ms). The 'tops 200%' figure needs the RP2040's second core (MCUNet 661.530 vs 1751.570 ms, 2.6x). RAM is 3.8x RIOT-ML's on the nRF52840 for LeNet-5 and flash 2.5x.

**Why tier C:** First-party (Ariel OS maintainers); boards, clocks and -O2 are stated and the code is public, but the IREE runtime and bindings come from patched forks, no rustc version is given, and results are averages of ten runs.

## Use it when

- Dual-core MCUs (RP2040, RP2350) where inference latency matters and the second core is otherwise idle: up to 1.6x from multicore scheduling
- You already use Ariel OS and want models compiled from PyTorch or TensorFlow through IREE

## Skip it when

- RAM or flash is tight: LeNet-5 on the nRF52840 needed 42.728 kB RAM and 153.548 kB flash against 11.348 and 61.332 kB for RIOT-ML
- Single-core targets, where it is no faster than IREE on a C OS
- You need a licensed, packaged component: the repository has no license file

## How it is fast

Models are compiled with IREE's LLVM backend instead of microTVM, which on its own accounts for most of the single-core gain (RIOT+IREE is as fast). Ariel OS's multicore scheduler then splits independent operator work across both cores of the RP2040/RP2350, for up to 1.6x more.

## What it costs

- IREE's VM needs a 16 kB stack against 2 kB for RIOT-ML, and links C standard-library code through FFI
- Relies on patched forks of IREE and its Rust bindings

## Problems with the evidence

- The comparison mixes three changes (microTVM to IREE, C to Rust, single to multicore); only the RIOT+IREE column isolates the language and OS, and it shows no Rust speed gain
- Written by the Ariel OS team; ten-run averages, no variance reported
- MCUNet did not fit on the ESP32-C3, and RP2350 has no RIOT baseline

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Compared with RIOT+IREE on the same MCU , Ariel-ML achieves this speedup with even lower RAM usage, while incurring only an 8% increase in Flash footprint. Compared to RIOT-ML on the same hardware, inference speed tops 200% with Ariel-ML.
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> Namely: RIOT-ML , which is based on a TinyML pipeline combining microTVM and RIOT, implemented in C.
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> All programs were compiled with optimization level O2 . Computational latency was measured by inserting a timer at the beginning of model inference. Each model was benchmarked over ten runs, and the average latency is reported.
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> nRF52840 66.088 64.573 63.721 ESP32-C3 54.953 42.138 44.17 RP2040 70.117 50.557 46.757
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> 31.543 ( 1.5
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> nRF52840 1682.124 990.638 981.870 RP2040 1751.570 1055.623 1057.223
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> 661.530 ( 1.6
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> nRF52840 11.348 28.308 42.728
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> nRF52840 61.332 145.312 153.548
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

> it requires a 16 kB stack to support the deep function call chain introduced by the IREE VM. In contrast, RIOT-ML requires only a 2 kB stack for model inference.
>
> — [arxiv.org/html/2512.09800v2](https://arxiv.org/html/2512.09800v2)

</details>
