# fontdue (glyph rasterizer and layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR Zlib` · 🟢 active

> no_std pure-Rust glyph rasterizer and simple layout; 2020 charts show it ahead of rusttype, ab_glyph and FreeType, with no numbers in text.

| | |
|---|---|
| **Beats** | rusttype 0.9.2, ab_glyph 0.2.3 and FreeType 2 for rasterization; glyph_brush_layout 0.2.0 for layout (2020 versions) |
| **Claimed result** | No numbers published in text. The README says fontdue 'currently has the lowest end to end latency for a font rasterizer'. Its charts of the time to produce metrics and bitmaps for "Sphinx of black quartz, judge my vow." show fontdue's line lowest at every size for both TrueType and OpenType fonts, with the gap to rusttype 0.9.2 and ab_glyph 0.2.3 widening at larger sizes, and FreeType between them; the layout chart shows fontdue well below glyph_brush_layout 0.2.0 across the character counts tested |
| **Workload** | Generating glyph metrics and a coverage bitmap for each character of a pangram over a range of pixel sizes, with a TrueType (glyf) and an OpenType (CFF) font; laying out Latin sample text with word-boundary wrapping for an increasing number of characters; criterion time. |
| **Metric** | time |
| **Measured** | 2020-09 |
| **Last commit** | 2026-10-18 |
| **Platforms** | Any; no_std with alloc |
| **Install** | cargo add fontdue |
| **Links** | [repository](https://github.com/mooman219/fontdue) · [documentation](https://docs.rs/fontdue) · [benchmark](https://github.com/mooman219/fontdue#performance) |

## Verdict

The README's charts show fontdue rasterizing a pangram faster than rusttype, ab_glyph and FreeType at every size and laying out text well ahead of glyph_brush_layout, but the charts date from September 2020, give no numbers in text and name no hardware. ab_glyph and rusttype have both gained a SIMD rasterizer since then, and no one has re-run the comparison.

**Why tier D:** Numbers exist only in three chart images regenerated in September 2020, with no hardware, OS or rustc version; the criterion benchmarks that produced them are public in the repository's dev crate.

## Use it when

- You rasterize many glyphs on the CPU without shaping, for example for a game or GUI glyph atlas, and want no_std support.
- You want simple left-to-right Latin layout and nothing more.

## Skip it when

- You need shaping, ligatures, bidirectional text or complex scripts; the README points to cosmic-text.
- Font loading time matters: fontdue parses the whole font up front, which its README lists as a non-goal to optimize.
- You need hinted output that matches FreeType.

## How it is fast

Fonts are fully parsed when loaded, and glyph outlines are converted up front into fontdue's own geometry, so each rasterize call only scales the stored lines and runs an accumulation rasterizer descended from font-rs. Layout is a simple loop over cached metrics with no shaping.

## What it costs

- No shaping and only naive layout, which the README calls immature.
- Allocates on load and holds a parsed copy of each font, so memory use and load time are higher than for zero-copy parsers.

## Problems with the evidence

- All numbers are chart images last regenerated in September 2020; the benchmarks compare against ab_glyph 0.2.3 and rusttype 0.9.2, both since updated, with ab_glyph's rasterizer gaining runtime-selected AVX2 and SSE4.2 line drawing in 2022.
- No hardware, OS, rustc version or FreeType build options are given, and the FreeType comparison is behind an optional feature in the dev crate.
- Benchmarks are by fontdue's author.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> It strives to make interacting with fonts as fast as possible, and currently has the lowest end to end latency for a font rasterizer.
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/README.md)

> These benchmarks measure the time it takes to generate the glyph metrics and bitmap for the text "Sphinx of black quartz, judge my vow." over a range of sizes. The lower the line in the graph the better.
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/README.md)

> !Rasterize benchmarks
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/README.md)

> This benchmark measures the time it takes to layout latin characters of sample text with wrapping on word boundaries.
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/README.md)

> A **non-goal** of this library is to be allocation free and have a fast, "zero cost" initial load.
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/README.md)

> # Enable this flag to include the freetype benchmark in the benches. freetype_benchmark = ["freetype-rs"]
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/dev/Cargo.toml)

> rusttype = "0.9.2" ab_glyph = "0.2" glyph_brush_layout = "0.2.0"
>
> — [github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2…](https://github.com/mooman219/fontdue/blob/1a84e6d31ad8f91be74a2d446a8e966e2bf4ba88/dev/Cargo.toml)

> Add runtime detected AVX2 or SSE4.2 line drawing. Improves performance on compatible x86_64 CPUs.
>
> — [github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d4…](https://github.com/alexheretic/ab-glyph/blob/e38369ddd5cd95af6c21d0a88e05d49456ed540f/rasterizer/CHANGELOG.md)

</details>
