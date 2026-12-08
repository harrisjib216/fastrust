# RTIC (Real-Time Interrupt-driven Concurrency)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Interrupt-driven, preemptive concurrency framework for Cortex-M and RISC-V; in a 2022 test it had about 4x lower interrupt-to-task latency than FreeRTOS/C and 3x lower than Embassy.

| | |
|---|---|
| **Beats** | FreeRTOS (C, CMSIS-RTOS v2 API) with the STM32Cube HAL, built with GCC -O3 in STM32CubeIDE 1.8; Embassy (2022 git master) is the second comparison |
| **Claimed result** | Claim: 'Minimal scheduling overhead'. Tweede Golf, STM32F446 at 180Mhz, RTIC vs Embassy: interrupt time (avg) 650.8ns vs 1450ns; thread time (avg) 7.807us vs 11.64us; interrupt latency (avg) 1.184us vs 3.738us; program size 8888b vs 14272b; static memory size 392b vs 872b. Same program on FreeRTOS/C: interrupt time 2.962us, thread time 16.19us, interrupt latency 4.973us, program size 20676b, static memory 5480b. Against FreeRTOS/C, about 4.6x shorter interrupt time, 2.1x shorter task time, 4.2x lower latency, 57% less flash and 93% less static RAM (derived from page data) |
| **Workload** | Three tasks on one STM32F446: blink an LED every 200 ms unless the button is pressed; handle the user-button GPIO interrupt, update shared state and spawn a task that queues a formatted message; and write queued messages to a UART. Pins toggled around the interrupt handler and the button task, timed with an oscilloscope over 200 samples; sizes from arm-none-eabi-size. In RTIC the interrupt pin is set inside the bound hardware task, not at the vector entry. |
| **Metric** | interrupt latency (us), handler and task run time, flash and static RAM (bytes) |
| **Hardware** | STM32F446ZET6 (Cortex-M4F) at 180 MHz, Rigol DS1054Z oscilloscope |
| **OS** | bare metal: RTIC 1.0 vs FreeRTOS and Embassy |
| **Toolchain** | cortex-m-rtic 1.0.0 with stm32f4xx-hal from git, release profile with opt-level 3, fat LTO, codegen-units 1; rustc version not stated; C built in STM32CubeIDE 1.8 with GCC at -O3 |
| **Measured** | 2022-02-17 |
| **Last commit** | 2026-11-25 |
| **Platforms** | All Cortex-M devices; most RISC-V microcontrollers through dedicated backends |
| **Install** | cargo add rtic (plus a monotonic timer crate such as rtic-monotonics) |
| **Links** | [repository](https://github.com/rtic-rs/rtic) · [documentation](https://docs.rs/rtic) · [benchmark](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown) |

## Verdict

RTIC claims minimal scheduling overhead because the interrupt controller does the scheduling. In Tweede Golf's 2022 test of the same three-task program on one STM32F446, RTIC 1.0 had the lowest numbers of the three runtimes: 1.184 us interrupt-to-task latency against 3.738 us for Embassy and 4.973 us for FreeRTOS/C (about 4.2x lower), with less than half the flash and a fraction of the static RAM. The author notes RTIC's interrupt pin could only be raised inside the user's handler, which slightly flatters it, and the run has not been repeated with RTIC 2.

**Why tier B:** Measured by Tweede Golf (the RTIC port was contributed by a community member and adjusted by the author), with oscilloscope timing, chip and clock stated and the code and Cargo.lock published; no rustc version is given, and the FreeRTOS comparison combines two tables from the same post and board.

## Use it when

- Hard real-time firmware where interrupt-to-task latency and predictable preemption matter: 1.184 us against 4.973 us for FreeRTOS/C in the test
- Small MCUs where flash and RAM are tight: 8888 bytes of flash and 392 bytes of static RAM for the test program
- You want WCET and schedulability analysis, which RTIC's static task model supports

## Skip it when

- Your chip has few spare interrupt vectors for software-task dispatchers, or is not Cortex-M or a supported RISC-V
- You need dynamic tasks created at runtime, or a large async driver ecosystem built around another executor (RTIC 2 can run async tasks but needs its own monotonics)

## How it is fast

Tasks are bound to interrupt vectors and the NVIC's hardware priorities do the scheduling, so there is no kernel scheduler, no per-task stack and no register context switch beyond the hardware's exception entry. Shared resources are protected with the Stack Resource Policy: a lock raises the priority ceiling (BASEPRI) only as far as needed, computed at compile time, and spawning a software task pends a dispatcher interrupt.

## What it costs

- Task priorities and resources are fixed at compile time, and the macro-generated app structure is less flexible than threads
- Software tasks consume spare interrupt vectors as dispatchers
- Ecosystem integration is narrower than Embassy's, whose HALs ship async drivers

## Problems with the evidence

- RTIC defines interrupt handlers in its macro, so the pin marking the interrupt start is set in the user handler, a few instructions after entry; the author accepted this as representative but it slightly flatters RTIC
- One program on one board in February 2022 with RTIC 1.0; RTIC 2 (async software tasks) has not been measured this way
- Each runtime uses a different HAL (STM32Cube HAL, embassy-stm32, stm32f4xx-hal), which affects interrupt and task time as much as the scheduler
- The FreeRTOS ratios combine the post's two tables (same board and program, different days); averages and standard deviations only, no worst case

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> - **Minimal scheduling overhead**. The task scheduler has minimal software footprint; the hardware does the bulk of the scheduling.
>
> — [github.com/rtic-rs/rtic/blob/53f11348705fdba37a4bb4c31e8a6dfc6f21ca…](https://github.com/rtic-rs/rtic/blob/53f11348705fdba37a4bb4c31e8a6dfc6f21ca64/README.md)

> We'll be testing with the STM32F446ZET6 microcontroller at 180Mhz and some of the measurements will be done with a Rigol DS1054Z oscilloscope.
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Because RTIC defines its interrupt handlers inside of a macro (so I can't modify them), I can't set one of the gpio pins high immediately.
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Interrupt time (avg) 650.8ns 1450ns 799ns 122.8%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Thread time (avg) 7.807us 11.64us -3.83us 49.1%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Interrupt latency (avg) 1.184us 3.738us 2.554us 215.7%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Program size 8888b 14272b 5384b 60.0%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Static memory size 392b 872b 480b 122.4%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Interrupt time (avg) 2.962us 1.450us -1.512us -51.0%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Thread time (avg) 16.19us 11.64us -4.55us -28.1%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Interrupt latency (avg) 4.973us 3.738us -1.235us -24.8%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Program size 20676b 14272b -6404b -31.0%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Static memory size 5480b 872b -4608b -84.1%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> cortex-m-rtic = "1.0.0"
>
> — [github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5af…](https://github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5afdbea4d6bbb9a3f840106/rtic/Cargo.toml)

> lto = true codegen-units = 1 incremental = false opt-level = 3
>
> — [github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5af…](https://github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5afdbea4d6bbb9a3f840106/rtic/Cargo.toml)

</details>
