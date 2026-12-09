# Rust vs C on a Cortex-M7 (rustc/LLVM against arm-none-eabi-gcc, STM32H750B-DK)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust and C` · `MIT` · 🟢 active

> Controlled Rust-vs-C kernel benchmark on a Cortex-M7: Rust faster in 4 of 6 cases with I-cache on, slower in 2, kernel code 1.2-3x larger; no consistent winner.

| | |
|---|---|
| **Beats** | The same three kernels in C, compiled with arm-none-eabi-gcc 15.2.0 at -O3 or -Os with -flto, run on the same board and clock |
| **Claimed result** | DWT cycles, Rust vs C (ratio): I-cache on, -O3: CRC-32 24,622 vs 35,853 (0.69×), matmul 16,560 vs 13,967 (1.19×), sort 55,178 vs 66,931 (0.82×); I-cache on, -Os: CRC-32 50,191 vs 75,792 (0.66×), matmul 23,203 vs 31,668 (0.73×), sort 83,396 vs 50,974 (1.64×). Caches off, -O3: 49,263 vs 68,633 (0.72×), 19,101 vs 32,674 (0.58×), 174,953 vs 75,267 (2.32×); -Os: 73,774 vs 248,886 (0.30×), 108,452 vs 38,952 (2.78×), 88,676 vs 405,962 (0.22×). Kernel code size Rust vs C at -O3: 414 vs 136, 404 vs 308, 162 vs 64 bytes |
| **Workload** | CRC-32 (bitwise) over 1 KiB, 16x16 f32 matrix multiply and insertion sort of 256 u32, each run 50 times after a warm-up and timed with the DWT cycle counter; same LCG input data, outputs checksummed. |
| **Metric** | CPU cycles per kernel; kernel code size (bytes) |
| **Hardware** | STM32H750B-DK (Cortex-M7) on the 64 MHz internal oscillator, reset-default flash wait states, code in internal flash, data in DTCM |
| **OS** | bare metal (cortex-m-rt for Rust, own startup code for C) |
| **Toolchain** | rustc 1.98.1 (thumbv7em-none-eabihf, opt-level 3 or s, fat LTO, codegen-units 1, panic=abort, bounds checks on) vs arm-none-eabi-gcc 15.2.0 (-O3 or -Os, -flto, -ffp-contract=off) |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-01 |
| **Platforms** | STM32H750B-DK (Cortex-M7); the method ports to any Cortex-M with a DWT cycle counter |
| **Install** | Clone the repository; cargo run --release in rust/ and make flash in c/, with probe-rs |
| **Links** | [repository](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK) · [benchmark](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md) |

## Verdict

There is no consistent winner, so 'Rust is as fast as C on microcontrollers' holds only on average. With the instruction cache on, Rust is faster in four of six kernel/profile cases (CRC-32 0.66-0.69x C's cycles) and slower in two (matmul -O3 1.19x, insertion sort -Os 1.64x). With caches off, ratios swing from 0.22x to 2.78x because flash fetch and loop alignment dominate. Rust's kernel code is 1.2-3x larger.

**Why tier A:** Independent, public and reproducible: both programs, ELFs and logs are published, compilers and probe-rs versions, board, clock and flags are pinned, and outputs are checksummed; three small kernels on one board.

## Use it when

- Deciding whether a hot loop needs to stay in C: on this M7, Rust matched or beat GCC in most kernels once the I-cache was on
- Reproducing a fair language comparison on your own chip: the harness pins clocks, caches, LTO, FP contraction and inlining

## Skip it when

- Drawing conclusions about whole applications: three small kernels on one board
- Code size is the constraint: Rust's kernels were 1.2-3x larger

## How it is fast

Neither language is inherently faster here: differences come from code generation and memory layout. LLVM won CRC-32 in every configuration, GCC's post-decrement addressing beat LLVM's index arithmetic in the size-optimised insertion sort, and with caches off whichever loop straddled a 32-byte flash line lost.

## What it costs

- Rust bounds checks were left on; they were not the cause of any gap measured, but add code

## Problems with the evidence

- Three C-style kernels; idiomatic Rust (iterators) may differ
- Caches-off results are dominated by flash fetch, and the flash-line explanation was not yet tested by realigning loops
- Data cache never enabled; code always runs from internal flash, not ITCM

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | CRC-32, 1 KiB | 49,263 vs 68,633 (0.72×) | 73,774 vs 248,886 (0.30×) | 24,622 vs 35,853 (0.69×) | 50,191 vs 75,792 (0.66×) |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> | matmul 16×16 f32 | 19,101 vs 32,674 (0.58×) | 108,452 vs 38,952 (2.78×) | 16,560 vs 13,967 (1.19×) | 23,203 vs 31,668 (0.73×) |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> | sort 256 u32 | 174,953 vs 75,267 (2.32×) | 88,676 vs 405,962 (0.22×) | 55,178 vs 66,931 (0.82×) | 83,396 vs 50,974 (1.64×) |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> | CRC-32 | 414 vs 136 | 60 vs 48 |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> | matmul | 404 vs 308 | 96 vs 80 |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> | sort | 162 vs 64 | 84 vs 44 |
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> Toolchain: rustc 1.98.1 (48a229cea 2026-09-01), arm-none-eabi-gcc (Fedora 15.2.0-4.fc44) 15.2.0, probe-rs <0.32.0>.
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> With the instruction cache on, the ratios shrink to 0.66×–1.64×, and Rust is faster in four of the six cases.
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> **Code size:** Rust's kernel code is 1.2×–3× larger than C's.
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/README.md)

> board: STM32H750B-DK, probe-rs chip STM32H750ZB, default 64 MHz internal clock, flash wait states at reset default
>
> — [github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c…](https://github.com/stiiven-dev/Rust-vs-C-on-the-STM32H750B-DK/blob/b5fb788c66bbc4ee92168d62af2ea89c3c644ded/results/environment.txt)

</details>
