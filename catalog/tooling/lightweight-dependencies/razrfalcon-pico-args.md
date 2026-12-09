# pico-args (minimal argument parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> A tiny, dependency-free argument parser; a small app builds cold in 300ms against 3s with clap and adds 24 KiB instead of 574 KiB.

| | |
|---|---|
| **Beats** | clap 4.5.60 with its builder API (clap_derive for the derive variant) |
| **Claimed result** | Debug build of the same small CLI app: pico-args 300ms full and 123ms incremental vs clap 3s and 170ms, clap_derive 4s and 182ms (about 10x faster cold than clap, derived from page data); release-binary overhead 24 KiB vs 574 KiB for clap and 596 KiB for clap_derive; parse time 2ms for all three |
| **Workload** | argparse-rosetta-rs: the same small command-line app written with each parser; hyperfine (one warm-up, at least five runs) times cargo build -j 8 after cargo clean (full) and after touching app.rs (incremental); overhead is release binary size minus a no-op app. The pico-args app enables the eq-separator feature. |
| **Metric** | build time; binary size |
| **Hardware** | 8-CPU x86_64 machine (model not stated) |
| **OS** | Linux 6.17.9 |
| **Toolchain** | rustc 1.94.0 (2026-03-02), debug profile for build times, release for size |
| **Measured** | 2026-03-09 |
| **Last commit** | 2023-10-19 |
| **Platforms** | portable; no dependencies, forbids unsafe, accepts non-UTF-8 arguments |
| **Install** | cargo add pico-args |
| **Links** | [repository](https://github.com/RazrFalcon/pico-args) · [documentation](https://docs.rs/pico-args) · [benchmark](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md) |

## Verdict

In argparse-rosetta-rs, run by clap's maintainer, the same small app built cold in 300ms with pico-args against 3s with clap and 4s with clap_derive, and the release binary carried 24 KiB of parser overhead against 574 KiB. It is fast because it does almost nothing: no help text, no validation, and arguments matched in whatever order the code asks for them; incremental rebuilds differ by under 50 ms.

**Why tier B:** Independent of pico-args: the benchmark belongs to the clap project's maintainer, with public code (hyperfine over cargo build), rustc 1.94.0, Linux and 8 jobs stated; the CPU model isn't given and the README rounds builds over a second to whole seconds.

## Use it when

- Small tools, build scripts and helpers where cold build time or binary size matters
- Programs with a handful of flags and options that don't need generated --help

## Skip it when

- You need generated help, shell completions, suggestions or strict validation: clap provides them
- Your argument grammar is ambiguous: pico-args parses in the order your code asks, so '--arg1 --arg2 value' can bind the wrong value
- clap is already in your dependency tree through another crate

## How it is fast

pico-args is a few hundred lines with no dependencies and no macros: it holds the argument list and removes flags, options and free arguments as your code asks for them. There is no help generator, no proc-macro and no styling or suggestion machinery to compile or link.

## What it costs

- No help generation
- Only flags, options, free arguments and subcommands
- Order-dependent parsing can mis-assign values when an option's value looks like a flag

## Problems with the evidence

- Build times over a second are rounded to whole seconds in the README (3s for clap, 4s for clap_derive)
- One run set on one machine; the overhead is lower when the app shares dependencies with its parser
- lexopt (329ms, 37 KiB) and xflags (539ms, 23 KiB) are in the same class and more recently maintained
- Parse time is 2ms for every parser in the table, so runtime speed is not a reason to choose it

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> pico-args | 24 KiB | 300ms *(full)* <br/>123ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap | 574 KiB | 3s *(full)* <br/>170ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap_derive | 596 KiB | 4s *(full)* <br/>182ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> lexopt | 37 KiB | 329ms *(full)* <br/>124ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> xflags | 23 KiB | 539ms *(full)* <br/>123ms *(incremental)* | 1ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> *System: Linux 6.17.9-76061709-generic (x86_64), rustc 1.94.0 (4a4ef493e 2026-03-02) w/ `-j 8`*
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Overhead will be lower if your application shares dependencies with your argument parsing library.
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> The core idea of `pico-args` is to provide some "sugar" for arguments parsing without a lot of overhead (binary or compilation time wise).
>
> — [github.com/RazrFalcon/pico-args/blob/ee9e334fdd5bd5dac16ec882ec4bce…](https://github.com/RazrFalcon/pico-args/blob/ee9e334fdd5bd5dac16ec882ec4bced1d6c11bc9/README.md)

> If your parser tries to parse `--arg1` as key-value first, than its value would be `--arg2` and not `value`, because the parser simply takes the "next" argument.
>
> — [github.com/RazrFalcon/pico-args/blob/ee9e334fdd5bd5dac16ec882ec4bce…](https://github.com/RazrFalcon/pico-args/blob/ee9e334fdd5bd5dac16ec882ec4bced1d6c11bc9/README.md)

</details>
