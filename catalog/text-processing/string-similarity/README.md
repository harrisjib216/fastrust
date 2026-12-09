# String similarity and fuzzy matching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** strsim.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**frizbee (SIMD fuzzy matcher with typo tolerance)**](saghen-frizbee.md) | SIMD Smith-Waterman fuzzy matcher, about 4x faster than nucleo on Chromium paths and 17x to 46x on Arabic and Korean text in its author's benchmarks, with optional typo tolerance. | A | ✅ Holds up |
| [**rapid-fuzzy (Rust fuzzy search on the nucleo matcher plus string metrics for Node.js and WebAssembly, against fuse.js, fuzzysort and uFuzzy)**](derodero24-rapid-fuzzy.md) | Fuzzy search and string metrics for JavaScript from a Rust core: about 180x fuse.js and 1.6x fuzzysort on 10,000 items, but slower than fuzzysort on small lists. | A | ✅ Holds up |
| [**nucleo (fzf-style fuzzy matcher)**](helix-editor-nucleo.md) | fzf-scoring fuzzy matcher from the Helix editor, measured 3x to 9x faster than skim's fuzzy-matcher in its own and an independent benchmark. | B | ✅ Holds up |
| [**fuzzrank-wasm (fuzzy command-palette search, Rust fuzzrank crate compiled to 47 KB of WebAssembly)**](ashiemugwa1997-portfolio-fuzzrank-wasm.md) | A 47 KB WebAssembly fuzzy matcher for command palettes that its own script times at 94x faster than Fuse.js over 16,000 paths. | C | ✅ Holds up |
| [**eddie (edit distance and Jaro metrics)**](thaumant-eddie.md) | Edit-distance crate that beat strsim 0.9 by 1.2x to 12x in 2019; strsim has since rewritten its slowest metric and eddie has not been touched since 2020. | C | 🟡 Holds up in part |
| [**hamming_rs (AVX2 bitwise Hamming distance and popcount)**](jewave-hamming-rs.md) | Bitwise Hamming distance and popcount over byte slices with an AVX2 Harley-Seal path, about 3x faster than the hamming crate on large buffers. | C | 🟡 Holds up in part |
| [**jaro_winkler**](joshuaclayton-jaro-winkler.md) | Byte-based Jaro-Winkler that measured 2.3x to 5.7x faster than strsim 0.10 in 2022; it returns different scores from strsim 0.11 and the table predates both crates' rewrites. | C | 🟡 Holds up in part |
| [**norm (fzf v1/v2 ports)**](nomad-norm.md) | Rust ports of fzf's v1 and v2 matching algorithms; 3.9x to 9.3x faster than fuzzy-matcher in its author's benchmark, but level with nucleo on a real completion list. | C | 🟡 Holds up in part |
| [**symspell_rs (SymSpell spelling correction and bit-parallel OSA distance)**](wolfgarbe-symspell-rs.md) | Rust SymSpell from its original author; its bounded bit-parallel OSA distance is about 11x faster than strsim's osa_distance on misspelled words, though not like for like. | C | 🟡 Holds up in part |
| [**rapidfuzz (bit-parallel string distances)**](rapidfuzz-rapidfuzz-rs.md) | Rust port of the RapidFuzz C++ string-metric library; its charts show Levenshtein, OSA and Jaro 5x to 16x faster than strsim 0.10 on 126-character strings. | D | 🟡 Holds up in part |
| [**generic_levenshtein**](crates-io-crates-generic-levenshtein.md) | Generic Levenshtein over any slice; its own benchmark shows strsim and eddie faster except on identical inputs, and on &str it measures bytes, not characters. | C | ❌ Doesn't hold up |
