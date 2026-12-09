# Raven (Uxn virtual machine, against the uxnemu reference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Uxn VM in safe Rust that beats the C reference emulator by 12-23%, with assembly backends 1.6-1.8x faster on AArch64.

| | |
|---|---|
| **Beats** | uxnemu, the reference Uxn/Varvara emulator in C |
| **Claimed result** | M1, fib.tal / mandelbrot.tal: uxnemu 1.57 s / 2.03 s, raven-uxn safe Rust 1.38 s / 1.56 s, AArch64 assembly 1.00 s / 1.10 s; x86-64: Rust 4.28 ms / 341 ms vs assembly 1.70 ms / 187 ms |
| **Workload** | fib.tal (first 35 Fibonacci numbers) and mandelbrot.tal (672 x 512) timed inside the VM's entry vector |
| **Metric** | wall time |
| **Hardware** | Apple M1 MacBook (AArch64); unnamed x86-64 machine for the 2026 backend |
| **OS** | macOS |
| **Measured** | 2024-07 |
| **Last commit** | 2026-04-11 |
| **Platforms** | Any Rust target (no_std interpreter); assembly backends for AArch64 and x86-64; WASM |
| **Install** | cargo add raven-uxn |
| **Links** | [repository](https://github.com/mkeeter/raven) · [documentation](https://docs.rs/raven-uxn) · [benchmark](https://www.mattkeeter.com/blog/2024-07-12-interpreter/) |

## Verdict

On an M1 MacBook, raven-uxn's safe-Rust interpreter ran fib.tal in 1.38 s and mandelbrot.tal in 1.56 s against uxnemu's 1.57 s and 2.03 s (12-23% faster), and its hand-written AArch64 assembly backend in 1.00 s and 1.10 s (1.6-1.8x, derived from page data). The later x86-64 assembly backend is compared only with the Rust interpreter (1.8-2.5x), not with uxnemu, although the README states 2x against the reference.

**Why tier C:** First-party blog posts with the ROMs and timing method (instrumented entry vector) described and the code public; the machine is an M1 laptop, but no compiler versions or uxnemu build flags are given, and the x86 numbers lack a reference baseline.

## Use it when

- Running Uxn/Varvara ROMs, natively or in a browser

## Skip it when

- You need the unsafe assembly backends on targets other than AArch64 or x86-64

## How it is fast

The safe interpreter is a #[no_std] match-dispatch loop whose opcode handlers take their mode flags as const generics, so all 256 variants are monomorphized and inlined into one loop that keeps key state in registers; the native backends keep VM state in registers and dispatch threaded-code style at the end of each opcode handler, in hand-written AArch64 and x86-64 assembly with Rust shims.

## What it costs

- Assembly backends are unsafe and feature-gated; the tailcall backend needs nightly

## Problems with the evidence

- Two CPU-bound ROMs; the x86-64 comparison is against the Rust interpreter, not uxnemu
- 2024 timings on the author's laptop

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> It is 10-20% faster than   the [reference implementation](https://git.sr.ht/~rabbits/uxn/tree/main/item/src)   for CPU-heavy workloads
>
> — [github.com/mkeeter/raven/blob/14dbcbeb38cf15fa941f35095f6acf944252f…](https://github.com/mkeeter/raven/blob/14dbcbeb38cf15fa941f35095f6acf944252f4b3/README.md)

> (40-50% faster for AArch64, 2× faster for   x86)
>
> — [github.com/mkeeter/raven/blob/14dbcbeb38cf15fa941f35095f6acf944252f…](https://github.com/mkeeter/raven/blob/14dbcbeb38cf15fa941f35095f6acf944252f4b3/README.md)

> uxnemu (reference) AArch64 1.57 s 2.03 s
>
> — [mattkeeter.com/blog/2024-07-12-interpreter/](https://www.mattkeeter.com/blog/2024-07-12-interpreter/)

> raven-uxn (baseline) AArch64 1.38 s 1.56 s
>
> — [mattkeeter.com/blog/2024-07-12-interpreter/](https://www.mattkeeter.com/blog/2024-07-12-interpreter/)

> raven-uxn (assembly) AArch64 1.00 s 1.10 s
>
> — [mattkeeter.com/blog/2024-07-12-interpreter/](https://www.mattkeeter.com/blog/2024-07-12-interpreter/)

> My home machine is an M1 Macbook
>
> — [mattkeeter.com/blog/2024-07-12-interpreter/](https://www.mattkeeter.com/blog/2024-07-12-interpreter/)

> Both of these programs do all of their computation at startup, so I added instrumentation to print time spent in the entry vector
>
> — [mattkeeter.com/blog/2024-07-12-interpreter/](https://www.mattkeeter.com/blog/2024-07-12-interpreter/)

> Rust 4.28 ms 341 ms
>
> — [mattkeeter.com/blog/2026-03-15-uxn/](https://www.mattkeeter.com/blog/2026-03-15-uxn/)

> x86 (improved) 1.70 ms 187 ms
>
> — [mattkeeter.com/blog/2026-03-15-uxn/](https://www.mattkeeter.com/blog/2026-03-15-uxn/)

</details>
