# ufmt (μfmt, small core::fmt alternative)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Panic-free, dyn-free replacement for core::fmt's write! and Debug; about 5.9x less flash for integer formatting, with speed gains mostly on constant arguments.

| | |
|---|---|
| **Beats** | core::fmt (write!, Display and Debug) on nightly-2019-05-01 in the crate's own table; core::fmt on a 2023 nightly in the independent flash-size comparison |
| **Claimed result** | Claim: (6-40x) smaller, (2-9x) faster. Author's table (Cortex-M3, nightly-2019-05-01, cycles): write!("Hello, world!") 154 vs 20 and .text 1906 vs 34 bytes; {} of 0i32 256 vs 37 cycles; {} of a runtime i32 381 vs 295; {:?} of Pair { x, y } 1264 vs 776; {:#?} of Pair { x, y } 3693 vs 823; .text for {:?} of a Pair 4704 vs 752 bytes. Independent (rust-fmt-size, thumbv6m-none-eabi, opt-level z, fat LTO, total flash with an empty program at 320 bytes): u32 2064 vs 616 bytes; i32 2104 vs 648; f32 11180 vs 2156 (ufmt_float); a literal string 960 vs 380. About 5.9x less flash added for a u32 and 1.3x faster for a runtime i32 (derived from page data) |
| **Workload** | Author: one write!/uwrite! of a string literal, an i32 or a two-field struct (Debug and pretty Debug) to a volatile writer in an exception handler, timed with the DWT cycle counter and sized by commenting the statement out. rust-fmt-size: a firmware image that writes one value into a heapless::String, built with and without each formatting call. |
| **Metric** | binary size (flash bytes); CPU cycles |
| **Hardware** | ARM Cortex-M3 at 8 MHz (author's timings); thumbv6m-none-eabi (Cortex-M0+, STM32G030) target for the size comparison |
| **OS** | bare metal |
| **Toolchain** | Author: nightly-2019-05-01, -C opt-level=3, lto = true, codegen-units = 1. rust-fmt-size: nightly (2023), opt-level = "z", lto = true, codegen-units = 1, panic = "abort", build-std with panic_immediate_abort |
| **Measured** | 2023-11-01 |
| **Last commit** | 2022-08-10 |
| **Platforms** | All Rust targets, no_std; aimed at microcontrollers (including 16-bit AVR and MSP430) |
| **Install** | cargo add ufmt |
| **Links** | [repository](https://github.com/japaric/ufmt) · [documentation](https://docs.rs/ufmt) · [benchmark](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md) |

## Verdict

The size claim holds up independently: in a 2023 comparison on a Cortex-M0 target, formatting a u32 added 296 bytes of flash with ufmt against 1744 with core::fmt, about 5.9x less. The '2-9x faster' claim comes only from the author's 2019 Cortex-M3 cycle counts, and the larger factors are for constant arguments: with runtime values the same table shows 1.3x for an i32 (295 vs 381 cycles) and 1.6x for Debug of a struct, with 4.5x only for pretty-printed Debug. Nobody has re-timed it, and core now has an optional size-optimized integer formatter.

**Why tier B:** The flash sizes come from an independent public repository with its build profile and target stated (toolchain only as 'nightly'); the speed numbers are first-party, with chip, nightly date and flags stated, from 2019.

## Use it when

- Microcontroller firmware where flash is tight and you format integers and simple Debug output: about 1.4 KB less flash per program for a u32 in the 2023 comparison
- Code that must be provably panic-free

## Skip it when

- You need width, padding, precision or named arguments, or full float formatting: ufmt does not support them, and its f32 support lives in a separate, limited crate
- Hosted programs where a kilobyte of code does not matter; the speed advantage for runtime integer values was 1.3x in 2019
- Builds that already use build-std, where core's optimize_for_size feature shrinks integer formatting without changing the API

## How it is fast

uwrite! expands to direct, generic calls on a Formatter<W: uWrite> instead of building fmt::Arguments and going through &mut dyn Write, so the compiler can inline everything and drop code that is never used. Integer formatting is a short digit loop without core's two-digit lookup table and padding, alignment and width handling, and generated code has no panicking branches.

## What it costs

- A separate trait hierarchy (uDisplay, uDebug, uWrite): types need their own impls or #[derive(uDebug)], and ecosystem crates mostly implement only core::fmt
- No formatting options beyond {:?}, {:#?}, {} and {:x}
- No MSRV guarantee

## Problems with the evidence

- The speed table is from a 2019 nightly on one Cortex-M3 and has not been repeated; core::fmt has changed since
- Several of the larger speedups format constants (0i32, Pair { x: 0, y: 0 }) that ufmt may partly fold at compile time
- Size results depend heavily on the program: a firmware that already links core::fmt for panics or logging saves less
- The f32 sizes compare core's full float formatting with ufmt_float's fixed-precision output, which is not the same feature

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> A (6-40x) smaller, (2-9x) faster and panic-free alternative to `core::fmt`
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/README.md)

> The benchmarks ran on a ARM Cortex-M3 chip (`thumbv7m-none-eabi`).
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> The benchmarks were compiled with `nightly-2019-05-01`, `-C opt-level=3`, `lto = true`,
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> The unit of time is one core clock cycle: 125 ns (8 MHz)
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!("Hello, world!")`                 |154 |~        |1906   |~        |248      |~       |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!("Hello, world!")`                |20  |**13.0%**|34     |**1.8%** |16       |**6.5%**|
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!(w, "{}", 0i32)`                   |256 |~        |1958   |~        |232      |~       |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!(w, "{}", 0i32)`                  |37  |**14.5%**|288    |**14.7%**|0        |**0%**  |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!(w, "{}", x)`                      |381 |~        |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!(w, "{}", x)`                     |295 |77.4%    |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!(w, "{:?}", Pair { x: 0, y: 0 })`  |996 |~        |4704   |~        |312      |~       |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!(w, "{:?}", Pair { x: 0, y: 0 })` |254 |**25.5%**|752    |**16.0%**|24       |**7.7%**|
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!(w, "{:?}", Pair { x, y })`        |1264|~        |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!(w, "{:?}", Pair { x, y })`       |776 |61.4%    |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`write!(w, "{:#?}", Pair { x, y })`       |3693|~        |
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> |`uwrite!(w, "{:#?}", Pair { x, y })`      |823 |**22.3%**|
>
> — [github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4a…](https://github.com/japaric/ufmt/blob/d95831b60c0d8f5d240bb74299171137faed4abe/src/lib.rs)

> - Compile with opt-level 'z' - Panic abort (and build the core lib with panic abort) - LTO is true (fat) - codegen units is 1
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/README.md)

> But the difference is that the fmt code is way more optimized for speed and sacrifices a lot of code size for it by including a lookup table and specializations for converting multiple digits at once.
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/README.md)

> targets = ["thumbv6m-none-eabi"]
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/fmt-comparison/rust-toolchain.toml)

> ||320|0|320|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |fmt-no-args|924|36|960|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |fmt-u32|1832|232|2064|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |fmt-i32|1872|232|2104|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |fmt-f32|9480|1700|11180|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |ufmt-no-args|376|4|380|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |ufmt-u32|616|0|616|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |ufmt-i32|648|0|648|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> |ufmt-f32|2144|12|2156|
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> *NOTE:* The f32 implementation has many limitations.
>
> — [github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167…](https://github.com/diondokter/rust-fmt-size/blob/99e8b81b18e04cecaa675e3167ae417e67731c04/results.md)

> # Choose algorithms that are optimized for binary size instead of runtime performance optimize_for_size = []
>
> — [github.com/rust-lang/rust/blob/9bf4d4d3d630807476ab9ee7f8716c866a50…](https://github.com/rust-lang/rust/blob/9bf4d4d3d630807476ab9ee7f8716c866a50e8c6/library/core/Cargo.toml)

</details>
