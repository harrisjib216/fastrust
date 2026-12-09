# HarfRust (text shaping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of HarfBuzz's shaper on Fontations' read-fonts, which aims for parity with HarfBuzz rather than a speedup; its last numbered claim was "less than 25% slower", since withdrawn.

| | |
|---|---|
| **Beats** | HarfBuzz (C++) native OpenType/AAT shaper, compared through its C API or HarfBuzz's own benchmark-shape |
| **Claimed result** | No speedup claimed. HarfRust announcement study: "over 3x slower than HarfBuzz for major workloads". Earlier README, until its November revision: "less than 25% slower than HarfBuzz on most common fonts". Current README: "similar performance on common Latin workloads, with HarfRust faster on some workloads and HarfBuzz faster on others; there is no single percentage that describes all fonts and scripts" |
| **Workload** | Warm shaping of whole text corpora line by line (for example Roboto-Regular with English "The Little Prince" text from HarfBuzz's perf directory), timed per complete corpus through both libraries' C APIs in one C++ Google Benchmark executable, or through HarfBuzz's benchmark-shape with its HarfRust shaper. |
| **Metric** | time per corpus (ms) |
| **Measured** | 2025-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any; no_std, with a C API (harfrust_capi) |
| **Install** | cargo add harfrust |
| **Links** | [repository](https://github.com/harfbuzz/harfrust) · [documentation](https://docs.rs/harfrust) · [benchmark](https://github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407be4af0d3/HARFBUZZ.md) |

## Verdict

HarfRust claims parity with HarfBuzz, not a speedup. Its only numbered claims were first-party and are now withdrawn: "over 3x slower" in the June 2025 announcement, then "less than 25% slower ... on most common fonts" from August 2025 until November 2026. The current README says performance is similar on common Latin workloads, with either engine faster on others, and publishes no numbers to show it.

**Why tier C:** First-party statements by the HarfBuzz and HarfRust maintainers. A public C++ harness (benchmark-harf) and a cargo bench suite exist, but no results, hardware or toolchain are published in the repository; the spreadsheet the 25% claim cited is not readable as a page and has been dropped from the docs.

## Use it when

- You want HarfBuzz-compatible shaping in pure Rust, without a C++ toolchain, and close to HarfBuzz's speed on Latin text is enough.
- You are moving off rustybuzz, which is archived and points here.

## Skip it when

- You need the fastest shaping on a particular script or font: the maintainers say either engine can lead, so measure your own fonts with benchmark-harf.
- You already link HarfBuzz and want its full feature set, such as graphite or the experimental boring-expansion features.

## How it is fast

It started as a fork of rustybuzz and ported HarfBuzz's caching schemes (set digests, coverage and class caches, advance caches) over 2025-2026, which took it from over 3x slower to roughly HarfBuzz's speed on common Latin text. Font parsing is zero-copy through read-fonts.

## What it costs

- Not a full HarfBuzz port: no FreeType, CoreText, DirectWrite, ICU or graphite integration.
- Malformed fonts return an error instead of falling back to a dummy shaper.

## Problems with the evidence

- No numbers are published in the repository; the 25% figure pointed to a 2025 spreadsheet ("HarfRust performance dashboard") that was removed from the docs in November 2026 as outdated.
- All claims are by HarfBuzz's and HarfRust's own maintainers; there is no independent comparison.
- The maintainers stress that results depend on font, text, compiler and build configuration (LTO, codegen units, target CPU) and ask for output parity to be checked before timings are compared.
- Nine HarfBuzz in-house shaping tests (Arabic fallback shaping) still fail as of August 2026.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Performance depends on the font, text, compiler, and build configuration. Recent comparisons show similar performance on common Latin workloads, with HarfRust faster on some workloads and HarfBuzz faster on others; there is no single percentage that describes all fonts and scripts.
>
> — [github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407b…](https://github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407be4af0d3/README.md)

> HarfRust is less than 25% slower than HarfBuzz on most common fonts. For a comparison see this [spreadsheet][3].
>
> — [github.com/harfbuzz/harfrust/blob/6e4a8fdb364a1886c693d665957ae71dd…](https://github.com/harfbuzz/harfrust/blob/6e4a8fdb364a1886c693d665957ae71ddbcdaeb8/README.md)

> In its current state, HarfRust is over 3x slower than HarfBuzz for major workloads. We plan to address this over the next year to bring the shaping performance very close to HarfBuzz, by porting the various caching schemes from HarfBuzz to HarfRust.
>
> — [docs.google.com/document/d/1aH_waagdEM5UhslQxCeFEb82ECBhPlZjy5_MwLN…](https://docs.google.com/document/d/1aH_waagdEM5UhslQxCeFEb82ECBhPlZjy5_MwLNLBYo/export?format=txt)

> Current results are workload dependent: common Latin cases can be close, while either engine can lead on other fonts and scripts. Measure the revisions and configuration you plan to use.
>
> — [github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407b…](https://github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407be4af0d3/HARFBUZZ.md)

> Results are milliseconds per complete corpus, not per line or per glyph, and describe warm shaping rather than font loading or cold startup.
>
> — [github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407b…](https://github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407be4af0d3/HARFBUZZ.md)

> The nine remaining shaping failures are all in `arabic-fallback-shaping.tests`
>
> — [github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407b…](https://github.com/harfbuzz/harfrust/blob/61fa4359c88257179e1791ec8255c407be4af0d3/HARFBUZZ.md)

</details>
