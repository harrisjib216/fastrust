# ab_glyph (font loading, layout and rasterization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rewrite of rusttype by its maintainer; 1.56x faster layout with .ttf fonts and 8.85x with .otf in a 2020 benchmark, with rasterization shared with rusttype.

| | |
|---|---|
| **Beats** | rusttype 0.9 (May 2020) |
| **Claimed result** | layout_a_sentence: exo2-ttf ab_glyph 11.1±0.08µs vs rusttype 0.9 17.3±0.14µs (1.56); exo2-otf 11.1±0.12µs vs 98.1±1.17µs (8.85). Changelog 0.2.12: pre-parsing cmap and kern subtables 'results in 25-30% faster layout benchmark performance' |
| **Workload** | Laying out one English sentence into a paragraph with line wrapping (glyph id lookup, advance and kerning per character), using the Exo 2 Light font in .ttf and .otf form; criterion time per layout. |
| **Metric** | time |
| **Measured** | 2020-05 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any; runtime-detected AVX2 or SSE4.2 line drawing on x86_64 with std; no_std with alloc and libm |
| **Install** | cargo add ab_glyph |
| **Links** | [repository](https://github.com/alexheretic/ab-glyph) · [documentation](https://docs.rs/ab_glyph) · [benchmark](https://github.com/alexheretic/ab-glyph/blob/main/glyph/README.md) |

## Verdict

The only numbers are the author's May 2020 layout benchmark of one sentence: 1.56x faster than rusttype 0.9 with a .ttf font and 8.85x faster with an .otf font. Rasterization is not part of the claim and cannot differ much, because rusttype has rendered through ab_glyph's own rasterizer since 0.9.0. Later ab_glyph releases made layout another 25-30% faster, but nobody has re-run the comparison.

**Why tier C:** First-party criterion numbers quoted in the README with no CPU, OS or rustc version. The layout benchmark is in the repository, but the rusttype side of the comparison is no longer there.

## Use it when

- You are on rusttype, especially with .otf fonts, and lay out a lot of text; ab_glyph is its maintained successor by the same author.
- You need simple glyph loading, scaling and rasterization without shaping, for example under glyph_brush.

## Skip it when

- Your time goes to rasterizing glyphs rather than laying them out: rusttype already uses the same rasterizer.
- You need shaping, ligatures or complex scripts; use a shaper such as harfrust or cosmic-text instead.
- You need hinting, which ab_glyph does not do.

## How it is fast

It reads fonts through ttf-parser and pre-parses the cmap and kern subtables when a font is loaded, so per-character glyph id and kerning lookups during layout avoid re-walking the tables, which matters most for CFF-based .otf fonts. Its coverage rasterizer (ab_glyph_rasterizer, also used by rusttype) accumulates signed area for lines and flattened curves, with AVX2 or SSE4.2 line drawing chosen at runtime.

## What it costs

- No hinting or shaping.
- The rasterizer's SIMD paths use unsafe intrinsics.

## Problems with the evidence

- Numbers are from May 2020 against rusttype 0.9, with no hardware or compiler stated; the README itself says ab_glyph has probably improved since.
- A single-sentence layout microbenchmark; it does not measure rasterization, where both crates share ab_glyph_rasterizer.
- rusttype's last release, 0.9.3, came out in November 2022 and updated its ttf-parser dependency, so the .otf gap measured against 0.9 may have narrowed; no newer comparison exists.
- fontdue's README charts (images, 2020) show ab_glyph 0.2.3 and rusttype 0.9.2 rasterizing at about the same speed, and both slower than fontdue.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> When laying out glyphs into paragraph, ab_glyph is faster than rusttype using .ttf fonts & **much** faster for .otf fonts.
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/README.md)

> group                               ab-glyph                    rusttype 0.9
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/README.md)

> layout_a_sentence (exo2-ttf)        1.00     11.1±0.08µs        1.56     17.3±0.14µs
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/README.md)

> layout_a_sentence (exo2-otf)        1.00     11.1±0.12µs        8.85     98.1±1.17µs
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/README.md)

> _Note: Numbers from May-2020 benchmarks, ab-glyph performance is also expected to have improved since then_.
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/README.md)

> Pre-parse cmap & kern subtables on all `Font` variants at initialization. This provides   much faster `glyph_id` & `kern` method performance, results in 25-30% faster layout   benchmark performance.
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/glyph/CHANGELOG.md)

> Add runtime detected AVX2 or SSE4.2 line drawing. Improves performance on compatible x86_64 CPUs.
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/rasterizer/CHANGELOG.md)

> Major rework to use crates **ttf-parser** & **ab_glyph_rasterizer** to respectively read and render OpenType .oft format fonts.
>
> — [gitlab.redox-os.org/redox-os/rusttype/-/raw/c1e820b4418c0bfad9bf875…](https://gitlab.redox-os.org/redox-os/rusttype/-/raw/c1e820b4418c0bfad9bf8753acbb90e872408a6e/CHANGELOG.md)

</details>
