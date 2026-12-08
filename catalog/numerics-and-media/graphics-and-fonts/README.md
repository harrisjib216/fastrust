# 2D graphics and font rendering

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** FreeType/Cairo through bindings, or rusttype.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Vello CPU (sparse-strips 2D renderer)**](linebender-vello-vello-cpu.md) | Linebender's CPU 2D renderer; about 3-5x faster than Cairo and 3-8x faster than tiny-skia single-threaded in the Blend2D benchmark, more with threads. | C | ✅ Holds up |
| [**tiny-skia (CPU 2D rasterizer)**](linebender-tiny-skia.md) | Pure-Rust port of a Skia subset; beats Cairo on gradients, filtered patterns and hairlines but loses on rectangles and blending, and is level with Cairo overall. | A | 🟡 Holds up in part |
| [**ab_glyph (font loading, layout and rasterization)**](alexheretic-ab-glyph.md) | Rewrite of rusttype by its maintainer; 1.56x faster layout with .ttf fonts and 8.85x with .otf in a 2020 benchmark, with rasterization shared with rusttype. | C | 🟡 Holds up in part |
| [**ttf-parser (font parsing and glyph outlining)**](harfbuzz-ttf-parser.md) | Zero-allocation, safe TrueType/OpenType parser; a 2021 benchmark had it outlining glyphs 1.3x to 5x faster than FreeType, numbers its maintainers have since withdrawn as stale. | C | 🟡 Holds up in part |
| [**fontdue (glyph rasterizer and layout)**](mooman219-fontdue.md) | no_std pure-Rust glyph rasterizer and simple layout; 2020 charts show it ahead of rusttype, ab_glyph and FreeType, with no numbers in text. | D | 🟡 Holds up in part |
