# defmt (deferred-formatting logging for microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Logging that sends interned format-string IDs and raw arguments and formats on the host; per its authors, about 8.7x less flash than core::fmt for a panic and 37% fewer instructions per log line.

| | |
|---|---|
| **Beats** | core::fmt on the target: rtt_target::rprintln! for the 2020 panic-size and 2025 instruction-count comparisons, and the log crate for the 2020 timing |
| **Claimed result** | 2020 panic handler: core::fmt (rprintln!) .text 10348 and .rodata 3840 bytes, 14188 total; defmt 1272 and 360, 1632 total (relative size 0.1150): 'The defmt-powered panic uses 1.59 KB of Flash (.text + .rodata); panic-rprintln uses 13.85 KB', 'almost a whopping 9x savings'. 2020 timing: defmt::info!("x={}", 42) 'in the order of a few microseconds' vs log::info!() '~60 microseconds or so'. 2025, STM32F407, logging an f32 over RTT: rprintln! 1675 instructions vs defmt::info! 1050 instructions, 'saving us 37% in instruction count'. About 8.7x less flash and 1.6x fewer instructions (derived from page data) |
| **Workload** | 2020: a minimal no_std program that panics, with the panic message sent over RTT either through defmt (panic-probe style handler) or through rtt_target::rprintln!("{:?}", info); sizes from cargo size. 2025: an RTIC app on a SEGGER Cortex-M Trace Reference Board that wakes on a timer and logs 'LED1 off ***** {}' with an f32 counter, instructions per log call counted from a J-Trace instruction trace in Ozone. |
| **Metric** | binary size (flash bytes); instructions per log call |
| **Hardware** | 2020 size table: chip not stated (the setup uses an nRF52840); 2025: STM32F407 (Cortex-M4) on the SEGGER Cortex-M Trace Reference Board with a J-Trace PRO |
| **OS** | bare metal |
| **Toolchain** | 2020: -Oz (opt-level = "z") and lto = "fat", rustc version not stated; 2025: Ferrocene via criticalup, cargo build --release, version not stated |
| **Measured** | 2020-08-21 |
| **Last commit** | 2026-12-04 |
| **Platforms** | no_std targets that produce ELF (Cortex-M, RISC-V, Xtensa and others); logs decoded on the host by probe-rs, defmt-print or similar; transports over RTT, ITM or semihosting |
| **Install** | cargo add defmt defmt-rtt (plus the linker argument -Tdefmt.x) |
| **Links** | [repository](https://github.com/knurling-rs/defmt) · [documentation](https://docs.rs/defmt) · [benchmark](https://ferrous-systems.com/blog/defmt/) |

## Verdict

defmt's 'highly efficient' holds up in Ferrous Systems' own measurements: a panic handler built on defmt took 1632 bytes of flash against 14188 with rprintln! and core::fmt (about 8.7x less, 2020), and in 2025 logging an f32 over RTT on an STM32F407 took 1050 instructions against 1675 (37% fewer). The time saving per call is smaller than the size saving, the early 'few microseconds vs ~60' figure is admitted to be apples to oranges, and all numbers come from the authors.

**Why tier C:** First-party blog posts by Ferrous Systems, defmt's maintainers: the size table states -Oz and fat LTO, and the instruction count names the board and Ferrocene, but neither post publishes the exact program, toolchain version or a repeatable harness; nobody independent has measured it.

## Use it when

- Microcontroller firmware that logs over a debug probe (RTT, ITM) and is short of flash: the panic handler shrank from 14188 to 1632 bytes
- Logging in timing-sensitive code where float or integer formatting on the device is too slow
- You want rich panic messages without pulling in core::fmt

## Skip it when

- Logs must be human-readable on the wire (a UART console or a device without a host-side decoder)
- Your firmware already links core::fmt for other reasons, which removes most of the size saving
- Your build cannot produce ELF or use the custom linker script defmt requires

## How it is fast

Format strings are interned into a non-loaded ELF section at compile time, so the device sends only a small index plus the arguments in a compact binary encoding (LEB128 integers, raw floats). All parsing, padding and float-to-text conversion happens on the host decoder, so none of core::fmt's formatting machinery (Formatter::pad, Debug impls, float printing) is linked into the firmware.

## What it costs

- Logs are unreadable without the exact ELF file used to build the firmware and a host-side decoder
- Needs a custom linker script and a single global logger
- Uses its own Format trait and format syntax (for example {=f32}), so types need defmt::Format impls in addition to Debug

## Problems with the evidence

- All numbers are first-party; the 2020 size table is a minimal panic program and the 2020 timing compares against the log crate, which the author calls 'sort-of apples to oranges'
- The speed gain in the 2025 measurement is 37% fewer instructions on one f32 log line, far smaller than the size gain, and instructions are not cycles
- Neither post gives a rustc version, and core::fmt has changed since 2020 (core now offers an optional size-optimized integer formatter under build-std)

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> `defmt` ("de format", short for "deferred formatting") is a highly efficient logging framework that targets resource-constrained devices, like microcontrollers.
>
> — [github.com/knurling-rs/defmt/blob/5742b8d0d3d2537cdcba7fc9b7b05c68f…](https://github.com/knurling-rs/defmt/blob/5742b8d0d3d2537cdcba7fc9b7b05c68ffecea67/README.md)

> `defmt` achieves high performance using deferred formatting and string compression.
>
> — [github.com/knurling-rs/defmt/blob/5742b8d0d3d2537cdcba7fc9b7b05c68f…](https://github.com/knurling-rs/defmt/blob/5742b8d0d3d2537cdcba7fc9b7b05c68ffecea67/book/src/introduction.md)

> Published on August 21, 2020
>
> — [ferrous-systems.com/blog/defmt/](https://ferrous-systems.com/blog/defmt/)

> Let's compare against a program that uses rtt_target::rprintln, which is hard-wired to core::fmt.
>
> — [ferrous-systems.com/blog/defmt/](https://ferrous-systems.com/blog/defmt/)

> The defmt-powered panic uses 1.59 KB of Flash (.text + .rodata); panic-rprintln uses 13.85 KB. That's almost a whopping 9x savings.
>
> — [ferrous-systems.com/blog/defmt/](https://ferrous-systems.com/blog/defmt/)

> core::fmt 10348 1.0 3840 1.0 14188 1.0 defmt 1272 0.1229 360 0.0938 1632 0.1150 programs compiled with -Oz and lto=fat
>
> — [ferrous-systems.com/blog/defmt/](https://ferrous-systems.com/blog/defmt/)

> As for the difference in runtime work we clocked defmt::info!("x={}", 42) to be in the order of a few microseconds whereas log::info!() took ~60 microseconds or so. I must admit this comparison is sort-of apples to oranges because it's possible to construct (absurd) edge cases that make the ratio 100:1 or higher.
>
> — [ferrous-systems.com/blog/21st-century-embedded-tooling/](https://ferrous-systems.com/blog/21st-century-embedded-tooling/)

> What's more the program size (.text + .rodata) of hid (8 KB) is ~60% of hello (14 KB)
>
> — [ferrous-systems.com/blog/21st-century-embedded-tooling/](https://ferrous-systems.com/blog/21st-century-embedded-tooling/)

> Published on March 11, 2025
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

> Our hardware platform is the SEGGER Cortex-M Trace Reference Board, featuring an STM32F407 microcontroller.
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

> The rprintln! version performs the conversion from f32 to
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

> on the microcontroller, and takes 1675 instructions to complete.
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

> It therefore only takes 1050 instructions to complete - saving us 37% in instruction count on this small example.
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

> DEFMT_LOG=info criticalup run cargo build --release
>
> — [ferrous-systems.com/blog/embedded-world-2025-demos/](https://ferrous-systems.com/blog/embedded-world-2025-demos/)

</details>
