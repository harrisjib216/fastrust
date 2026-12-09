# Ariel OS (embedded Rust OS on Embassy, industrial sensor-streaming firmware)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust OS for IoT microcontrollers on Embassy; an industrial firmware on it used 42% less RAM than the C version but 10% more flash and had slower interrupt-to-task hops.

| | |
|---|---|
| **Beats** | VDL-C: the same STAIoTCraft sensor-datalogger firmware written in C by a separate team, on bare metal with STM32CubeMX-generated HAL and startup code, newlib and the Parson JSON library, built with LTO and -Os, on the same SensorTile.box Pro (STM32U585, Cortex-M33 at 160 MHz) |
| **Claimed result** | Paper: 'no strong reason to prefer C over Rust for microcontroller firmware on the basis of memory footprint or execution speed' and Ariel OS's footprint 'is smaller than that of the state-of-the-art bare-metal C stack'. Measured on Cortex-M33 (C vs Rust): .text 66,240 vs 69,764 bytes; total ROM 76,744 vs 84,100 bytes; stack 2,048 vs 10,240 B; static RAM 14,960 vs 14,400 B; heap 25,600 vs 0 B; total RAM 42,608 vs 24,640 B; newlib alone is 21,389 bytes of the C .text. Both service the sensor interrupt at 7477 Hz; EXTI-to-Stream latency 1.958 vs 3.458 us, UART transition 2.542 vs 4.417 us, idle window 13.875 vs 6.5 us. About 10% more ROM and 42% less RAM for Rust, and 1.8x longer interrupt-to-task latency (derived from page data) |
| **Workload** | VDP datalogger firmware: JSON command/response handling over a device model and streaming LSM6DSV16X accelerometer samples at the sensor's maximum output data rate (7680 Hz) over UART; code size from bloaty and cargo-bloat, RAM as stack + static + measured peak heap, timing from logic-analyzer traces. |
| **Metric** | flash (ROM) and RAM bytes; interrupt-to-task latency (us); sustained sample rate (Hz) |
| **Hardware** | ST SensorTile.box Pro: STM32U585AII6Q (Cortex-M33) at 160 MHz, 2 MiB flash, 786 KiB SRAM; LSM6DSV16X accelerometer |
| **OS** | Ariel OS (on Embassy) vs bare-metal C with the STM32Cube HAL |
| **Toolchain** | C built with LTO and -Os; rustc version and Rust profile not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | 32-bit microcontrollers: Cortex-M (nRF, STM32, RP2040/RP235x), RISC-V and Xtensa (ESP32 family) |
| **Install** | Start from the Ariel OS book's getting-started template (laze build system); the ariel-os crate is not used standalone |
| **Links** | [repository](https://github.com/ariel-os/ariel-os) · [documentation](https://ariel-os.github.io/ariel-os/dev/docs/book/) · [benchmark](https://arxiv.org/html/2604.25679v2) |

## Verdict

The paper concludes Ariel OS's runtime footprint is smaller than the bare-metal C stack and that there is no strong reason to prefer C. The system-runtime slice is about 10% smaller, but the whole Rust firmware has 5% more .text and 10% more ROM (84,100 vs 76,744 bytes). The 45% RAM saving comes from replacing Parson's 25,600-byte heap with serde-json-core, not from the OS, and Rust needs a 5x larger stack. Both reach the same 7477 Hz interrupt rate, but each Rust hop through the Embassy executor adds latency (EXTI-to-stream 3.458 vs 1.958 us).

**Why tier C:** Peer-reviewed workshop paper whose authors include Ariel OS's maintainers; chip, clock and measurement tools are stated, but neither firmware's source or build scripts are published and no rustc or GCC version is given. The two firmwares were written by different teams with different experience.

## Use it when

- You want one portable Rust codebase across MCU families: the Rust firmware moved to a NUCLEO-F401RE with minimal changes, where the C one needed a new CubeMX project
- RAM is the tight resource and you can use heap-free serialization: total RAM was 24,640 B against 42,608 B for the C build

## Skip it when

- Flash is the tight resource: the Rust firmware's ROM was 84,100 bytes against 76,744 for C after ten rounds of size optimisation
- Interrupt-to-task latency margins are thin: each executor hop added microseconds, and a minimal task switch cost 272 cycles

## How it is fast

Ariel OS supplies the board bring-up, scheduler and peripheral APIs that the C team generated with STM32CubeMX, and builds on Embassy's statically allocated async tasks. The RAM saving in the study comes mostly from the application stack choice: serde-json-core deserializes into typed structs on the stack, so there is no heap, where the C firmware's Parson builds a heap-allocated JSON tree.

## What it costs

- Async state machines inflate RAM and flash unless large locals are kept out of await points; the paper needed ten optimisation steps to bring ROM from 118,236 to 84,100 bytes
- Embassy's peripheral defaults favour portability over STM32CubeMX's tuned clocks and timings

## Problems with the evidence

- One application, two teams of different experience; the Rust team was described as substantially less experienced, and both teams iterated on performance after the first version
- The RAM comparison is confounded by the JSON library (Parson with malloc versus serde-json-core with no heap); the prose total for VDL-C (44,656 B) disagrees with the table (42,608 B)
- Ariel OS maintainers co-authored the paper, and neither firmware's source is published
- Throughput parity was reached only after porting STM32CubeMX's I2C timings, enabling I-cache and prefetch, and disabling Ariel OS's default logging

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> The analysis and measurements on hardware indicate no strong reason to prefer C over Rust for microcontroller firmware on the basis of memory footprint or execution speed. Furthermore, Ariel OS is shown to provide an efficient and portable system runtime in Rust whose footprint is smaller than that of the state-of-the-art bare-metal C stack traditionally used in this context.
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> The SensorTile.box Pro is based on an ARM Cortex-M33 microcontroller (STM32U585AII6Q) clocked at 160 MHz
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> the .text section totals 66,240 bytes for VDL-C and 69,764 bytes for VDL-Rust
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> Of VDL-C’s total, 21,389 bytes (32.3%) are occupied by newlib, the toolchain-bundled C standard library on which Parson relies for malloc and free. Total ROM (including .rodata) stands at 84,100 bytes for VDL-Rust and 76,744 bytes for VDL-C
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> VDL-C uses a 2,048 B stack, 14,960 B of static memory, and a measured peak of 25,600 B of heap, totalling 44,656 B. VDL-Rust uses a 10,240 B stack, 14,400 B of static memory, and no heap, totalling 24,640 B
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> Total RAM 42,608 24,640 -17,968
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> both implementations achieve an interrupt period of 133.75 µs which corresponds to 7477 Hz
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> This is evidenced by the increased EXTI-to-Stream latency (see Fig.  10 : P1 = 1.958 µs compared to Fig.  11 : P1 = 3.458 µs) and UART transition latency (see Fig.  10 : P4 = 2.542 µs compared to Fig.  11 : P4 = 4.417 µs)
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> The cumulative effect of this distributed overhead is reflected in the reduced idle window (see Fig.  10 : P5 = 13.875 µs compared to Fig.  11 : P5 = 6.5 µs).
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> benchmarked against VDL-C compiled with LTO and -Os (ROM: 76,744 B, RAM: 17,008 B)
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> By step 10, ROM had been reduced from 118,236 B to 84,100 B
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> On the SensorTile.box Pro (160 MHz), a minimal switch — Timer::after_micros(0).await — measures 1.7 µs ( 272 cycles)
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

</details>
