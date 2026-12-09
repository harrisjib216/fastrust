# rtf-parser (RTF lexer and parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Dependency-free RTF 1.9 lexer and parser; a 2024 quick test had it lex and parse a 500 kB file in 7 ms vs 13 ms for rtf-grimoire's lexer alone.

| | |
|---|---|
| **Beats** | rtf-grimoire 0.2.1, the only other RTF crate with a comparable lexer (lexing only) |
| **Claimed result** | 500 kB RTF document: rtf-parser v0.3.0 (lexing and parsing) 7 ms vs rtf-grimoire v0.2.1 (lexing only) 13 ms. About 1.9x faster while doing more work (derived from page data). |
| **Workload** | Lexing and parsing the repository's 500 kB sample RTF file (resources/tests/file-sample_500kB.rtf) once; rtf-grimoire only lexes it |
| **Metric** | time (ms) |
| **Hardware** | Intel MacBook Pro (model not stated) |
| **OS** | macOS (implied by the hardware) |
| **Toolchain** | release build (rustc version not stated) |
| **Measured** | 2024-04 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Any Rust target; also published to npm as rtf-parser-wasm |
| **Install** | cargo add rtf-parser |
| **Links** | [repository](https://github.com/d0rianb/rtf-parser) · [documentation](https://docs.rs/rtf-parser) · [benchmark](https://github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b5202b883a8/README.md) |

## Verdict

The README reports rtf-parser lexing and parsing a 500 kB RTF file in 7 ms against 13 ms for rtf-grimoire's lexer alone, which favours rtf-parser since it did more work. But it is a single 'quick benchmark' from v0.3.0 (April 2024) with no published harness for the rtf-grimoire side and no repetition counts, and the library has since reached 0.5.0.

**Why tier D:** First-party, one rounded figure per crate on an unspecified Intel MacBook Pro; the timing method and the rtf-grimoire code are not published.

## Use it when

- You need to extract text and basic styling from RTF documents in Rust or WebAssembly
- You want a pure-Rust RTF reader with no external dependencies

## Skip it when

- You need images (base64 images are parsed but not supported) or full fidelity rendering
- You need a measured speed guarantee: the only benchmark is a single, old, unreproducible timing

## How it is fast

The lexer returns tokens that borrow &str slices of the input instead of allocating, and the parser walks that token list to build styled text blocks.

## What it costs

- Tokens borrow from the input, so the source string must outlive the lexed form
- Covers RTF text and formatting rather than every RTF destination

## Problems with the evidence

- One document, one run, rounded to whole milliseconds; the rtf-grimoire timing harness is not in the repository
- Measured on v0.3.0 (released 2024-04-28); the crate is now 0.5.0 and the figures were not refreshed
- rtf-grimoire is a small, little-used crate rather than an established default; the README notes there is no comparable crate

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> For now, there is no comparable crates to [`rtf-parser`](https://crates.io/crates/rtf-parser).   However, the `rtf-grimoire` crate provide a similar *Lexer*. Here is a quick benchmark of the lexing and parsing of a 500kB rtf document.
>
> — [github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b52…](https://github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b5202b883a8/README.md)

> | [`rtf-parser`](https://crates.io/crates/rtf-parser)                   | v0.3.0  |   _7 ms_ | | [`rtf-grimoire`](https://crates.io/crates/rtf-grimoire) (only lexing) | v0.2.1  |  _13 ms_ |
>
> — [github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b52…](https://github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b5202b883a8/README.md)

> *This benchmark has been run on an Intel MacBook Pro, with the release build*.
>
> — [github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b52…](https://github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b5202b883a8/README.md)

> A safe Rust RTF parser &amp; lexer library designed for speed and memory efficiency, with no external dependencies.
>
> — [github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b52…](https://github.com/d0rianb/rtf-parser/blob/53bb7a88d81dce535f9129a241494b5202b883a8/README.md)

</details>
