# UTF-8 and Unicode

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** std::str::from_utf8 and char iteration.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**simdutf (Rust bindings to the simdutf C++ library)**](nugine-simdutf-rs.md) | Rust bindings to the simdutf C++ library: 10x to 15x faster UTF-8 validation than std on non-Latin text and 4.5x to 21x faster UTF-8 to UTF-16 than an encode_utf16 loop. | A | ✅ Holds up |
| [**simdutf8 (SIMD UTF-8 validation)**](rusticstuff-simdutf8.md) | SIMD drop-in for std::str::from_utf8: up to 23x faster on valid non-ASCII text and up to 4x on ASCII for inputs of 64 bytes or more. | A | ✅ Holds up |
| [**std str::chars().count() word-at-a-time counting (Rust 1.60)**](std-str-chars-count.md) | Rust 1.60 made str::chars().count() about 4x to 5x faster on medium and large strings by counting a machine word at a time. | B | ✅ Holds up |
| [**finl_unicode (grapheme clusters and character categories)**](dahosek-finl-unicode.md) | Forward grapheme-cluster iterator and character-category lookups; about 2.9x to 5x faster than unicode-segmentation in the author's benchmarks. | C | ✅ Holds up |
| [**encoding_rs (WHATWG character encodings)**](hsivonen-encoding-rs.md) | Firefox's WHATWG encoding library: legacy decode 3x to 48x as fast as rust-encoding in 2018, but default CJK legacy encode is up to 100x slower. | A | 🟡 Holds up in part |
