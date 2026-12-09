# generic_levenshtein

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Generic Levenshtein over any slice; its own benchmark shows strsim and eddie faster except on identical inputs, and on &str it measures bytes, not characters.

| | |
|---|---|
| **Beats** | strsim 0.11.1 levenshtein (also levenshtein 1.0.4, distance 0.4.0, eddie 0.4.2, txtdist 0.2.1, fuzzy-search 0.1.1) |
| **Claimed result** | ns per call on AMD Ryzen 7 9700X (identical / same length / different lengths): generic_levenshtein 2 / 3_316 / 3_842; strsim v0.11.1 2_450 / 2_279 / 2_928; eddie v0.4.2 61 / 1_650 / 2_531; levenshtein v1.0.4 2 / 3_461 / 3_960. strsim is about 1.45x and 1.31x faster on the two non-trivial cases (derived from page data) |
| **Workload** | Levenshtein distance between two 62-character ASCII strings (identical, same length permuted, and one 72 characters long) |
| **Metric** | Nanoseconds per call (criterion, 200 samples) |
| **Hardware** | AMD Ryzen 7 9700X @ 3.8GHz |
| **Measured** | 2025 |
| **Last commit** | 2025-03-02 |
| **Platforms** | Any Rust target |
| **Install** | cargo add generic_levenshtein |
| **Links** | [documentation](https://docs.rs/generic_levenshtein) · [benchmark](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html) |

## Verdict

The README's own table does not support 'among the fastest': strsim beats it on same-length strings (2_279 ns against 3_316) and different-length strings (2_928 against 3_842), and eddie is faster still (1_650 and 2_531). Its only win is identical strings (2 ns against 2_450), where it returns early on a == b. For &str it also works over UTF-8 bytes through AsRef<[u8]> rather than chars, which is less work than the char-based crates do and gives different distances for non-ASCII text, despite the README's 'distance in characters'.

**Why tier C:** First-party criterion benchmark shipped in the crate with the CPU named; the compiler and OS are not stated.

## Use it when

- You need edit distance over arbitrary token slices (words, integers), not only strings

## Skip it when

- You want the fastest string distance: strsim and eddie win the author's own non-identical cases
- Your text is non-ASCII and you need character distances: &str inputs are compared byte by byte

## How it is fast

A single-row dynamic-programming Levenshtein over any AsRef<[T]> slice, with an equality early exit and the shorter input as the cached row. On &str it compares raw bytes, so there is no UTF-8 decoding.

## What it costs

- Byte-level results for &str differ from char-level crates on non-ASCII input

## Problems with the evidence

- The identical-strings win comes from an a == b early return
- Bench strings are ASCII only, so the byte versus char difference does not show up in timings
- No compiler version or OS; single machine

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> At the time  of writing, this crate is among  the fastest on crates.io when working with text:
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> generic_levenshtein 2 3_316 3_842
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> levenshtein v1.0.4 2 3_461 3_960
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> strsim v0.11.1 2_450 2_279 2_928
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> eddie v0.4.2 61 1_650 2_531
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> All times in ns on an AMD Ryzen 7 9700X @ 3.8GHz.
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> Compute a distance in characters between two strings:
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> pub fn distance<T: PartialEq, U: AsRef<[T]>> (&self, a: U, b: U)
>
> — [docs.rs/crate/generic_levenshtein/0.2.1/source/src/lib.rs](https://docs.rs/crate/generic_levenshtein/0.2.1/source/src/lib.rs)

> if a == b { return 0; }
>
> — [docs.rs/crate/generic_levenshtein/0.2.1/source/src/lib.rs](https://docs.rs/crate/generic_levenshtein/0.2.1/source/src/lib.rs)

> const STRING1: &str = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
>
> — [docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs](https://docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs)

</details>
