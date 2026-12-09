# UTF-8 and Unicode

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** std::str::from_utf8 and char iteration.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**simd-utf16-len (UTF-16 length of a UTF-8 string)**](symind-simd-utf16-len.md) | Counts the UTF-16 length of a UTF-8 string without encoding it; 15.8x to 24.0x faster than encode_utf16().count() on non-ASCII text in its CI runs. | A | ✅ Holds up |
| [**simdutf (Rust bindings to the simdutf C++ library)**](nugine-simdutf-rs.md) | Rust bindings to the simdutf C++ library: 10x to 15x faster UTF-8 validation than std on non-Latin text and 4.5x to 21x faster UTF-8 to UTF-16 than an encode_utf16 loop. | A | ✅ Holds up |
| [**simdutf8 (SIMD UTF-8 validation)**](rusticstuff-simdutf8.md) | SIMD drop-in for std::str::from_utf8: up to 23x faster on valid non-ASCII text and up to 4x on ASCII for inputs of 64 bytes or more. | A | ✅ Holds up |
| [**std [u8]::is_ascii and str::is_ascii word-at-a-time and SIMD checks (Rust 1.46, 1.85, 1.95)**](std-slice-is-ascii.md) | std's is_ascii went from a byte loop to usize-at-a-time (1.46) to SIMD (1.85, fixed in 1.95): about 11x, then 3x, faster; 1.95 undid a 22x AVX-512 regression. | A | ✅ Holds up |
| [**std str::chars().count() word-at-a-time counting (Rust 1.60)**](std-str-chars-count.md) | Rust 1.60 made str::chars().count() about 4x to 5x faster on medium and large strings by counting a machine word at a time. | B | ✅ Holds up |
| [**char_index (IndexedChars)**](unicode-entropy-char-index.md) | Char-indexable string: 4 ns to fetch a character by index vs 126 ns for chars().nth, at half the memory of a Vec<char>. | C | ✅ Holds up |
| [**finl_unicode (grapheme clusters and character categories)**](dahosek-finl-unicode.md) | Forward grapheme-cluster iterator and character-category lookups; about 2.9x to 5x faster than unicode-segmentation in the author's benchmarks. | C | ✅ Holds up |
| [**smoothutf8 (short-string UTF-8 validation)**](iainmcgin-smooth-utf8.md) | Formally verified UTF-8 validator tuned for short strings; 2x-5x faster than core::str::from_utf8 below 32 bytes, equal on long ASCII. | C | ✅ Holds up |
| [**std branchless ASCII case conversion, make_ascii_lowercase and friends (Rust 1.35)**](std-ascii-case-conversion.md) | Since Rust 1.35, std's ASCII case conversion uses a branchless bit trick instead of a lookup table, which LLVM vectorizes: about 5x faster on a 6.8 kB string. | C | ✅ Holds up |
| [**std str::from_utf8 word-at-a-time ASCII fast path (Rust 1.7)**](std-str-from-utf8-ascii-fast-path.md) | Since Rust 1.7, std's UTF-8 validation skips ASCII runs two machine words at a time: 7-14x faster on ASCII input, unchanged on Japanese text. | C | ✅ Holds up |
| [**unicode-ident (XID_Start / XID_Continue lookup)**](dtolnay-unicode-ident.md) | Unicode identifier-character lookup (UAX #31) that answers XID_Start/XID_Continue in under half a nanosecond, 4.5x to 10.6x faster than unicode-xid in its author's benchmark. | C | ✅ Holds up |
| [**encoding_rs (WHATWG character encodings)**](hsivonen-encoding-rs.md) | Firefox's WHATWG encoding library: legacy decode 3x to 48x as fast as rust-encoding in 2018, but default CJK legacy encode is up to 100x slower. | A | 🟡 Holds up in part |
| [**icu_normalizer (ICU4X Unicode normalization)**](unicode-org-icu4x-icu-normalizer.md) | ICU4X's NFC/NFD/NFKC/NFKD normalizer: 1.8x to 109x faster than the older Rust normalizer in its author's 2022 run, which measured unic-normal while labelling it unicode-normalization. | A | 🟡 Holds up in part |
| [**simd_cesu8 (SIMD CESU-8 and Modified UTF-8 encoding and decoding)**](seancroach-simd-cesu8.md) | CESU-8/MUTF-8 codec: 25x faster than cesu8 encoding text that needs no rewriting, but slower decoding the surrogate pairs that set CESU-8 apart from UTF-8. | A | 🟡 Holds up in part |
| [**xutf (UTF-8/16/32 transcoding and terminal text)**](can1357-xutf.md) | Branchless pext/pdep UTF transcoder plus terminal text primitives; 10x+ std's per-char transcoding, but only sometimes ahead of simdutf and encoding_rs. | C | 🟡 Holds up in part |
| [**content_inspector (binary-or-text and BOM detection)**](sharkdp-content-inspector.md) | Guesses whether a buffer is binary or text (and which UTF BOM it has) from its first 1 KB; its README says about 250x faster than file --mime, with no benchmark behind the number. | D | 🟡 Holds up in part |
| [**simd-normalizer (SIMD Unicode normalization)**](devexzh-simd-normalizer.md) | SIMD-scanning NFC/NFD/NFKC/NFKD normalizer: far ahead of unicode-normalization and ICU4X on ASCII and already-normalized text, about level with ICU4X elsewhere, in a chart-only benchmark. | D | 🟡 Holds up in part |
| [**ada-idna (IDNA to_ascii/to_unicode, against the idna crate)**](ada-url-idna-rust.md) | Zero-dependency Rust port of ada's C++ IDNA code whose '13-19x faster than idna' rows are implausible single-domain cases; on batches it is slower than the idna crate. | C | ❌ Doesn't hold up |
| [**charset-normalizer-rs (encoding detection)**](nickspring-charset-normalizer-rs.md) | Rust port of Python's charset-normalizer encoding detector; its 2023 claim of 4x over the Python build no longer holds against the Python project's own 2026 numbers. | C | ❌ Doesn't hold up |
