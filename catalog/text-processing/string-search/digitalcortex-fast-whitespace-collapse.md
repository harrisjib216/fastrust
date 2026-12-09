# fast_whitespace_collapse (collapse runs of spaces/tabs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> SIMD whitespace collapser that is 29x faster than a regex but only about 10% faster than a plain byte loop.

| | |
|---|---|
| **Beats** | A regex replace_all, the collapse crate, and a hand-written byte loop |
| **Claimed result** | Apple M1 Pro, one ~1 KB text: fast_whitespace_collapse 388.73 ns vs iterative bytes 428.00 ns vs iterative chars 629.60 ns vs collapse crate 1.2624 µs vs regex 11.289 µs |
| **Workload** | Collapsing runs of spaces and tabs in one fixed multi-line paragraph of about 1 KB |
| **Metric** | time per call (Criterion) |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Measured** | 2025-02 |
| **Last commit** | 2025-02-21 |
| **Platforms** | Any Rust target; SIMD via the wide crate on SSE2/AVX2/NEON |
| **Install** | cargo add fast_whitespace_collapse |
| **Links** | [repository](https://github.com/digitalcortex/fast_whitespace_collapse) · [documentation](https://docs.rs/fast_whitespace_collapse) · [benchmark](https://github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154f25fce873573be3563d85d887b8b/README.md) |

## Verdict

The 29x win is over a regex (\s\s+) that does a different job (it also folds newlines), and the 3.2x win is over the small collapse crate. Against the plain byte loop in the same bench file, the SIMD crate is 388.73 ns vs 428.00 ns, about 10% faster (derived from page data), on one ~1 KB string. 'High-performance' holds only relative to regex; a ten-line loop gets most of it.

**Why tier C:** First-party Criterion bench with all alternatives in benches/collapse.rs and the CPU named; a single short input, no toolchain stated.

## Use it when

- You currently collapse whitespace with a regex in a hot path

## Skip it when

- A simple byte loop is acceptable: it is within about 10% on the published bench
- You also need newlines collapsed (only spaces and tabs are)

## How it is fast

Scans 16 bytes at a time with wide::u8x16 to find runs with no spaces or tabs and copies them in bulk, falling back to a scalar loop around whitespace.

## What it costs

- Adds the wide dependency for a small gain over scalar code

## Problems with the evidence

- One ~1 KB input on one machine
- Regex baseline uses \s\s+, which also matches newlines, so it is not equivalent

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Regex approach | 11.289 µs | | [collapse](https://crates.io/crates/collapse) crate | 1.2624 µs | | Iterative approach | 629.60 ns | | Iterative bytes | 428.00 ns | | [fast_whitespace_collapse](https://crates.io/crates/fast_whitespace_collapse) crate | **388.73 ns** |
>
> — [github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154…](https://github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154f25fce873573be3563d85d887b8b/README.md)

> 📌 **Benchmark executed on Apple M1 Pro (NEON SIMD enabled).**
>
> — [github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154…](https://github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154f25fce873573be3563d85d887b8b/README.md)

> fn iterative_bytes(s: &str) -> String {     let bytes = s.as_bytes();
>
> — [github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154…](https://github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154f25fce873573be3563d85d887b8b/benches/collapse.rs)

> Regex::new(r"\s\s+").unwrap()
>
> — [github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154…](https://github.com/digitalcortex/fast_whitespace_collapse/blob/5bb37bf25154f25fce873573be3563d85d887b8b/benches/collapse.rs)

</details>
