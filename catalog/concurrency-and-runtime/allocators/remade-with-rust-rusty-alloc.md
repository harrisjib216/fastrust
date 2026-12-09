# rusty_alloc (pure-Rust mimalloc remake)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust remake of mimalloc v2.4.5; 0.81x glibc malloc's instructions on lua and perl, and 1.4x to 3.9x faster than esp-alloc on an ESP32-S3.

| | |
|---|---|
| **Beats** | glibc malloc on Linux (mimalloc v2.4.5 and jemalloc 5.3.0 also measured), dlmalloc on wasm32, and esp-alloc 0.11 on the ESP32-S3 |
| **Claimed result** | Whole-program instructions under callgrind, rusty_alloc relative to glibc malloc: lua 0.809, perl 0.810, sqlite 0.988; relative to mimalloc: 0.957, 0.988, 0.995. Allocator-only instructions vs mimalloc: 0.44 / 0.68 / 0.71. ESP32-S3 at 240 MHz, ns per allocate/free pair vs esp-alloc: 32 B 1,638 vs 595 (2.75x), churn 3,987 vs 1,011 (3.94x), 2048 B 1,638 vs 1,134 (1.44x); esp-alloc's minimum heap is 8 KiB against 64 KiB. wasm32 churn ~71-78 ns vs ~10-15 ns (4.9-7.3x faster), 2048 B tight loop 0.55-0.83x as fast as dlmalloc. |
| **Workload** | LD_PRELOADed lua, perl and sqlite runs counted under callgrind on x86-64 Linux; allocate/free micro-workloads on an ESP32-S3 and in a wasm module under node |
| **Metric** | instructions retired (Linux), and nanoseconds per allocate/free pair (ESP32-S3, wasm32) |
| **Hardware** | x86-64 (CPU not stated; instruction counts); Seeed XIAO ESP32-S3 Sense at 240 MHz |
| **OS** | Linux (callgrind runs); bare metal (ESP32-S3) |
| **Toolchain** | Rust 1.100.0 (pinned in rust-toolchain.toml) |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, macOS, Windows, wasm32 and bare-metal no_std targets such as the ESP32-S3 |
| **Install** | cargo add rusty_alloc-api, then #[global_allocator] static ALLOC: rusty_alloc_api::RustyAlloc = rusty_alloc_api::RustyAlloc; |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_alloc) · [documentation](https://docs.rs/rusty_alloc) · [benchmark](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md) |

## Verdict

Against glibc malloc, the default it replaces on Linux, the README's whole-program numbers are instructions retired under callgrind, not time: lua and perl run 0.81x glibc's instructions and sqlite 0.99x, and against mimalloc the whole-program figure is 0.957x to 0.995x. Wall-clock wins are shown only on an ESP32-S3 (1.44x to 3.94x faster than esp-alloc, which needs an eighth of the RAM) and on a wasm churn loop (4.9x to 7.3x faster than dlmalloc, slower on 2 KB tight loops); the adoption figures in its README are not backed by published measurements.

**Why tier A:** Harness scripts in the repository, a pinned toolchain (Rust 1.100), deterministic callgrind instruction counts with the competitor versions named, and the embedded board and clock stated; first-party.

## Use it when

- You want one pure-Rust allocator across Linux, Windows, wasm and microcontrollers without a C toolchain
- Bare-metal firmware with RAM to spare that churns small allocations

## Skip it when

- You already use mimalloc on Linux: the whole-program difference was 0.5% to 4.3% of instructions
- The microcontroller is short of RAM: it needs a 64 KiB region where esp-alloc runs in 8 KiB, and it returned 357 NULLs in a hostile churn test where esp-alloc returned none
- Your wasm module mostly does tight 2 KB alloc/free loops, where dlmalloc was faster

## How it is fast

It follows mimalloc's design: memory is carved into segments of pages that each serve one size class, every page keeps sharded free lists, and a thread frees into its own page without locks while frees from other threads go to a separate lock-free list. The free fast path is a handful of instructions, and freed spans are held for a purge delay so loops that free and reallocate do not fault pages back in.

## What it costs

- Higher committed memory than the Windows heap (1.07x to 1.29x peak) because freed memory is kept for 10 ms
- Needs three build flags on bare metal, one of which silently breaks allocation if forgotten

## Problems with the evidence

- Linux and macOS comparisons are instruction counts, not wall-clock time
- All measurements are by the crate's authors
- Adoption and speedup claims for downstream products in the README (for example a 54% speed increase in a serde fork) come with no published measurements

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Instructions retired under callgrind, x86-64 Linux, `LD_PRELOAD`, Rust 1.100.
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> | workload | vs mimalloc | vs jemalloc | vs glibc | |---|---:|---:|---:| | lua | **0.957** | **0.829** | 0.809 | | perl | **0.988** | **0.889** | 0.810 | | sqlite | **0.995** | **0.976** | 0.988 |
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> | lua | 3.3 % | **0.44** | 0.957 | 0.92 | | perl | 2.7 % | **0.68** | 0.988 | 0.96 | | sqlite | 1.2 % | **0.71** | 0.995 | 0.98 |
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> Measured 2026-12-02 (2.7.0) against the mimalloc v2.4.5 oracle build and jemalloc 5.3.0.
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> Everything below was measured on a **Seeed XIAO ESP32-S3 Sense at 240 MHz**, against **`esp-alloc` 0.11**, the standard allocator for the `esp-hal` bare-metal track.
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> | 32 B alloc/free, one size | 1,638 | **595** | **2.75x** |
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> | **churn: 64 live, random sizes 8-512 B, random replacement** | 3,987 | **1,011** | **3.94x** | | 2048 B alloc/free | 1,638 | **1,134** | **1.44x** |
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> needs a **64 KiB** RAM floor vs 8 KiB
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> **357 NULLs** in 50,000 hostile churn allocations vs 0
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> | **churn: 64 live blocks, random 8-512 B** | ~71-78 ns | ~10-15 ns | **4.9-7.3x faster** | | 2048 B tight alloc/free | ~9-14 ns | ~16-22 ns | 0.55-0.83x |
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> peak commit **1.07–1.29×** the Windows heap's
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

> [Rusty_JSON_Turbo](https://github.com/Remade-With-Rust/rusty_json_turbo) is a Serde fork, and saw a 54% top speed increase by implementing > `rusty_alloc`.
>
> — [github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657d…](https://github.com/remade-with-rust/rusty_alloc/blob/c0bb8a4a9ab0181f44657de05288fcbc92492151/README.md)

</details>
