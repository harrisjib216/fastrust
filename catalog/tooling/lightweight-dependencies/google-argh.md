# argh (derive-based argument parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Derive-based argument parser from Google that adds 38 KiB to a release binary against clap's 574-596 KiB, about 15x less; full debug builds are no faster than clap's.

| | |
|---|---|
| **Beats** | clap 4.5.60 with its derive API (clap_derive, the closest match to argh's style) and its builder API |
| **Claimed result** | Release-binary overhead of the same small CLI app: argh 38 KiB vs clap 574 KiB and clap_derive 596 KiB (about 15x smaller, derived from page data); debug build 4s full and 138ms incremental vs clap 3s and 170ms, clap_derive 4s and 182ms; parse time 2ms for all three |
| **Workload** | argparse-rosetta-rs's example app (a required number option, an optional number, a validated width with a default, and positional paths) written once per parser; overhead is the release binary's size above a parser-free null app (0 KiB), build times are hyperfine runs of cargo build after cargo clean (full) or touching app.rs (incremental), and parse time is a release-binary run |
| **Metric** | binary size overhead (KiB), debug build time, parse time |
| **Hardware** | 8-CPU x86_64 machine (model not stated) |
| **OS** | Linux 6.17.9 (x86_64) |
| **Toolchain** | rustc 1.94.0 (2026-03-02); debug profile for build times, release for size |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-05-27 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add argh |
| **Links** | [repository](https://github.com/google/argh) · [documentation](https://docs.rs/argh) · [benchmark](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md) |

## Verdict

argh claims only to be optimized for code size, and that holds in the independent argparse-rosetta-rs run: it added 38 KiB to a release binary against 574 KiB for clap and 596 KiB for clap_derive, about 15x less. It is not a build-time win: a full debug build took 4s, the same as clap_derive and longer than clap's builder API (3s), though incremental rebuilds were somewhat quicker (138ms vs 170-182ms).

**Why tier B:** Independent of argh: the benchmark is maintained in the rosetta-rs organization by clap's maintainer, with public code (hyperfine over cargo build, binary size of a release build), rustc 1.94.0, Linux and 8 jobs stated; the CPU model isn't given and builds over a second are rounded to whole seconds.

## Use it when

- Binary size matters (small tools, embedded Linux, many little binaries) and you want derive-style argument structs
- You follow Fuchsia-style command-line conventions, which argh is designed to conform to

## Skip it when

- You want faster clean builds: argh's proc macro made a full debug build as slow as clap_derive in this run, and builder-style parsers such as lexopt, pico-args or clap_lex built in about a third of a second
- You need invalid-UTF-8 arguments, shell completions, colored help or typo suggestions
- Your app already depends on clap through other crates, where the size saving shrinks

## How it is fast

The derive macro generates direct parsing code for each struct and the runtime library is small: there is no color, suggestion, completion or rich help-layout machinery to link in, so little code lands in the binary.

## What it costs

- No support for non-UTF-8 arguments (the table's Invalid UTF-8 column is N)
- Opinionated syntax and help format with fewer features than clap

## Problems with the evidence

- The run measured argh v0.1.14; argh is now 0.1.19
- Sizes are for one small example app; the README notes overhead will be lower if your application shares dependencies with the parser
- Builds over a second are rounded to whole seconds, so 3s vs 4s is coarse
- Parse time is a single tiny invocation and the same 2ms for every library, so it says nothing about parser speed

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> argh | 38 KiB | 4s *(full)* <br/>138ms *(incremental)* | 2ms | N |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap | 574 KiB | 3s *(full)* <br/>170ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> clap_derive | 596 KiB | 4s *(full)* <br/>182ms *(incremental)* | 2ms | Y |
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> null | 0 KiB | 163ms *(full)* <br/>115ms *(incremental)* | 1ms | Y | - | -
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> | v0.1.14
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> *System: Linux 6.17.9-76061709-generic (x86_64), rustc 1.94.0 (4a4ef493e 2026-03-02) w/ `-j 8`*
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Overhead will be lower if your application shares dependencies with your argument parsing library.
>
> — [github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439…](https://github.com/rosetta-rs/argparse-rosetta-rs/blob/afd306a93997b4b75439b11534da2b1a7d6a8b4b/README.md)

> Argh is an opinionated Derive-based argument parser optimized for code size
>
> — [github.com/google/argh/blob/939affd3acc60395bb34749cabb80cc19bcd20e…](https://github.com/google/argh/blob/939affd3acc60395bb34749cabb80cc19bcd20eb/README.md)

</details>
