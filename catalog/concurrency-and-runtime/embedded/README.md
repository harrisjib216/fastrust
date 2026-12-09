# Embedded and no_std

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** FreeRTOS (C) or bare-metal interrupts with a superloop; core::fmt-based logging such as rprintln! or log.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**RTIC (Real-Time Interrupt-driven Concurrency)**](rtic-rs-rtic.md) | Interrupt-driven, preemptive concurrency framework for Cortex-M and RISC-V; in a 2022 test it had about 4x lower interrupt-to-task latency than FreeRTOS/C and 3x lower than Embassy. | B | ✅ Holds up |
| [**defmt (deferred-formatting logging for microcontrollers)**](knurling-rs-defmt.md) | Logging that sends interned format-string IDs and raw arguments and formats on the host; per its authors, about 8.7x less flash than core::fmt for a panic and 37% fewer instructions per log line. | C | ✅ Holds up |
| [**Rust vs C on a Cortex-M7 (rustc/LLVM against arm-none-eabi-gcc, STM32H750B-DK)**](stiiven-dev-rust-vs-c-on-the-stm32h750b-dk.md) | Controlled Rust-vs-C kernel benchmark on a Cortex-M7: Rust faster in 4 of 6 cases with I-cache on, slower in 2, kernel code 1.2-3x larger; no consistent winner. | A | 🟡 Holds up in part |
| [**Embassy (async executor and HALs for microcontrollers)**](embassy-rs-embassy.md) | Async/await executor and HALs for microcontrollers; beat FreeRTOS/C on interrupt latency, flash and RAM in one 2022 test, though FreeRTOS switched tasks faster and RTIC beat both. | B | 🟡 Holds up in part |
| [**Ariel OS (embedded Rust OS on Embassy, industrial sensor-streaming firmware)**](ariel-os-ariel-os.md) | Rust OS for IoT microcontrollers on Embassy; an industrial firmware on it used 42% less RAM than the C version but 10% more flash and had slower interrupt-to-task hops. | C | 🟡 Holds up in part |
| [**Veloxity (Rust UAV flight-control firmware for ROSflight)**](byu-magicc-veloxity.md) | Rust rewrite of the ROSflight UAV firmware; same flash size and tracking, with about 24% lower mean command round-trip time but slightly worse minimum and 99th-percentile latency. | C | 🟡 Holds up in part |
