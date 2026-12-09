# feruca

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Locales and internationalization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Unicode Collation Algorithm in pure Rust, around 1.5x to 2x faster than the ICU4X collator by its author, with far fewer tailorings.

| | |
|---|---|
| **Beats** | The ICU4X collator (icu crate); ICU4C ucol for reference |
| **Claimed result** | around 1.5x to 2x faster than the icu4x collator |
| **Workload** | Sorting 100,000 Met Museum titles, title/artist pairs and artist names, and 10,959 German municipality records, with output checked identical to ICU4X |
| **Metric** | Sort time (criterion) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-07 |
| **Platforms** | Any (pure Rust) |
| **Install** | cargo add feruca |
| **Links** | [repository](https://github.com/theodore-s-beers/feruca) · [documentation](https://docs.rs/feruca) · [benchmark](https://github.com/theodore-s-beers/feruca-benchmarks/blob/a1dc0a719e3a04591bf9152446c08336958058bd/README.md) |

## Verdict

The author reports feruca "around 1.5x to 2x faster" than the ICU4X collator, with a public benchmark repository that sorts Met Museum titles and German municipality names and checks both produce identical order, but publishes no timings. The author also says the lead has shrunk as ICU4X improved, that feruca was always slower than ICU4C, and that it supports only the root order plus two Arabic-script tailorings, so the speed comes with a much smaller feature set.

**Why tier C:** First-party with public criterion benchmarks and fixtures, but only a range in prose; no figures, hardware or toolchain.

## Use it when

- Root-order (DUCET or CLDR) collation of large lists in Rust
- Persian or Arabic text with its two built-in tailorings

## Skip it when

- You need locale tailorings beyond those two, or collation strength options: use ICU4X
- Maximum speed with full features: ICU4C ucol, by the author, is faster

## How it is fast

A bare-bones UCA: DUCET or CLDR root weights deserialized with postcard, ASCII and common-prefix shortcuts, and no locale tailoring machinery on the hot path.

## What it costs

- Minimal tailoring support
- Smaller feature set than ICU4X

## Problems with the evidence

- No timings published, only a range
- Author notes the advantage has narrowed as ICU4X improved

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Rust. At the time of writing, feruca typically performs **around 1.5x to 2x faster** than the icu4x collator – while having a smaller feature set. (feruca's performance advantage used to be greater; the icu4x implementation has improved considerably.)
>
> — [github.com/theodore-s-beers/feruca/blob/755c6c0b29e1994b2561cae98ca…](https://github.com/theodore-s-beers/feruca/blob/755c6c0b29e1994b2561cae98ca42f74d64eaa22/README.md)

> I no longer run benchmarks against that implementation, but feruca was always slower,
>
> — [github.com/theodore-s-beers/feruca/blob/755c6c0b29e1994b2561cae98ca…](https://github.com/theodore-s-beers/feruca/blob/755c6c0b29e1994b2561cae98ca42f74d64eaa22/README.md)

> `cargo run --release` uses ICU4X and feruca to sort the same text and verify that they produce identical output.
>
> — [github.com/theodore-s-beers/feruca-benchmarks/blob/a1dc0a719e3a0459…](https://github.com/theodore-s-beers/feruca-benchmarks/blob/a1dc0a719e3a04591bf9152446c08336958058bd/README.md)

</details>
