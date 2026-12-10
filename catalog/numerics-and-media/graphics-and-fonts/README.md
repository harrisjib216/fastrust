# 2D graphics and font rendering

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** FreeType/Cairo through bindings, or rusttype.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**AGG.rs (agg-rust, safe-Rust port of Anti-Grain Geometry, against C++ AGG 2.6)**](larsbrubaker-agg-rust.md) | Safe-Rust port of the Anti-Grain Geometry software renderer with byte-identical output, measured as fast as or faster than C++ AGG 2.6 on 9 of 11 demos. | A | ✅ Holds up |
| [**Skia Canvas (Canvas API for Node.js, against node-canvas)**](samizdatco-skia-canvas.md) | Rust/Skia implementation of the browser Canvas API for Node.js that ran 1.3x-9.3x faster than Cairo-based node-canvas one operation at a time, and up to 39.5x with its multi-threaded async rendering. | A | ✅ Holds up |
| [**glyphux (multi-channel signed distance fields, against msdfgen)**](azazel-labs-glyphux.md) | Pure-Rust MSDF/MTSDF/SDF generator that was 3.7x-3.9x faster than msdfgen 1.13 single-threaded on two fonts, with TrueType output bit-identical to msdfgen's. | C | ✅ Holds up |
| [**tlottie (Lottie animation renderer, Rust, SIMD)**](dkaraush-tlottie.md) | Dependency-light Lottie renderer with SIMD rasterization; 23%-70% lower frame time than Telegram's rlottie across four platforms and below ThorVG on almost every sticker pack at small sizes. | C | ✅ Holds up |
| [**Vello CPU (sparse-strips 2D renderer)**](linebender-vello-vello-cpu.md) | Linebender's CPU 2D renderer; about 3-5x faster than Cairo and 3-8x faster than tiny-skia single-threaded in the Blend2D benchmark, more with threads. | C | ✅ Holds up |
| [**O3d (@omernach/o3d)**](omern8878-o3d.md) | Rust/WASM instanced WebGPU renderer: 7x less CPU than three.js per static frame and fewer upload bytes, but the same GPU-inclusive frame time. | A | 🟡 Holds up in part |
| [**svg2png-wasm (resvg compiled to WebAssembly, against sharp)**](ssssota-svg2png-wasm.md) | resvg as a portable Wasm module: 5.4x faster than sharp on a tiny icon, 1.3x to 3.4x slower on real drawings, slower than resvg-js throughout. | A | 🟡 Holds up in part |
| [**tiny-skia (CPU 2D rasterizer)**](linebender-tiny-skia.md) | Pure-Rust port of a Skia subset; beats Cairo on gradients, filtered patterns and hairlines but loses on rectangles and blending, and is level with Cairo overall. | A | 🟡 Holds up in part |
| [**resvg-js (SVG to PNG for Node.js, against sharp and svg2img)**](yisibl-resvg-js.md) | Node.js and Wasm binding of the resvg SVG renderer; its single 2021 benchmark has it 1.33x faster than sharp and 2x faster than svg2img on one SVG. | B | 🟡 Holds up in part |
| [**@woff2/woff2-rs (pure-Rust WOFF2 to TTF/OTF decoder for Node.js via napi-rs, against wawoff2 and Google's C++ woff2)**](yisibl-node-woff2-rs.md) | A pure-Rust WOFF2 decoder for Node.js: about 1.3x faster than the wawoff2 WebAssembly package but 35% slower than a native binding of Google's C++ woff2. | C | 🟡 Holds up in part |
| [**ab_glyph (font loading, layout and rasterization)**](alexheretic-ab-glyph.md) | Rewrite of rusttype by its maintainer; 1.56x faster layout with .ttf fonts and 8.85x with .otf in a 2020 benchmark, with rasterization shared with rusttype. | C | 🟡 Holds up in part |
| [**HarfRust (text shaping)**](harfbuzz-harfrust.md) | Rust port of HarfBuzz's shaper on Fontations' read-fonts, which aims for parity with HarfBuzz rather than a speedup; its last numbered claim was "less than 25% slower", since withdrawn. | C | 🟡 Holds up in part |
| [**ttf-parser (font parsing and glyph outlining)**](harfbuzz-ttf-parser.md) | Zero-allocation, safe TrueType/OpenType parser; a 2021 benchmark had it outlining glyphs 1.3x to 5x faster than FreeType, numbers its maintainers have since withdrawn as stale. | C | 🟡 Holds up in part |
| [**WAMR3D**](aymen94-wamr3d.md) | three.js-style 3D engine with a Rust/WASM core: 5.4x three.js WebGL on 50,000 separate meshes (18x only against three's WebGPU path), 2.7x-3.7x instanced. | C | 🟡 Holds up in part |
| [**fontdue (glyph rasterizer and layout)**](mooman219-fontdue.md) | no_std pure-Rust glyph rasterizer and simple layout; 2020 charts show it ahead of rusttype, ab_glyph and FreeType, with no numbers in text. | D | 🟡 Holds up in part |
| [**rustybuzz (text shaping)**](harfbuzz-rustybuzz.md) | Pure-Rust port of HarfBuzz's shaper on top of ttf-parser; by its own README 1.5-2x slower than HarfBuzz, and now archived in favour of HarfRust. | C | ❌ Doesn't hold up |
| [**swash (glyph scaling and text shaping)**](dfrg-swash.md) | Pure-Rust font introspection, shaping and glyph rendering; its 2021 claim of 10-20% over FreeType and HarfBuzz was never backed by published numbers and was withdrawn in 2025. | D | ❌ Doesn't hold up |
