# fontdue (glyph rasterizer and layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR Zlib` · 🟢 active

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

The README's charts show fontdue rasterizing a pangram faster than rusttype, ab_glyph and FreeType at every size and laying out text well ahead of glyph_brush_layout, but the charts date from September 2020, give no numbers in text and name no hardware. ab_glyph and rusttype have both gained a SIMD rasterizer since then. The one rerun, by the author of the competing TiTanF rasterizer in 2026, still has fontdue 0.9.3 1.7x to 4.5x faster than rusttype 0.9.3 and ab_glyph 0.2.32 from 10 to 320 px, though fontdue reuses 40 px curve geometry at large sizes.

**Why tier B:** fontdue's own numbers exist only in September 2020 chart images with no hardware, OS or rustc version; the author of the competing TiTanF rasterizer has since published text criterion medians for fontdue 0.9.3 against current rusttype and ab_glyph, with crate versions pinned but no hardware stated.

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
- TiTanF's author, who builds a competing rasterizer, timed fontdue 0.9.3, rusttype 0.9.3 and ab_glyph 0.2.32 in 2026 (criterion medians, hardware and rustc not stated) on an 84-character CJK and Latin string in NotoSansSC-Medium: fontdue took 54.3 µs at 10 px against 245.6 µs and 222.6 µs, and 4.02 ms at 320 px against 7.27 ms and 6.77 ms, with fontdue's tessellation tuned per size and reusing 40 px geometry above that.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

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

> A benchmark rasterizing an 84-character string of mixed complex CJK and Latin characters per iteration (NotoSansSC-Medium), criterion medians (`cargo bench` to reproduce). Fontdue is configured with its tessellation quality optimized for each size; TiTanF renders exact curves at every size.
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> | Font Size | TiTanF | Fontdue | RustType | ab_glyph |
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> | **10px** | 71.0 µs | **54.3 µs** | 245.6 µs | 222.6 µs |
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> | **40px** | 237.3 µs | **178.2 µs** | 356.2 µs | 485.0 µs |
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> | **320px** | **3.13 ms** | 4.02 ms | 7.27 ms | 6.77 ms |
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> while Fontdue reuses geometry tessellated for 40px — at large sizes its curve error grows to several pixels.
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/README.md)

> fontdue = "0.9.3" ab_glyph = "0.2.32" rusttype = "0.9.3"
>
> — [github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec…](https://github.com/Hoteira/titan-f/blob/5381f0e18832279a0102ac571f1df0063ec940ae/Cargo.toml)

</details>
