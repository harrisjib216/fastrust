# Embassy (async executor and HALs for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Async/await executor and HALs for microcontrollers; beat FreeRTOS/C on interrupt latency, flash and RAM in one 2022 test, though FreeRTOS switched tasks faster and RTIC beat both.

| | |
|---|---|
| **Beats** | FreeRTOS (C, CMSIS-RTOS v2 API) with the STM32Cube HAL, built with GCC -O3 in STM32CubeIDE 1.8, running the same three-task program on the same STM32F446 |
| **Claimed result** | README: 'faster and smaller than one!' (a traditional RTOS). Tweede Golf, STM32F446 at 180Mhz, FreeRTOS/C vs Embassy/Rust: interrupt time (avg) 2.962us vs 1.450us (-51.0%); thread time (avg) 16.19us vs 11.64us (-28.1%); interrupt latency (avg) 4.973us vs 3.738us (-24.8%); program size 20676b vs 14272b (-31.0%); static memory size 5480b vs 872b (-84.1%). End of interrupt to thread resuming: C 2.011us, Rust 2.288us, so FreeRTOS switched faster. RTIC addendum: interrupt latency (avg) 1.184us for RTIC vs 3.738us for Embassy, program size 8888b vs 14272b. Ariel OS paper (Embassy on a Cortex-M33 at 160 MHz vs bare-metal C): EXTI-to-stream latency 1.958 µs in C vs 3.458 µs with Embassy; a minimal task switch measures 1.7 µs (272 cycles). About 2.0x shorter interrupt time, 1.3x lower latency and 1.14x slower switching than FreeRTOS, and 3.2x higher latency than RTIC (derived from page data) |
| **Workload** | Three tasks on one STM32F446: blink an LED every 200 ms unless a shared atomic says the button is pressed; wait on the user-button GPIO interrupt, update the atomic and queue a formatted message; and write queued messages to a UART. Pins toggled at the start and end of the EXTI interrupt and around the button task's wait, timed with an oscilloscope over 100 button presses (200 samples); sizes from arm-none-eabi-size. |
| **Metric** | interrupt latency (us), handler and task run time (us), flash and static RAM (bytes) |
| **Hardware** | STM32F446ZET6 (Cortex-M4F) at 180 MHz, Rigol DS1054Z oscilloscope |
| **OS** | bare metal: Embassy executor vs FreeRTOS |
| **Toolchain** | Rust nightly (2022; Embassy from git master at 59f909e), release profile with opt-level 3, fat LTO, codegen-units 1; C built in STM32CubeIDE 1.8 with GCC at -O3 |
| **Measured** | 2022-01-31 |
| **Last commit** | 2026-12-08 |
| **Platforms** | no_std microcontrollers: Cortex-M (STM32, nRF, RP2040/RP235x and others), RISC-V and Xtensa (ESP32 via esp-hal), plus std and wasm for testing |
| **Install** | cargo add embassy-executor (plus a HAL such as embassy-stm32 or embassy-nrf) |
| **Links** | [repository](https://github.com/embassy-rs/embassy) · [documentation](https://docs.rs/embassy-executor) · [benchmark](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown) |

## Verdict

The README's 'faster and smaller than [a traditional RTOS]' links to one January 2022 test, where Embassy beat FreeRTOS/C on every measured line: interrupt time 1.450 vs 2.962 us, interrupt-to-task latency 3.738 vs 4.973 us (1.3x), 31% less flash and 84% less static RAM. But the latency win comes from a shorter interrupt handler on a different HAL; the switch itself, from the end of the interrupt to the task running, was faster in FreeRTOS (2.011 vs 2.288 us). The test used a 2022 pre-release Embassy, has not been repeated, and in the same post RTIC beat Embassy by 3.2x on latency.

**Why tier B:** Measured by Tweede Golf, not the Embassy authors (Embassy's creator reviewed the post), with oscilloscope timing over 200 samples, the chip and clock stated and all three programs published with their release profiles and Cargo.lock; no rustc version is given and Embassy came from its git master branch.

## Use it when

- Firmware with many concurrent waits on peripherals (timers, GPIO, UART, radio) where per-thread stacks would waste RAM: static memory was 872 bytes against 5480 for FreeRTOS in the test
- You want async drivers and HALs that integrate interrupts without hand-written handlers

## Skip it when

- Hard real-time deadlines that need preemption between tasks: tasks on one executor are cooperative, so you need several interrupt-priority executors or RTIC
- Lowest interrupt-to-task latency matters most: RTIC measured 1.184 us against Embassy's 3.738 us on the same board
- Tight sensor loops where a few microseconds of executor overhead per wake-up eats the timing margin (the Ariel OS study measured 272 cycles per minimal switch)

## How it is fast

Tasks are compiled into state machines that keep only the variables live across an await, are allocated statically and share one stack, so there are no per-task stacks to reserve and no register context to save. Embassy's HALs own the interrupt handlers: an interrupt just wakes the waiting task through its waker and the executor polls it, which made the handler in the test about half as long as the STM32Cube HAL's callback path that sets a FreeRTOS thread flag.

## What it costs

- No preemption within an executor: a task that does not await blocks the others
- Async state machines can grow large when big locals are held across awaits; the Ariel OS team spent several iterations shrinking them
- Each wake-up goes through the executor, which adds a few hundred cycles over a bare interrupt handler

## Problems with the evidence

- One application on one chip, measured in January 2022 against a pre-0.1 Embassy from git master; embassy-executor, its HALs and FreeRTOS have changed a lot since, and nobody has repeated the comparison
- The three builds use different HALs (STM32Cube HAL for C, embassy-stm32, stm32f4xx-hal for RTIC), so the shorter interrupt time may come from the HAL rather than the scheduling model; the author says the cause was not determined
- Averages and standard deviations only, no worst case, which is the number that matters for hard real-time
- The C project's unused 15 KB heap was subtracted from its static memory after publication
- Embassy is cooperative while FreeRTOS preempts; the test does not load the system so that preemption would matter

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> It obsoletes the need for a traditional RTOS with kernel context switching, and is [faster and smaller than one!](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)
>
> — [github.com/embassy-rs/embassy/blob/7e7d56f53c7f37686adde3f5863eb7c8…](https://github.com/embassy-rs/embassy/blob/7e7d56f53c7f37686adde3f5863eb7c87b0393fc/README.md)

> We'll be testing with the STM32F446ZET6 microcontroller at 180Mhz and some of the measurements will be done with a Rigol DS1054Z oscilloscope.
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> I will push the button a hundred times so we'll get two hundred samples. Then I will note down the average and standard deviation times.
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

> (Interrupt latency - Interrupt time) C: 4.973 - 2.962 = 2.011us Rust: 3.738 - 1.450 = 2.288us This shows that purely the context switching and resuming the thread is faster in the RTOS.
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> What we can't see is what the exact cause of the longer interrupt time is. Is it the used STM Cube HAL?
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> I've subtracted the heap size from the static memory size.
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Interrupt latency (avg) 1.184us 3.738us 2.554us 215.7%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> Program size 8888b 14272b 5384b 60.0%
>
> — [tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

> An stm32cube IDE (1.8.0) project in `/c`
>
> — [github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5af…](https://github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5afdbea4d6bbb9a3f840106/README.md)

> embassy = { version = "0.1.0", git = "https://github.com/embassy-rs/embassy.git", branch = "master" }
>
> — [github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5af…](https://github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5afdbea4d6bbb9a3f840106/rust/Cargo.toml)

> lto = true codegen-units = 1 incremental = false opt-level = 3
>
> — [github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5af…](https://github.com/tweedegolf/async-rtos-showdown/blob/14764237e831cdffb5afdbea4d6bbb9a3f840106/rust/Cargo.toml)

> The SensorTile.box Pro is based on an ARM Cortex-M33 microcontroller (STM32U585AII6Q) clocked at 160 MHz
>
> — [arxiv.org/html/2604.25679](https://arxiv.org/html/2604.25679)

> This is evidenced by the increased EXTI-to-Stream latency (see Fig. 10 : P1 = 1.958 µs compared to Fig. 11 : P1 = 3.458 µs)
>
> — [arxiv.org/html/2604.25679](https://arxiv.org/html/2604.25679)

> On the SensorTile.box Pro (160 MHz), a minimal switch — Timer::after_micros(0).await — measures 1.7 µs ( 272 cycles)
>
> — [arxiv.org/html/2604.25679](https://arxiv.org/html/2604.25679)

</details>
