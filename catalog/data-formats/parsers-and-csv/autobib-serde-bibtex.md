# serde_bibtex (BibTeX deserializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Serde BibTeX deserializer: 1.2x biblatex on raw parsing, ~4.5x biblatex/nom-bibtex for fully expanded entries.

| | |
|---|---|
| **Beats** | The biblatex crate (RawBibliography and Bibliography parsers) and nom-bibtex |
| **Claimed result** | tugboat.bib (2.64 MB): ignore 1.4688 ms (3.6x vs biblatex raw), struct 3.6128 ms (1.5x), borrow 4.3433 ms (1.2x), biblatex RawBibliography 5.2870 ms, copy 7.0027 ms (0.75x), nom-bibtex 31.474 ms, biblatex Bibliography 31.653 ms |
| **Workload** | Parsing the 73,993-line tugboat.bib bibliography from the biber test data, in several capture modes |
| **Metric** | time per parse (Criterion) and throughput |
| **Hardware** | Apple M4 Pro, 48 GB (2024 MacBook Pro) |
| **Last commit** | 2026-09-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add serde_bibtex |
| **Links** | [repository](https://github.com/autobib/serde_bibtex) · [documentation](https://docs.rs/serde_bibtex) · [benchmark](https://github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9fc169124bd/README.md) |

## Verdict

On a 2.64 MB .bib file, serde_bibtex's borrowing deserializer (4.34 ms) is 1.2x faster than biblatex's raw parser (5.29 ms), and its owned, macro-expanding mode (7.00 ms) is about 4.5x faster than biblatex's full Bibliography (31.65 ms) and nom-bibtex (31.47 ms) (derived from page data), which do similar or more work. The 3.6x row parses and discards the input, so it is not a like-for-like comparison, and the owned mode is slower than biblatex's raw parser (0.75x).

**Why tier C:** First-party Criterion benchmark with public code and a standard test file (from biber), on a named machine; no toolchain stated.

## Use it when

- Loading large .bib files into your own structs
- Formatting or validating bibliographies in tools

## Skip it when

- You need biblatex-level field parsing (math, verbatim, crossref evaluation)

## How it is fast

A hand-written, zero-copy recursive-descent parser that feeds serde directly, so callers capture only the fields they need and can borrow strings instead of allocating.

## What it costs

- Public API still changing between minor versions

## Problems with the evidence

- Single bibliography file
- The 3.6x mode skips building any output

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | ignore | 3.6x | `[1.4657 ms 1.4688 ms 1.4722 ms]` | 1797 MB/s | | struct | 1.5x | `[3.6063 ms 3.6128 ms 3.6208 ms]` | 731 MB/s | | borrow | 1.2x | `[4.3324 ms 4.3433 ms 4.3546 ms]` | 608 MB/s | | biblatex | 1.0x | `[5.2626 ms 5.2870 ms 5.3114 ms]` | 499 MB/s | | copy | 0.75x | `[6.9917 ms 7.0027 ms 7.0141 ms]` | 377 MB/s | | nom-bibtex | 0.17x | `[31.422 ms 31.474 ms 31.532 ms]` | 84 MB/s | | bi…
>
> — [github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9…](https://github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9fc169124bd/README.md)

> It is a 2.64 MB 73,993-line `.bib` file.
>
> — [github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9…](https://github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9fc169124bd/README.md)

> The benchmarks were performed on an Apple M4 Pro 48 GB (2024 MacBook Pro). The speedup factor is relative to `biblatex`.
>
> — [github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9…](https://github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9fc169124bd/README.md)

> 4. `biblatex`: Parse using `biblatex::RawBibliography::parse` (like `borrow`, but with less capturing and more allocation).
>
> — [github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9…](https://github.com/autobib/serde_bibtex/blob/9507af714ebc955e58e0418ea87cd9fc169124bd/README.md)

</details>
