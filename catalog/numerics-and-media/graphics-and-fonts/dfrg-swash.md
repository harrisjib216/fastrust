# swash (glyph scaling and text shaping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Pure-Rust font introspection, shaping and glyph rendering; its 2021 claim of 10-20% over FreeType and HarfBuzz was never backed by published numbers and was withdrawn in 2025.

| | |
|---|---|
| **Beats** | FreeType for glyph scaling and HarfBuzz for shaping (versions not stated); 2021 |
| **Claimed result** | Withdrawn claim from the original README: "a general improvement over FreeType and Harfbuzz by about 10-20% on average", with larger wins scaling PostScript outlines and shaping with complex features, and shaping with Calibri and Noto Sans Myanmar "almost twice as fast"; no per-benchmark numbers were published |
| **Workload** | Unpublished microbenchmarks of glyph outline scaling (TrueType and PostScript/CFF) and of shaping text runs, including complex-feature fonts such as Calibri and Noto Sans Myanmar. |
| **Metric** | time |
| **Measured** | 2021 |
| **Last commit** | 2026-11-13 |
| **Platforms** | Any; no_std |
| **Install** | cargo add swash |
| **Links** | [repository](https://github.com/dfrg/swash) · [documentation](https://docs.rs/swash) · [benchmark](https://github.com/dfrg/swash/blob/356c725e8e5800a0fecceddc047cbaacd73cb622/README.md) |

## Verdict

The 2021 README claimed swash was about 10-20% faster than FreeType and HarfBuzz on average, and almost twice as fast shaping Calibri and Noto Sans Myanmar, from "preliminary microbenchmarks" that were never published. Its author removed the claim in August 2025 as years old, unevaluated and dubious, and swash's outline loading has since been replaced by skrifa, so the code it described no longer runs.

**Why tier D:** A directional first-party statement with no published numbers per workload, no benchmark code in the repository, and no hardware, toolchain or library versions.

## Use it when

- You want glyph rasterization with hinting, color glyphs and variable fonts in pure Rust, for example through cosmic-text, and do not need FreeType-identical output.

## Skip it when

- You picked it for speed over FreeType or HarfBuzz: there are no published numbers to support that.
- You need a HarfBuzz-conformant shaper; HarfRust tracks HarfBuzz releases and its test suite.

## How it is fast

In 2021 it used its own zero-copy font parsing, a shaper built around pre-shaping cluster analysis, and its own outline scaler and hinter feeding the zeno rasterizer. Since 2023-2024 outline loading and hinting go through skrifa, and zeno still rasterizes.

## What it costs

- Its shaper does not track HarfBuzz's test suite, so output can differ from HarfBuzz on complex scripts.
- Hinted output is not guaranteed to match FreeType pixel for pixel.

## Problems with the evidence

- The claim dates from swash's first commit in April 2021; the author removed it in August 2025, writing in the commit that the claims were many years old, had not been evaluated recently and were therefore dubious.
- No benchmark code or results were ever in the repository.
- swash's scaler now loads outlines with skrifa (a dependency since 2023 for CFF and 2024 for TrueType), so any 2021 scaling comparison measured code that has been replaced.
- FreeType and HarfBuzz have both had substantial performance work since 2021.

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> Performance is a primary goal for this crate and preliminary microbenchmarks show a general improvement over FreeType and Harfbuzz by about 10-20% on average and some cases show substantial wins, particularly when scaling Postscript outlines or shaping text with complex features. Specifically, shaping runs with fonts like Calibri and Noto Sans Myanmar is almost twice as fast.
>
> — [github.com/dfrg/swash/blob/356c725e8e5800a0fecceddc047cbaacd73cb622…](https://github.com/dfrg/swash/blob/356c725e8e5800a0fecceddc047cbaacd73cb622/README.md)

> A comprehensive set of benchmarks (and test cases!) are needed here to gain more insight and track regressions.
>
> — [github.com/dfrg/swash/blob/356c725e8e5800a0fecceddc047cbaacd73cb622…](https://github.com/dfrg/swash/blob/356c725e8e5800a0fecceddc047cbaacd73cb622/README.md)

> skrifa = { version = ">= 0.31.1, <= 0.50", default-features = false }
>
> — [github.com/dfrg/swash/blob/db9d67310b1e34dbcfbac1e3051dcd1e16cfbc14…](https://github.com/dfrg/swash/blob/db9d67310b1e34dbcfbac1e3051dcd1e16cfbc14/Cargo.toml)

> let outlines = skrifa_font.map(|font_ref| font_ref.outline_glyphs());
>
> — [github.com/dfrg/swash/blob/db9d67310b1e34dbcfbac1e3051dcd1e16cfbc14…](https://github.com/dfrg/swash/blob/db9d67310b1e34dbcfbac1e3051dcd1e16cfbc14/src/scale/mod.rs)

</details>
