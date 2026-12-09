# unicode-case-mapping (table-driven char case mapping and case folding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Case-mapping tables claiming ~5-10x over std's binary search, but the benchmark is all-ASCII text where std never binary-searches.

| | |
|---|---|
| **Beats** | std's char::to_uppercase / to_lowercase |
| **Claimed result** | ~5–10× faster than the binary search approach used in the Rust standard library (no numbers published) |
| **Workload** | Uppercasing each char of a 1.4 KB all-ASCII English paragraph, crate function vs std's to_uppercase iterator (nightly #[bench]). |
| **Metric** | time per iteration |
| **Toolchain** | nightly (#![feature(test)]) |
| **Last commit** | 2024-10-08 |
| **Platforms** | Any (no_std) |
| **Install** | cargo add unicode-case-mapping |
| **Links** | [repository](https://github.com/yeslogic/unicode-case-mapping) · [documentation](https://docs.rs/unicode-case-mapping) · [benchmark](https://github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007dadbd32b79a2b3e9610/benches/mapping.rs) |

## Verdict

The README says cargo bench shows its three-level lookup tables ~5-10x faster than the binary search std uses, but publishes no timings, and the benchmark behind it runs over an English paragraph with no non-ASCII characters. std's to_upper and to_lower return early for ASCII (Rust 1.95 checks c.is_ascii(); 1.96 widened the fast path to everything below U+00B5/U+00C0 and replaced the flat tables with range-compressed lookup tables), so std's binary search is never reached in that benchmark. Whatever gap it measured comes from the std side collecting the ToUppercase iterator into an array per char, not from table lookup. The crate's own README says you should almost certainly use the standard library unless you need titlecase, case folding or a pinned Unicode version.

**Why tier D:** A single unquantified sentence with no hardware, toolchain or output; the nightly #[bench] harness is public but measures only ASCII input.

## Skip it when

- Plain upper/lower-casing: use std, as the crate's README itself advises; pick this crate for titlecase, simple case folding or a pinned Unicode version

## How it is fast

A build script compiles the Unicode case data into a three-level lookup table (about 101 KiB), so every char maps in constant time by indexing rather than by searching a sorted table.

## Problems with the evidence

- Benchmark input contains no characters that reach std's table lookup
- std's case tables were rewritten in Rust 1.96; no comparison against them exists

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> This approach trades off some space for faster lookups. The tables take up about 101KiB. Benchmarks (run with `cargo bench`) show this approach to be ~5–10× faster than the binary search approach used in the Rust standard library.
>
> — [github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007…](https://github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007dadbd32b79a2b3e9610/README.md)

> You should almost certainly use the standard library, unless:
>
> — [github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007…](https://github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007dadbd32b79a2b3e9610/README.md)

> const INPUT: &str = "Font shaping is the process of laying out the glyphs of a font in order to represent some input text.
>
> — [github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007…](https://github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007dadbd32b79a2b3e9610/benches/mapping.rs)

> ch.to_uppercase().enumerate().for_each(|(i, c)| res[i] = c);
>
> — [github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007…](https://github.com/yeslogic/unicode-case-mapping/blob/78b8b081e4474772d3007dadbd32b79a2b3e9610/benches/mapping.rs)

> pub fn to_upper(c: char) -> [char; 3] {         if c.is_ascii() {             [(c as u8).to_ascii_uppercase() as char, '\0', '\0']
>
> — [github.com/rust-lang/rust/blob/59807616e1fa2540724bfbac14d7976d7e4a…](https://github.com/rust-lang/rust/blob/59807616e1fa2540724bfbac14d7976d7e4a3860/library/core/src/unicode/unicode_data.rs)

> if c < '\u{B5}' {             return [c.to_ascii_uppercase(), '\0', '\0'];         }          lookup(c, &UPPERCASE_LUT).unwrap_or([c, '\0', '\0'])
>
> — [github.com/rust-lang/rust/blob/ac68faa20c58cbccd01ee7208bf3b6e93a7d…](https://github.com/rust-lang/rust/blob/ac68faa20c58cbccd01ee7208bf3b6e93a7d7f96/library/core/src/unicode/unicode_data.rs)

</details>
