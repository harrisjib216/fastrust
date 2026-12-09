# iced-x86 (x86/x64 decoder, disassembler and assembler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Disassemblers and instruction decoders](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust x86/x64 decoder, formatter and assembler that decoded at 257 MB/s and disassembled to text at 149 MB/s, 10.6x Capstone, in its authors' 2021 benchmark.

| | |
|---|---|
| **Beats** | Capstone (C), the usual disassembler behind the capstone crate, plus Zydis, Intel XED, bddisasm, diStorm, udis86, BeaEngine and the Rust yaxpeax-x86, each built from the benchmark repository's pinned submodules |
| **Claimed result** | Decode only: iced (Rust) 256.69 MB/s vs yaxpeax (Rust) 182.08 MB/s, diStorm 92.17 MB/s, XED 55.39 MB/s, Zydis 34.19 MB/s (Zydis (min) 61.33 MB/s); Capstone does not support decode only. Decode + format: iced 149.21 MB/s vs diStorm 58.85 MB/s, yaxpeax 40.05 MB/s, Zydis 22.24 MB/s, XED 15.67 MB/s, Capstone 14.02 MB/s. That is 10.6x Capstone, 6.7x Zydis and 9.5x XED when formatting, and 4.6x XED and 7.5x Zydis on decode alone (derived from page data). |
| **Workload** | Decode, or decode and format to text, every instruction in the 64-bit code section of xul.dll from Firefox 86.0.1 (77 MB) |
| **Metric** | throughput (MB/s) |
| **Hardware** | Intel Core i5-6600K |
| **OS** | Kubuntu 21.04 |
| **Toolchain** | gcc 10.3.0 for the C libraries; Rust 1.52.1 with lto = true, codegen-units = 1, opt-level = 3 for iced |
| **Measured** | 2021-06 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any Rust target; no_std with alloc and WebAssembly; MSRV 1.64. Also published for .NET, Python, JavaScript (wasm) and Java |
| **Install** | cargo add iced-x86 |
| **Links** | [repository](https://github.com/icedland/iced) · [documentation](https://docs.rs/iced-x86) · [benchmark](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md) |

## Verdict

In the iced authors' disas-bench run on Linux, iced decoded Firefox's 77 MB xul.dll code section at 256.69 MB/s, 1.4x yaxpeax and 4.6x Intel XED, and decoded plus formatted at 149.21 MB/s against 14.02 MB/s for Capstone (10.6x). The run is from 2021 and iced's format path used its specialised fast formatter, so the gap to current Zydis or Capstone releases is unmeasured.

**Why tier A:** Public benchmark repository with per-library harnesses and pinned submodules; OS, gcc and Rust versions, CPU and input file are stated. Maintained by the iced project, so first-party.

## Use it when

- Disassembling or analysing large x86 binaries where Capstone's speed is the bottleneck
- You want x86 decoding without a C dependency, including no_std and wasm

## Skip it when

- You need architectures other than x86/x64, which Capstone covers
- You need formatted output that reassembles in several syntaxes at full speed: the benchmarked formatter is the fast masm-style one, and the README puts the other formatters at about 3.3x slower

## How it is fast

Decoding is table-driven over opcode handlers generated from a machine-readable instruction database, into a fixed 40-byte Instruction with no heap allocation. The SpecializedFormatter used in the benchmark is generic over a compile-time options trait, so formatting branches on options are resolved at compile time.

## What it costs

- x86 and x64 only
- A large crate: the full feature set (all formatters, encoder, instruction info) adds noticeable compile time and binary size unless features are trimmed

## Problems with the evidence

- Five years old: Rust 1.52.1 and library versions pinned in 2021; Zydis 4 and Capstone 5 and 6 have been released since
- The benchmark is maintained by the iced project; competing harnesses may not use each library's fastest mode, which the README invites PRs to fix
- iced's decode+format row uses SpecializedFormatter (the fast_fmt feature), while other libraries use their regular formatters
- An earlier Windows/MSVC run (commit a865849) linked from the iced README gave 257.07 MB/s decode and 135.71 MB/s decode+format, the same ranking

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Kubuntu 21.04, gcc 10.3.0, Rust 1.52.1, i5-6600K.
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> Test file: xul.dll from Firefox 86.0.1.7739 (77MB code section).
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> iced (Rust) | 256.69 MB/s | 100.00% yaxpeax (Rust) | 182.08 MB/s | 70.93% diStorm (C) | 92.17 MB/s | 35.91% udis86 (C) | 80.72 MB/s | 31.44% Zydis (min) (C) | 61.33 MB/s | 23.89% XED (C) | 55.39 MB/s | 21.58% bddisasm (C) | 35.48 MB/s | 13.82% Zydis (C) | 34.19 MB/s | 13.32%
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> `BeaEngine (C)`, `Capstone (C)` don't support `decode only`.
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> iced (Rust) | 149.21 MB/s | 100.00% diStorm (C) | 58.85 MB/s | 39.44% yaxpeax (Rust) | 40.05 MB/s | 26.84% Zydis (C) | 22.24 MB/s | 14.91% bddisasm (C) | 16.00 MB/s | 10.72% XED (C) | 15.67 MB/s | 10.50% Capstone (C) | 14.02 MB/s | 9.39%
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> If you feel like the benchmark for a lib doesn't drive it to its full potential or treats it unfairly, I'd be happy to accept PRs with improvements!
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/README.md)

> codegen-units = 1 opt-level = 3 lto = true
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/bench/iced-x86/Cargo.toml)

> type Formatter = SpecializedFormatter<TraitOptions>;
>
> — [github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5…](https://github.com/icedland/disas-bench/blob/689f3c8c35af290a397d41423ffdc5a07921587c/bench/iced-x86/src/main.rs)

> iced (Rust) | 257.07 MB/s | 100.00%
>
> — [github.com/icedland/disas-bench/blob/a865849deacfb6c33ee0e78f3a3ad7…](https://github.com/icedland/disas-bench/blob/a865849deacfb6c33ee0e78f3a3ad7f4c82099f5/README.md)

> iced (Rust) | 135.71 MB/s | 100.00%
>
> — [github.com/icedland/disas-bench/blob/a865849deacfb6c33ee0e78f3a3ad7…](https://github.com/icedland/disas-bench/blob/a865849deacfb6c33ee0e78f3a3ad7f4c82099f5/README.md)

> Blazing fast: Decodes >250 MB/s and decode+format >130 MB/s
>
> — [github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa20…](https://github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa2022a/src/rust/iced-x86/README.md)

> Enables [`SpecializedFormatter<TraitOptions>`] (and [`FastFormatter`]) (masm syntax) which is ~3.3x faster than the other formatters (the time includes decoding + formatting).
>
> — [github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa20…](https://github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa2022a/src/rust/iced-x86/README.md)

> Small decoded instructions, only 40 bytes and the decoder doesn't allocate any memory
>
> — [github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa20…](https://github.com/icedland/iced/blob/72454427952bbd7bc545e9c110b7c803faa2022a/src/rust/iced-x86/README.md)

</details>
