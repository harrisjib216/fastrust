# ada-idna (IDNA to_ascii/to_unicode, against the idna crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Zero-dependency Rust port of ada's C++ IDNA code whose '13-19x faster than idna' rows are implausible single-domain cases; on batches it is slower than the idna crate.

| | |
|---|---|
| **Beats** | The idna crate (domain_to_ascii / domain_to_unicode), the url crate's IDNA backend |
| **Claimed result** | Single Unicode domain 6.96 ns vs 93.02 ns (13.37x faster), complex Unicode 9.54 ns vs 183.42 ns (19.23x); but batch to_ascii 13.21 µs vs 4.15 µs (3.18x slower), batch to_unicode 4.45 µs vs 3.85 µs (1.16x slower), CJK 1.05 µs vs 170.02 ns (6.18x slower); Punycode encoding alone 1.54 µs |
| **Workload** | to_ascii/to_unicode over a fixed list of 30 ASCII, Latin, Cyrillic, Arabic, CJK, Thai and mixed-script domains, plus single-domain cases |
| **Metric** | time per batch / per call (Criterion) |
| **Measured** | 2025-07 |
| **Last commit** | 2025-07-02 |
| **Platforms** | Any Rust target; zero dependencies |
| **Install** | cargo add ada-idna |
| **Links** | [repository](https://github.com/ada-url/idna-rust) · [documentation](https://docs.rs/ada-idna) · [benchmark](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md) |

## Verdict

The README's own table shows ada-idna slower than the idna crate on both batch benchmarks (3.18x slower for to_ascii over 30 mixed domains, 1.16x slower for to_unicode) and 4.4-6.2x slower on single non-Latin, CJK and mixed-script domains. The headline 13-19x wins are single-domain to_ascii runs on 'café.com' and 'münchen-straße.de' at 7-10 ns, faster than its pure-ASCII case (11.48 ns) and far below the 1.54 µs its own Punycode encoder needs for 19 labels (about 80 ns each, derived from page data), which points to an early exit rather than a conversion. The README also says the implementation is incomplete and not ready for production.

**Why tier C:** First-party Criterion comparison in the repository (benches/idna_comparison.rs) with the idna crate as a dev-dependency; no hardware, rustc version or idna version stated, and the single-domain results are internally inconsistent.

## Skip it when

- Replacing the idna crate for speed: the batch benchmarks favour idna
- Production use: the README says the implementation is incomplete

## How it is fast

A fast path returns the input borrowed when every label is already lowercase ASCII, and the Unicode tables are flat arrays taken from ada's C++ implementation; the general Unicode path is slower than the idna crate's.

## What it costs

- Zero dependencies versus the idna crate's ICU4X-based normalisation

## Problems with the evidence

- Single-domain Unicode results (7-10 ns) are faster than the pure-ASCII case and than one Punycode encode, so they likely measure an early-return path
- No hardware or toolchain stated
- Last commit July 2025

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Batch to_ascii conversion** | 13.21 µs | 4.15 µs | 3.18x slower | | **Batch to_unicode conversion** | 4.45 µs | 3.85 µs | 1.16x slower |
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> | **Single Unicode domain** | 6.96 ns | 93.02 ns | **13.37x faster** | | **Complex Unicode domain** | 9.54 ns | 183.42 ns | **19.23x faster** |
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> | **Single ASCII domain** | 11.48 ns | 17.60 ns | **1.53x faster** |
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> | **Non-Latin scripts** | 711.70 ns | 154.41 ns | 4.61x slower | | **CJK domains** | 1.05 µs | 170.02 ns | 6.18x slower | | **Mixed scripts** | 630.00 ns | 141.73 ns | 4.44x slower |
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> - Punycode encoding: 1.54 µs
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> 🚧 **This implementation is incomplete and not ready for production use.**
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/README.md)

> ("simple_unicode", "café.com"),         ("complex_unicode", "münchen-straße.de"),
>
> — [github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b…](https://github.com/ada-url/idna-rust/blob/03412b4ec93f4c7e20f5988c2a4892e9b108565c/benches/idna_comparison.rs)

</details>
