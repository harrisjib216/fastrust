# bpaf (combinatoric and derive argument parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A clap alternative with generated help and completions; its combinatoric API builds a small app in 831ms against clap's 3s, but its derive API is no faster to build than clap_derive.

| | |
|---|---|
| **Beats** | clap 4.5.60 with its builder API, and clap_derive for the derive variant |
| **Claimed result** | Debug build of the same small CLI app: bpaf (combinatoric) 831ms full and 137ms incremental vs clap builder 3s and 170ms (about 3.6x faster cold, derived from page data); bpaf_derive 4s and 140ms vs clap_derive 4s and 182ms; release-binary overhead 256 KiB (bpaf) and 253 KiB (bpaf_derive) vs 574 KiB (clap) and 596 KiB (clap_derive); parse time 2ms for all |
| **Workload** | argparse-rosetta-rs: the same small command-line app written with each parser; hyperfine (one warm-up, at least five runs) times cargo build -j 8 after cargo clean (full) and after touching app.rs (incremental); overhead is release binary size minus a no-op app. bpaf 0.9.23. |
| **Metric** | build time; binary size |
| **Hardware** | 8-CPU x86_64 machine (model not stated) |
| **OS** | Linux 6.17.9 |
| **Toolchain** | rustc 1.94.0 (2026-03-02), debug profile for build times, release for size |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-11-12 |
| **Platforms** | portable; dynamic completion for bash, zsh, fish and elvish |
| **Install** | cargo add bpaf (add --features derive for the derive macro) |
| **Links** | [repository](https://github.com/pacak/bpaf) · [documentation](https://docs.rs/bpaf) · [benchmark](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md) |

## Verdict

In argparse-rosetta-rs, run by clap's maintainer, bpaf's combinatoric API built a small app cold in 831ms against 3s for clap's builder, with 256 KiB of binary overhead against 574 KiB. With the derive API the build-time gap disappears (4s for both bpaf_derive and clap_derive), so the build-time win holds only if you give up derive; the binary is still less than half clap's.

**Why tier B:** Independent of bpaf: the benchmark belongs to the clap project's maintainer, with public code (hyperfine over cargo build), rustc 1.94.0, Linux and 8 jobs stated; the CPU model isn't given and the README rounds builds over a second to whole seconds.

## Use it when

- You want generated --help and completions but a lighter build than clap's builder API, and are happy to write parsers as combinators
- Binary size matters and you need more than a bare lexer: 256 KiB overhead against clap's 574 KiB

## Skip it when

- You plan to use the derive API to save build time: bpaf_derive took 4s, the same as clap_derive
- You only need a few flags: pico-args (300ms, 24 KiB) or lexopt (329ms, 37 KiB) are far lighter
- clap is already in your dependency tree through another crate

## How it is fast

The combinatoric API builds parsers from plain functions and combinators, so without the derive feature there is no proc-macro and no syn to compile; help, errors and completions are generated from the same parser values with a smaller formatting and styling stack than clap's.

## What it costs

- The combinatoric API is less familiar than clap's builder and its type errors can be hard to read
- Smaller ecosystem of integrations than clap

## Problems with the evidence

- Build times over a second are rounded to whole seconds in the README, so 4s vs 4s for the derive variants hides any difference under a second
- Measured bpaf 0.9.23; the crate is now at 0.9.29
- One run set on one machine; the overhead is lower when the app shares dependencies with its parser

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> bpaf | 256 KiB | 831ms *(full)* <br/>137ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> bpaf_derive | 253 KiB | 4s *(full)* <br/>140ms *(incremental)* | 2ms | Y |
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

> lexopt | 37 KiB | 329ms *(full)* <br/>124ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> v0.9.23
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> *System: Linux 6.17.9-76061709-generic (x86_64), rustc 1.94.0 (4a4ef493e 2026-03-02) w/ `-j 8`*
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Overhead will be lower if your application shares dependencies with your argument parsing library.
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Lightweight and flexible command line argument parser with derive and combinatoric style API
>
> — [github.com/pacak/bpaf/blob/9af940c2ab46ae0a8b141d7e50a2654ab6b6cd8e…](https://github.com/pacak/bpaf/blob/9af940c2ab46ae0a8b141d7e50a2654ab6b6cd8e/README.md)

</details>
