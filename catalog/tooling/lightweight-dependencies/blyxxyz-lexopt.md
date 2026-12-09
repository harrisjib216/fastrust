# lexopt (minimal argument parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> One-file, dependency-free argument lexer; a small app builds cold in 329ms against 3s with clap, at the cost of writing your own help and validation.

| | |
|---|---|
| **Beats** | clap 4.5.60 with its builder API (clap_derive for the derive variant) |
| **Claimed result** | Debug build of the same small CLI app: lexopt 329ms full and 124ms incremental vs clap 3s and 170ms, clap_derive 4s and 182ms (about 9x faster cold than clap); pico-args 300ms and 123ms; release-binary overhead 37 KiB vs 574 KiB; parse time 2ms for both (ratio derived from page data) |
| **Workload** | argparse-rosetta-rs: the same small command-line app written with each parser; hyperfine (one warm-up, at least five runs) times cargo build -j 8 after cargo clean (full) and after touching app.rs (incremental); overhead is release binary size minus a no-op app. |
| **Metric** | build time; binary size |
| **Hardware** | 8-CPU x86_64 machine (model not stated) |
| **OS** | Linux 6.17.9 |
| **Toolchain** | rustc 1.94.0 (2026-03-02), debug profile for build times, release for size |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-02-28 |
| **Platforms** | portable; handles non-UTF-8 arguments (OsString) on Unix and Windows |
| **Install** | cargo add lexopt |
| **Links** | [repository](https://github.com/blyxxyz/lexopt) · [documentation](https://docs.rs/lexopt) · [benchmark](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md) |

## Verdict

In argparse-rosetta-rs, which clap's maintainer runs, a small app built cold in 329ms with lexopt against 3s with clap and 4s with clap_derive, and its release binary carried 37 KiB of parser overhead against 574 KiB. The speed comes from doing less: no help text, suggestions or completions, and incremental rebuilds differ by only 46 ms.

**Why tier B:** Independent of lexopt: the benchmark belongs to the clap project's maintainer, with public code (hyperfine over cargo build), rustc 1.94.0, Linux and 8 jobs stated; the CPU model isn't given and the README rounds builds over a second to whole seconds.

## Use it when

- Small tools and build helpers where clean-build time or binary size matters
- Programs that must handle non-UTF-8 arguments exactly and want full control over argument order

## Skip it when

- You want generated --help, suggestions, shell completions and colored errors: clap provides them
- clap is already in your dependency tree through another crate, so you pay its build cost anyway
- Incremental rebuilds are your bottleneck: 124ms vs 170ms

## How it is fast

lexopt is a single file with no dependencies and no macros: it yields options and values one at a time and leaves matching, help text and errors to your own match statement. There is no proc-macro, syn or styling stack to compile and almost no code to link.

## What it costs

- No help generation or error suggestions
- More boilerplate: a hand-written match over parsed arguments
- No derive API

## Problems with the evidence

- Build times over a second are rounded to whole seconds in the README (3s for clap, 4s for clap_derive)
- One run set on one machine; the overhead is lower when the app shares dependencies with its parser
- pico-args (300ms full, 24 KiB) is about as light but has had no release since 2022

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> lexopt | 37 KiB | 329ms *(full)* <br/>124ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap | 574 KiB | 3s *(full)* <br/>170ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap_derive | 596 KiB | 4s *(full)* <br/>182ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> pico-args | 24 KiB | 300ms *(full)* <br/>123ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> *System: Linux 6.17.9-76061709-generic (x86_64), rustc 1.94.0 (4a4ef493e 2026-03-02) w/ `-j 8`*
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Overhead will be lower if your application shares dependencies with your argument parsing library.
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Small: one file, no dependencies, no macros. Easy to audit or vendor.
>
> — [github.com/blyxxyz/lexopt/blob/f52c6a620b59dcadb01701c039cd4b270e2d…](https://github.com/blyxxyz/lexopt/blob/f52c6a620b59dcadb01701c039cd4b270e2d5966/README.md)

</details>
