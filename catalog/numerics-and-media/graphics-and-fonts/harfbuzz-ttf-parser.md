# ttf-parser (font parsing and glyph outlining)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Zero-allocation, safe TrueType/OpenType parser; a 2021 benchmark had it outlining glyphs 1.3x to 5x faster than FreeType, numbers its maintainers have since withdrawn as stale.

| | |
|---|---|
| **Beats** | FreeType 2 (system build, version not stated) and stb_truetype through a C++ harness, outlining every glyph of Source Sans; December 2021 |
| **Claimed result** | Time to outline all glyphs, ttf-parser vs FreeType vs stb_truetype. AMD 3700X: glyf 0.901 ms vs 1.171 ms vs 0.675 ms; gvar 2.972 ms vs 4.132 ms; CFF 1.197 ms vs 5.647 ms vs 2.813 ms; CFF2 1.968 ms vs 6.392 ms. Apple M1: glyf 0.550 ms vs 0.854 ms vs 0.703 ms; gvar 2.270 ms vs 4.594 ms; CFF 1.054 ms vs 5.223 ms vs 3.262 ms; CFF2 1.765 ms vs 5.995 ms. Against FreeType that is 1.30x, 1.39x, 4.72x and 3.25x faster on x86 and 1.55x, 2.02x, 4.96x and 3.40x on M1; against stb_truetype 0.75x (1.33x slower) on glyf and 2.35x faster on CFF on x86, 1.28x and 3.09x faster on M1 (ratios derived from page data) |
| **Workload** | Outlining every glyph of Source Sans Pro (glyf and CFF) and Source Sans Variable (gvar and CFF2, at a non-default variation coordinate) in font units without scaling or hinting, counting path segments through each library's outline callbacks; C++ Google Benchmark calling ttf-parser through its C API. |
| **Metric** | time per font (ms) |
| **Hardware** | AMD Ryzen 7 3700X (x86); Apple M1 (ARM) |
| **Measured** | 2021-12 |
| **Last commit** | 2026-08-06 |
| **Platforms** | Any; no_std and WASM, with a C API |
| **Install** | cargo add ttf-parser |
| **Links** | [repository](https://github.com/harfbuzz/ttf-parser) · [documentation](https://docs.rs/ttf-parser) · [benchmark](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/README.md) |

## Verdict

In the author's December 2021 run, ttf-parser 0.13 outlined every glyph of a font 1.3x to 5.0x faster than FreeType across glyf, gvar, CFF and CFF2, and 2.3x to 3.1x faster than stb_truetype on CFF, but stb_truetype was 1.33x faster on glyf on x86. The author flagged the FreeType numbers as suspect, and in August 2026 the maintainers removed the whole comparison from the README as stale, put the crate in bug-fix-only maintenance mode and now recommend fontations instead.

**Why tier C:** First-party numbers. The Google Benchmark harness that calls all three libraries through their C APIs is public in the repository and the CPUs are named, but no compiler, rustc version, OS or FreeType version is given.

## Use it when

- You already depend on it through ab_glyph, fontdue or rustybuzz and want unhinted outlines or metrics without linking FreeType.
- You need a no_std, allocation-free font parser and accept a crate that only receives bug fixes.

## Skip it when

- You are starting a new project: its own README recommends fontations (read-fonts and skrifa) instead.
- You need hinting or rasterization; ttf-parser only parses and outlines.
- Your fonts are glyf-only and you are comparing against stb_truetype, which was faster on glyf on x86.

## How it is fast

It parses tables lazily and statelessly straight from the font bytes, with no heap allocation and no glyph slot or loader object, and hands outline segments to a caller-supplied builder as it decodes them. The biggest gap is on CFF and CFF2, where it runs the Type 2 charstring interpreter directly into the builder.

## What it costs

- Parsing only: no rasterizer, no hinting, no shaping.
- Bug fixes only; new tables and performance work are out of scope.

## Problems with the evidence

- Numbers are from December 2021 (ttf-parser 0.13.4); the maintainers removed the table from the README in August 2026, saying in the commit that the benchmark numbers came from 2021-era hardware and that the feature comparison was measured nine releases ago.
- The author wrote under the table that FreeType was surprisingly slow and that he was worried he had messed something up.
- The FreeType build is whatever the system provided (the harness requires only freetype2 >= 2.8), and no compiler or flags are stated for any library.
- One font family per table format; no hinting, scaling or rasterization is measured.
- The repository's main branch has moved to Rust 1.88 and edition 2024, but the newest release on crates.io is 0.25.1 from November 2024.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The benchmark tests how long it takes to outline all glyphs in a font.
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/README.md)

> x86 (AMD 3700X)  | Table/Library | ttf-parser     | FreeType   | stb_truetype   | | ------------- | -------------: | ---------: | -------------: | | `glyf`        |   `0.901 ms`   | `1.171 ms` | **`0.675 ms`** | | `gvar`        | **`2.972 ms`** | `4.132 ms` |              - | | `CFF`         | **`1.197 ms`** | `5.647 ms` |   `2.813 ms`   | | `CFF2`        | **`1.968 ms`** | `6.392 ms` |           …
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/README.md)

> ARM (Apple M1)  | Table/Library | ttf-parser     | FreeType   | stb_truetype   | | ------------- | -------------: | ---------: | -------------: | | `glyf`        | **`0.550 ms`** | `0.854 ms` |   `0.703 ms`   | | `gvar`        | **`2.270 ms`** | `4.594 ms` |              - | | `CFF`         | **`1.054 ms`** | `5.223 ms` |   `3.262 ms`   | | `CFF2`        | **`1.765 ms`** | `5.995 ms` |            …
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/README.md)

> **Note:** FreeType is surprisingly slow, so I'm worried that I've messed something up.
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/README.md)

> freetype_dep = dependency('freetype2', version : '>=2.8')
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/benches/outline/meson.build)

> if (FT_Load_Glyph(m_face, gid, FT_LOAD_NO_SCALE)) {
>
> — [github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc…](https://github.com/harfbuzz/ttf-parser/blob/dcb583b911f740b34c2aea2f93b9efc3d490f8cb/benches/outline/outline.cc)

> > **This crate is in maintenance mode. Bug fixes only — no new features.**
>
> — [github.com/harfbuzz/ttf-parser/blob/0c7291223fe9e0bc2808f0255cb9910…](https://github.com/harfbuzz/ttf-parser/blob/0c7291223fe9e0bc2808f0255cb991066eedd796/README.md)

> > **For new projects, we recommend [fontations](https://github.com/googlefonts/fontations)** > (`read-fonts` and `skrifa`), which is actively developed by Google Fonts, has broader table > support, and is the direction the Rust font ecosystem is moving.
>
> — [github.com/harfbuzz/ttf-parser/blob/0c7291223fe9e0bc2808f0255cb9910…](https://github.com/harfbuzz/ttf-parser/blob/0c7291223fe9e0bc2808f0255cb991066eedd796/README.md)

</details>
