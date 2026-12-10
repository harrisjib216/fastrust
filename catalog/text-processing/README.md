# Text processing

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Regular expressions](regex/README.md)

**The default:** The regex crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**regex 1.9+ (regex-automata meta engine rewrite)**](regex/rust-lang-regex-regex-1-9-meta-engine.md) | The regex crate's 1.9 rewrite onto regex-automata: the default Rust regex engine searches about 1.5x faster on average than 1.7. | C | ✅ Holds up |
| [**regex-lite (small, fast-building regex)**](regex/rust-lang-regex-regex-lite.md) | Drop-in subset of the regex crate that builds in about 40% of the time and adds about a sixth of the binary size, at the cost of much slower searches. | C | ✅ Holds up |
| [**rusty_expressions (pure-Rust Oniguruma regex engine)**](regex/remade-with-rust-rusty-expressions.md) | Safe-Rust reimplementation of the archived Oniguruma regex engine, match-equivalent on 5M differential cases and about 3x faster than libonig on its 23-case suite. | C | ✅ Holds up |
| [**resharp (RE#, derivative-based regex engine)**](regex/ieviev-resharp.md) | Derivative-based regex engine with intersection, complement and lookarounds; the author measures it ahead of regex on many workloads, but it has no captures and compiles slower. | A | 🟡 Holds up in part |
| [**hyperscan (Rust bindings to Intel Hyperscan)**](regex/flier-rust-hyperscan.md) | Rust bindings to Intel's Hyperscan; tops rebar's search ranking and wins big on multi-pattern scans, but with different match semantics and slow compiles. | B | 🟡 Holds up in part |
| [**rure-go (Go bindings to Rust's regex)**](regex/burntsushi-rure-go.md) | cgo bindings that let Go programs use Rust's regex engine; 1.4x to 411x faster than Go's regexp on large haystacks in 2016, but slower on tiny inputs because of cgo call overhead. | B | 🟡 Holds up in part |
| [**@stll/regex-set (regex-automata multi-pattern matching for Node.js and Bun, against JS RegExp)**](regex/stella-regex-set.md) | Rust regex-automata bindings that match many regexes in one pass, 2x to 6x faster than JavaScript RegExps on multi-pattern and backtracking-prone scans and slower on simple single patterns. | C | 🟡 Holds up in part |
| [**pidgin (grammar-generated regexes)**](regex/dfhoughton-pidgin.md) | Grammar library whose trie-factored regexes are 7-9x faster than a naive anchored alternation but up to 330x slower unanchored, against regex 1.7. | C | 🟡 Holds up in part |
| [**proc-macro-regex (regex compiled to Rust code at build time)**](regex/linkted-proc-macro-regex.md) | Macro that turns a fixed regex into a dependency-free matching function at compile time; 13% to 68% more throughput than regex 1.x in 2021 on three short anchored patterns. | C | 🟡 Holds up in part |
| [**regex-filtered (FilteredRE2-style prefiltering for regex)**](regex/ua-parser-uap-rust-regex-filtered.md) | RE2's FilteredRE2 idea on top of the regex crate: about 13x faster than trying 633 regexes in turn and 1.25x faster than FilteredRE2 in its one published run. | C | 🟡 Holds up in part |
| [**ReXile (regex engine tuned for fast compilation, against the regex crate)**](regex/ksd-co-rexile.md) | Small safe-Rust regex engine with lookaround and backreferences that claims 10-100x faster pattern compilation than regex, without published current measurements; matching is mixed. | C | 🟡 Holds up in part |
| [**wellformed-validate**](regex/hariria-wellformed.md) | Hand-written TIN/SSN/ZIP format validators; the README's 94x win over regex compares against a scan of every built-in pattern, not one regex. | C | 🟡 Holds up in part |
| [**pcre2 (Rust bindings to PCRE2 with JIT)**](regex/burntsushi-rust-pcre2.md) | Rust bindings to PCRE2; the JIT wins some rebar workloads but is about 2x slower than the regex crate overall. | C | ❌ Doesn't hold up |

## [String and byte search](string-search/README.md)

**The default:** str::find, contains and split.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**newline_normalizer (CRLF/LF normalization, against newline-converter and regex)**](string-search/digitalcortex-newline-normalizer.md) | Converts text to LF or CRLF line endings 2.5-7.6x faster than newline-converter and 3x faster than a regex, returning the input borrowed when nothing changes. | A | ✅ Holds up |
| [**bytecount (byte and UTF-8 char counting)**](string-search/llogiq-bytecount.md) | Counts a byte or UTF-8 chars in a slice; with SIMD dispatch an independent 2026 run found it 12.5x faster than a naive count in cache, but no faster once data comes from RAM. | B | ✅ Holds up |
| [**daachorse (double-array Aho-Corasick)**](string-search/daac-tools-daachorse.md) | Double-array Aho-Corasick that searched 1.1x to 4.3x faster than the aho-corasick crate in its authors' benchmarks, with far less memory than aho-corasick's DFA. | B | ✅ Holds up |
| [**std str::contains SSE2 fast path for short needles (Rust 1.67)**](string-search/std-str-contains-sse2.md) | Rust 1.67 made str::contains with short needles 6x to 9x faster in long-haystack benchmarks on x86_64 by replacing Two-Way with an SSE2 scan. | B | ✅ Holds up |
| [**@stll/aho-corasick (BurntSushi's aho-corasick for Node.js and Bun, against pure-JS Aho-Corasick packages)**](string-search/stella-aho-corasick.md) | Node-API bindings to the aho-corasick crate behind ripgrep, 13x to 30x faster than the best pure-JavaScript Aho-Corasick packages. | C | ✅ Holds up |
| [**@stll/fuzzy-search (Myers bit-parallel approximate substring search for Node.js and Bun)**](string-search/stella-fuzzy-search.md) | Approximate substring search (within k edits, with offsets) for Node.js and Bun on a Rust Myers bit-vector engine, 16x to 34x faster than fastest-levenshtein over a sliding window. | C | ✅ Holds up |
| [**cow-utils (allocation-avoiding str::replace and case conversion)**](string-search/rreverser-cow-utils-rs.md) | Cow-returning versions of str::replace and the case conversions; in its 2020 benchmark a replace that matched nothing took 54 ns instead of 99 ns. | C | ✅ Holds up |
| [**memchr (memchr::memmem substring search)**](string-search/burntsushi-memchr.md) | SIMD substring search for &[u8] that runs about 5x to 6x faster than std's str::find across 53 benchmarks. | C | ✅ Holds up |
| [**memx (memchr/memmem and friends)**](string-search/aki-akaguma-memx.md) | Pure-Rust memchr/memmem/memcmp family with SSE2/AVX2; 10x faster than str::find on many short haystacks, but measured against memchr 2.5 in 2023. | A | 🟡 Holds up in part |
| [**naive_opt (memchr-accelerated naive substring search)**](string-search/aki-akaguma-naive-opt.md) | Naive substring search that jumps between candidate bytes with memchr; 7.5x faster than str::find on its own synthetic short-line benchmark from a 2007 CPU and rustc 1.66. | A | 🟡 Holds up in part |
| [**StringZilla (Rust bindings, substring search)**](string-search/ashvardanian-stringzilla.md) | SIMD string library in C with Rust bindings; reverse search is 3.5x-4.9x faster than memchr, but forward search beats memmem only on AVX-512 x86. | A | 🟡 Holds up in part |
| [**flashtext2 (keyword extraction and replacement, Python package)**](string-search/shner-elmo-flashtext2.md) | A Rust rewrite of the flashtext keyword extractor; claims 2.5-3x faster extraction and about 10x faster replacement, with numbers only in charts. | B | 🟡 Holds up in part |
| [**jetscii (SSE4.2 byte-set and substring search)**](string-search/shepmaster-jetscii.md) | SSE4.2 search for sets of up to 16 bytes and for substrings; beats std's substring search by about 1.7x, but memchr::memmem is about 2.7x faster still. | B | 🟡 Holds up in part |
| [**sliceslice (SIMD single-substring search)**](string-search/cloudflare-sliceslice-rs.md) | SIMD yes/no substring search; about 3.8x faster than current std across rebar's benchmarks, but memchr::memmem is as fast or faster and also returns offsets. | B | 🟡 Holds up in part |
| [**bset (const byte and ASCII sets)**](string-search/grego-bset.md) | Const-constructible byte and ASCII sets packed as bitmasks; the stacked byte-set variant beat std's is_ascii_* by 1.7-2.5x in a 2021 run, while the plain ASCII set was slower than std for letters. | C | 🟡 Holds up in part |
| [**bstr (byte strings with reusable Finder and line iteration)**](string-search/burntsushi-bstr.md) | Byte-string extension traits for &[u8]; a line-by-line grep ran 2.8x faster than String plus str::contains, measured before Rust 1.67. | C | 🟡 Holds up in part |
| [**fast_whitespace_collapse (collapse runs of spaces/tabs)**](string-search/digitalcortex-fast-whitespace-collapse.md) | SIMD whitespace collapser that is 29x faster than a regex but only about 10% faster than a plain byte loop. | C | 🟡 Holds up in part |
| [**fastcmp (byte slice equality)**](string-search/saschagrunert-fastcmp.md) | A Compare trait whose feq replaces == on byte slices with a build-script-generated, length-specialised word compare; claims 2.5x over std at 256 bytes in one 2017 microbenchmark. | C | 🟡 Holds up in part |
| [**replace-string-rs (Rust str::replace exposed to Node.js, against String.prototype.replace/replaceAll)**](string-search/2nthony-replace-string-rs.md) | A one-function Node binding of Rust's str::replace that is 4x slower than String.replace on short strings and 1.2x to 1.6x faster on long ones. | C | 🟡 Holds up in part |
| [**std str::find(char) and [u8]::contains via memchr (Rust 1.24)**](string-search/std-str-find-char-memchr.md) | Since Rust 1.24, str::find(char) and [u8]::contains scan with core's word-at-a-time memchr; claimed 10x and 3x faster, with no benchmark published. | C | 🟡 Holds up in part |
| [**suffix (suffix tables)**](string-search/burntsushi-suffix.md) | Suffix array for many substring queries over one fixed text in logarithmic time; its 478x lead over str::contains is a 2016 number, before std's scan gained memchr and SIMD paths. | C | 🟡 Holds up in part |

## [UTF-8 and Unicode](utf8-and-unicode/README.md)

**The default:** std::str::from_utf8 and char iteration.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@rust-js-replacements/string-width (Rust drop-in for sindresorhus/string-width via napi-rs and wasm)**](utf8-and-unicode/teddydarkvador-rust-js-replacements-string-width.md) | A verified-identical Rust string-width that is 4-8x faster on CJK, emoji and mixed text on Node 24, and no faster on short coloured ASCII. | A | ✅ Holds up |
| [**ftfy-rs (Rust port of ftfy's text-repair pipeline for Python)**](utf8-and-unicode/brixtonpham-ftfy-rs.md) | ftfy's mojibake repair and normalization reimplemented in Rust, about 11-14x faster per document with identical output. | A | ✅ Holds up |
| [**simd-utf16-len (UTF-16 length of a UTF-8 string)**](utf8-and-unicode/symind-simd-utf16-len.md) | Counts the UTF-16 length of a UTF-8 string without encoding it; 15.8x to 24.0x faster than encode_utf16().count() on non-ASCII text in its CI runs. | A | ✅ Holds up |
| [**simdutf (Rust bindings to the simdutf C++ library)**](utf8-and-unicode/nugine-simdutf-rs.md) | Rust bindings to the simdutf C++ library: 10x to 15x faster UTF-8 validation than std on non-Latin text and 4.5x to 21x faster UTF-8 to UTF-16 than an encode_utf16 loop. | A | ✅ Holds up |
| [**simdutf8 (SIMD UTF-8 validation)**](utf8-and-unicode/rusticstuff-simdutf8.md) | SIMD drop-in for std::str::from_utf8: up to 23x faster on valid non-ASCII text and up to 4x on ASCII for inputs of 64 bytes or more. | A | ✅ Holds up |
| [**std [u8]::is_ascii and str::is_ascii word-at-a-time and SIMD checks (Rust 1.46, 1.85, 1.95)**](utf8-and-unicode/std-slice-is-ascii.md) | std's is_ascii went from a byte loop to usize-at-a-time (1.46) to SIMD (1.85, fixed in 1.95): about 11x, then 3x, faster; 1.95 undid a 22x AVX-512 regression. | A | ✅ Holds up |
| [**utf8-to-utf32 (SIMD UTF-8 to UTF-32 conversion)**](utf8-and-unicode/lu-zero-utf8-to-utf32.md) | Validating UTF-8 to UTF-32 conversion at 4.6-7.3x std's from_utf8 + chars() with AVX-512, and ahead of simdutf C++ on x86. | A | ✅ Holds up |
| [**std str::chars().count() word-at-a-time counting (Rust 1.60)**](utf8-and-unicode/std-str-chars-count.md) | Rust 1.60 made str::chars().count() about 4x to 5x faster on medium and large strings by counting a machine word at a time. | B | ✅ Holds up |
| [**char_index (IndexedChars)**](utf8-and-unicode/unicode-entropy-char-index.md) | Char-indexable string: 4 ns to fetch a character by index vs 126 ns for chars().nth, at half the memory of a Vec<char>. | C | ✅ Holds up |
| [**finl_unicode (grapheme clusters and character categories)**](utf8-and-unicode/dahosek-finl-unicode.md) | Forward grapheme-cluster iterator and character-category lookups; about 2.9x to 5x faster than unicode-segmentation in the author's benchmarks. | C | ✅ Holds up |
| [**smoothutf8 (short-string UTF-8 validation)**](utf8-and-unicode/iainmcgin-smooth-utf8.md) | Formally verified UTF-8 validator tuned for short strings; 2x-5x faster than core::str::from_utf8 below 32 bytes, equal on long ASCII. | C | ✅ Holds up |
| [**std branchless ASCII case conversion, make_ascii_lowercase and friends (Rust 1.35)**](utf8-and-unicode/std-ascii-case-conversion.md) | Since Rust 1.35, std's ASCII case conversion uses a branchless bit trick instead of a lookup table, which LLVM vectorizes: about 5x faster on a 6.8 kB string. | C | ✅ Holds up |
| [**std str::from_utf8 word-at-a-time ASCII fast path (Rust 1.7)**](utf8-and-unicode/std-str-from-utf8-ascii-fast-path.md) | Since Rust 1.7, std's UTF-8 validation skips ASCII runs two machine words at a time: 7-14x faster on ASCII input, unchanged on Japanese text. | C | ✅ Holds up |
| [**unicode-ident (XID_Start / XID_Continue lookup)**](utf8-and-unicode/dtolnay-unicode-ident.md) | Unicode identifier-character lookup (UAX #31) that answers XID_Start/XID_Continue in under half a nanosecond, 4.5x to 10.6x faster than unicode-xid in its author's benchmark. | C | ✅ Holds up |
| [**encoding_rs (WHATWG character encodings)**](utf8-and-unicode/hsivonen-encoding-rs.md) | Firefox's WHATWG encoding library: legacy decode 3x to 48x as fast as rust-encoding in 2018, but default CJK legacy encode is up to 100x slower. | A | 🟡 Holds up in part |
| [**icu_normalizer (ICU4X Unicode normalization)**](utf8-and-unicode/unicode-org-icu4x-icu-normalizer.md) | ICU4X's NFC/NFD/NFKC/NFKD normalizer: 1.8x to 109x faster than the older Rust normalizer in its author's 2022 run, which measured unic-normal while labelling it unicode-normalization. | A | 🟡 Holds up in part |
| [**simd_cesu8 (SIMD CESU-8 and Modified UTF-8 encoding and decoding)**](utf8-and-unicode/seancroach-simd-cesu8.md) | CESU-8/MUTF-8 codec: 25x faster than cesu8 encoding text that needs no rewriting, but slower decoding the surrogate pairs that set CESU-8 apart from UTF-8. | A | 🟡 Holds up in part |
| [**@fengmk2/iconv (encoding_rs charset conversion for Node.js via napi-rs, against iconv-lite)**](utf8-and-unicode/fengmk2-iconv.md) | encoding_rs charset conversion for Node.js: ~9x faster than iconv-lite on long single-byte text, but 20-68x slower encoding GBK/Big5 and slower on short strings. | C | 🟡 Holds up in part |
| [**ascii_set**](utf8-and-unicode/jneem-ascii-set.md) | 128-bit bitmask for ASCII character-class membership; faster than std's Unicode char methods only for sets of three or more ranges in its 2015 benchmark. | C | 🟡 Holds up in part |
| [**CodecCat (character-encoding detection in Rust for Python)**](utf8-and-unicode/johnny-kao-codeccat.md) | Rust-backed encoding detector for Python; lower total CPU and tail latency than chardet, but slower typical latency and slightly lower decode accuracy. | C | 🟡 Holds up in part |
| [**faster-chars-count (UTF-8 char counting)**](utf8-and-unicode/aobatact-faster-chars-count.md) | Counts UTF-8 chars by counting non-continuation bytes a word or 32 bytes at a time; std's chars().count() adopted the word-at-a-time approach in Rust 1.60, so the published lead is out of date. | C | 🟡 Holds up in part |
| [**graphemex (Rust grapheme-cluster segmentation for Python)**](utf8-and-unicode/alexsukhrin-graphemex.md) | Rust grapheme segmentation for Python: about 12-20x faster than the pure-Python grapheme package at splitting, with larger batch figures that use all cores. | C | 🟡 Holds up in part |
| [**xutf (UTF-8/16/32 transcoding and terminal text)**](utf8-and-unicode/can1357-xutf.md) | Branchless pext/pdep UTF transcoder plus terminal text primitives; 10x+ std's per-char transcoding, but only sometimes ahead of simdutf and encoding_rs. | C | 🟡 Holds up in part |
| [**yore (OEM code page decoding and encoding)**](utf8-and-unicode/bonega-yore.md) | Single-byte OEM code page (CP437, CP850, CP874 and others) decoder and encoder; its 2021 report decodes non-ASCII text about 8x faster than encoding_rs but pure ASCII about 2x slower. | C | 🟡 Holds up in part |
| [**content_inspector (binary-or-text and BOM detection)**](utf8-and-unicode/sharkdp-content-inspector.md) | Guesses whether a buffer is binary or text (and which UTF BOM it has) from its first 1 KB; its README says about 250x faster than file --mime, with no benchmark behind the number. | D | 🟡 Holds up in part |
| [**simd-normalizer (SIMD Unicode normalization)**](utf8-and-unicode/devexzh-simd-normalizer.md) | SIMD-scanning NFC/NFD/NFKC/NFKD normalizer: far ahead of unicode-normalization and ICU4X on ASCII and already-normalized text, about level with ICU4X elsewhere, in a chart-only benchmark. | D | 🟡 Holds up in part |
| [**yeslogic-unicode-script (two-level table lookup of the Unicode Script property)**](utf8-and-unicode/yeslogic-unicode-script.md) | Unicode Script lookup via a two-level table, claimed ~5-10x faster than binary search in one unbenchmarked README sentence. | D | 🟡 Holds up in part |
| [**ada-idna (IDNA to_ascii/to_unicode, against the idna crate)**](utf8-and-unicode/ada-url-idna-rust.md) | Zero-dependency Rust port of ada's C++ IDNA code whose '13-19x faster than idna' rows are implausible single-domain cases; on batches it is slower than the idna crate. | C | ❌ Doesn't hold up |
| [**case-conv**](utf8-and-unicode/conradludgate-case-conv.md) | ASCII-fast-path case conversion that measured 60x faster than std in May 2022; Rust 1.63 added the same fast path to str::to_lowercase/to_uppercase. | C | ❌ Doesn't hold up |
| [**charset-normalizer-rs (encoding detection)**](utf8-and-unicode/nickspring-charset-normalizer-rs.md) | Rust port of Python's charset-normalizer encoding detector; its 2023 claim of 4x over the Python build no longer holds against the Python project's own 2026 numbers. | C | ❌ Doesn't hold up |
| [**unicode-case-mapping (table-driven char case mapping and case folding)**](utf8-and-unicode/yeslogic-unicode-case-mapping.md) | Case-mapping tables claiming ~5-10x over std's binary search, but the benchmark is all-ASCII text where std never binary-searches. | D | ❌ Doesn't hold up |

## [Locales and internationalization](locales-and-i18n/README.md)

**The default:** ICU4C (the C/C++ ICU library), or ICU4X icu_locale in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Ferrocat (Gettext PO and ICU catalog toolkit in Rust, with Node.js bindings)**](locales-and-i18n/sebastian-software-ferrocat.md) | A Rust Gettext/ICU catalog library that parses PO files about 8x faster than pofile-ts and 500x faster than npm pofile, and updates catalogs about 85x faster than GNU msgmerge. | A | ✅ Holds up |
| [**lingui-swc (native Lingui macro transformer and message extractor in Rust via napi-rs)**](locales-and-i18n/timofei-iatsenko-lingui-rust-tools.md) | A native Lingui macro transformer that processes 1,000 files 29x faster than Babel and 2.7x faster than Lingui's SWC wasm plugin, by doing only the macro step. | C | ✅ Holds up |
| [**text-transliterate (Unicode to ASCII transliteration)**](locales-and-i18n/davidbm-text-transliterate-rust.md) | Locale-aware Unicode-to-ASCII transliterator with 1.4-2.5x the throughput of the next fastest crate on Latin, Cyrillic, Han and kana text, but up to 6x slower on Thai. | A | 🟡 Holds up in part |
| [**feruca**](locales-and-i18n/theodore-s-beers-feruca.md) | Unicode Collation Algorithm in pure Rust, around 1.5x to 2x faster than the ICU4X collator by its author, with far fewer tailorings. | C | 🟡 Holds up in part |
| [**unic-langid (Unicode language identifier parsing)**](locales-and-i18n/zbraniecki-unic-locale.md) | Rust parser for Unicode language identifiers; its README's ~50x over ICU4C's Locale comes from one cold C++ timing against a Criterion mean in a 2019 gist. | C | 🟡 Holds up in part |

## [Glob and path matching](glob-and-path-matching/README.md)

**The default:** globset (or the glob crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-ignore-rs (Rust/napi-rs reimplementation of the fast-ignore gitignore matcher)**](glob-and-path-matching/drunktrader-fast-ignore-rs.md) | fast-ignore's gitignore matcher in Rust: up to 4.5x faster with many patterns or long paths, but slower than the JavaScript original on small rule sets unless you batch. | A | ✅ Holds up |
| [**Globlin (Rust napi-rs drop-in replacement for the glob v13 npm package)**](glob-and-path-matching/capsoftware-globlin.md) | A glob v13 drop-in in Rust that is 2-3x faster than glob but no faster than the pure-JS fast-glob on recursive patterns. | C | ✅ Holds up |
| [**rs-minimatch (regex-free Rust glob matcher with minimatch's API, via napi-rs)**](glob-and-path-matching/dilukangelosl-rs-minimatch.md) | A Rust glob matcher with minimatch's API and no regex compilation: 2.6x faster matching and 3.4x faster compiling than minimatch, on one directional run. | C | ✅ Holds up |
| [**zlob (SIMD glob and file walker, Zig with Rust bindings)**](glob-and-path-matching/dmtrkovalenko-zlob.md) | Zig glob and file-walking library with a Rust crate; 2.0x to 3.4x faster than the glob crate on a Linux kernel tree and 3.3x faster than walkdir for a plain walk. | C | ✅ Holds up |
| [**glob-match**](glob-and-path-matching/devongovett-glob-match.md) | Allocation-free glob matcher that interprets the pattern in place; beats globset only when globset recompiles each pattern, and is 2-4x slower than a compiled globset matcher. | B | 🟡 Holds up in part |
| [**@rust-gear/glob (file globbing for Node.js, against fast-glob)**](glob-and-path-matching/rust-gear-project-rust-gear-glob.md) | Rust glob for Node.js (globset matching and a rayon-parallel directory walk) whose globSync ran 2.4x-2.9x faster than fast-glob's sync API and 1.3x-1.6x faster than its async API on a 50k-file tree. | C | 🟡 Holds up in part |
| [**fast-glob (glob matching without a compile step)**](glob-and-path-matching/oxc-project-fast-glob.md) | Glob matcher with no compile step, from the oxc project; hundreds of times faster than compiling a globset per call, but not faster than a globset matcher compiled once. | C | 🟡 Holds up in part |
| [**wildflower (wildcard * and ? matching)**](glob-and-path-matching/cassaundra-wildflower.md) | Small no_std wildcard matcher (* and ?) that matched in 7 to 104 ns against 416 to 494 ns for 2023 wildmatch and 832 to 2,222 ns for glob in its own benchmark. | C | 🟡 Holds up in part |
| [**wildmatch (? and * wildcard matching)**](glob-and-path-matching/becheran-wildmatch.md) | A dependency-free ? and * wildcard matcher, 2.5-4.6x faster than glob at matching a string; its 20-50x lead over regex comes from benchmarking regex with its perf features off. | C | 🟡 Holds up in part |
| [**Picomatch Mortis (Rust port of picomatch)**](glob-and-path-matching/lubuseb-picomatch-mortis.md) | Rust port of picomatch's glob matcher that passes all 1,977 upstream tests but matches about 18x slower than picomatch on Node. | A | ❌ Doesn't hold up |

## [String similarity and fuzzy matching](string-similarity/README.md)

**The default:** strsim.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**frizbee (SIMD fuzzy matcher with typo tolerance)**](string-similarity/saghen-frizbee.md) | SIMD Smith-Waterman fuzzy matcher, about 4x faster than nucleo on Chromium paths and 17x to 46x on Arabic and Korean text in its author's benchmarks, with optional typo tolerance. | A | ✅ Holds up |
| [**rapid-fuzzy (Rust fuzzy search on the nucleo matcher plus string metrics for Node.js and WebAssembly, against fuse.js, fuzzysort and uFuzzy)**](string-similarity/derodero24-rapid-fuzzy.md) | Fuzzy search and string metrics for JavaScript from a Rust core: about 180x fuse.js and 1.6x fuzzysort on 10,000 items, but slower than fuzzysort on small lists. | A | ✅ Holds up |
| [**nucleo (fzf-style fuzzy matcher)**](string-similarity/helix-editor-nucleo.md) | fzf-scoring fuzzy matcher from the Helix editor, measured 3x to 9x faster than skim's fuzzy-matcher in its own and an independent benchmark. | B | ✅ Holds up |
| [**fuzzrank-wasm (fuzzy command-palette search, Rust fuzzrank crate compiled to 47 KB of WebAssembly)**](string-similarity/ashiemugwa1997-portfolio-fuzzrank-wasm.md) | A 47 KB WebAssembly fuzzy matcher for command palettes that its own script times at 94x faster than Fuse.js over 16,000 paths. | C | ✅ Holds up |
| [**eddie (edit distance and Jaro metrics)**](string-similarity/thaumant-eddie.md) | Edit-distance crate that beat strsim 0.9 by 1.2x to 12x in 2019; strsim has since rewritten its slowest metric and eddie has not been touched since 2020. | C | 🟡 Holds up in part |
| [**hamming_rs (AVX2 bitwise Hamming distance and popcount)**](string-similarity/jewave-hamming-rs.md) | Bitwise Hamming distance and popcount over byte slices with an AVX2 Harley-Seal path, about 3x faster than the hamming crate on large buffers. | C | 🟡 Holds up in part |
| [**jaro_winkler**](string-similarity/joshuaclayton-jaro-winkler.md) | Byte-based Jaro-Winkler that measured 2.3x to 5.7x faster than strsim 0.10 in 2022; it returns different scores from strsim 0.11 and the table predates both crates' rewrites. | C | 🟡 Holds up in part |
| [**norm (fzf v1/v2 ports)**](string-similarity/nomad-norm.md) | Rust ports of fzf's v1 and v2 matching algorithms; 3.9x to 9.3x faster than fuzzy-matcher in its author's benchmark, but level with nucleo on a real completion list. | C | 🟡 Holds up in part |
| [**symspell_rs (SymSpell spelling correction and bit-parallel OSA distance)**](string-similarity/wolfgarbe-symspell-rs.md) | Rust SymSpell from its original author; its bounded bit-parallel OSA distance is about 11x faster than strsim's osa_distance on misspelled words, though not like for like. | C | 🟡 Holds up in part |
| [**rapidfuzz (bit-parallel string distances)**](string-similarity/rapidfuzz-rapidfuzz-rs.md) | Rust port of the RapidFuzz C++ string-metric library; its charts show Levenshtein, OSA and Jaro 5x to 16x faster than strsim 0.10 on 126-character strings. | D | 🟡 Holds up in part |
| [**generic_levenshtein**](string-similarity/crates-io-crates-generic-levenshtein.md) | Generic Levenshtein over any slice; its own benchmark shows strsim and eddie faster except on identical inputs, and on &str it measures bytes, not characters. | C | ❌ Doesn't hold up |

## [Ropes and text buffers](ropes/README.md)

**The default:** ropey, or String for small text.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jumprope (skip-list rope)**](ropes/josephg-jumprope-rs.md) | Skip-list rope with gap-buffer nodes that replayed real editing traces 2.8x to 3.9x faster than ropey, in its author's run and in an independent one. | B | ✅ Holds up |
| [**crop (B-tree rope)**](ropes/noib3-crop.md) | B-tree rope with gap-buffer leaves and O(1) clones that replayed real editing traces 3.0x to 3.8x faster than Ropey in its author's benchmark. | C | ✅ Holds up |

## [Diffing](diffing/README.md)

**The default:** The similar crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**imara-diff (Myers and Histogram line diff)**](diffing/pascalkuthe-imara-diff.md) | Line diff library with git's Histogram and a heuristic Myers that diffed 2.8x to 4.7x faster than similar in an independent run; its own 30x claim has no data. | B | 🟡 Holds up in part |
| [**diff-match-patch-rs**](diffing/anubhabb-diff-match-patch-rs.md) | Rust port of Google's diff-match-patch; patch_apply is 17x to 23x faster than other Rust ports, but diffing is roughly level with them and behind go-diff. | C | 🟡 Holds up in part |
| [**rapid-diff (jsdiff's line diff ported to Rust, native addon and WebAssembly, against jsdiff)**](diffing/imnitish-dev-rapid-diff.md) | Rust port of jsdiff's line diff and patch functions with identical output; 3-10x faster natively in Node, but its WebAssembly build is only 1.4-2x faster than jsdiff 10. | C | 🟡 Holds up in part |

## [CRDTs for collaborative text](crdts/README.md)

**The default:** automerge or yrs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**y-octo (Yjs-compatible CRDT)**](crdts/toeverything-y-octo.md) | Thread-safe Rust CRDT binary-compatible with Yjs, up to 75x faster than yrs on trace replay and ahead of it on every measured workload. | A | ✅ Holds up |
| [**diamond-types (Eg-walker text CRDT)**](crdts/josephg-diamond-types.md) | Plain-text CRDT built on Eg-walker; replayed a real editing trace 2.6x faster than Automerge 2 and 19x faster than yrs through WASM, far from its 5000x headline. | B | 🟡 Holds up in part |
| [**Loro (CRDT library)**](crdts/loro-dev-loro.md) | CRDT library for text, lists, maps and trees that replayed a real editing trace 9.3x faster than yrs and 1.25x faster than Automerge 2 through WASM, but lost some tests. | B | 🟡 Holds up in part |
| [**crdt-richtext (Peritext + Fugue rich-text CRDT)**](crdts/loro-dev-crdt-richtext.md) | Experimental Rust rich-text CRDT (Peritext on Fugue) that applied a real editing trace 4.7x faster than automerge-wasm and 133x faster than ywasm in 2023; superseded by Loro. | C | 🟡 Holds up in part |

## [Full-text search](full-text-search/README.md)

**The default:** Apache Lucene, usually through Elasticsearch, OpenSearch or Solr.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**BMP (Block-Max Pruning for learned sparse retrieval)**](full-text-search/pisa-engine-bmp.md) | Block-max pruning query engine for learned sparse retrieval (SPLADE, uniCOIL); 1.9-58.5x faster than PISA's MaxScore/BMW and other exact methods in the SIGIR 2024 paper. | A | ✅ Holds up |
| [**infino (BM25 search over Parquet)**](full-text-search/infino-ai-infino.md) | Rust search library storing BM25 and vector indexes inside Parquet files; 1.9x to 2.4x faster than Lucene 10.6 on top-k in its own run of the search-benchmark-game. | A | ✅ Holds up |
| [**rank-bm25-rs (bit-identical Rust replacement for rank_bm25, PyPI: rank-bm25-rs)**](full-text-search/syntaxspirits-rank-bm25-rs.md) | A drop-in Rust rank_bm25 with bit-identical scores, 635-952x faster per query through an inverted index and 4-6x faster indexing. | A | ✅ Holds up |
| [**rapidbm25 (Rust drop-in replacement for rank_bm25)**](full-text-search/maverick0351a-rapidbm25.md) | A Rust implementation of rank_bm25's BM25Okapi, BM25L and BM25Plus classes with identical scores, scoring queries over a 16,000-chunk corpus about 1,470x faster than rank_bm25. | A | ✅ Holds up |
| [**LiteSearch (WebAssembly full-text search, against MiniSearch)**](full-text-search/otabekoff-litesearch.md) | Rust/WebAssembly port of MiniSearch with the same API and index format; 1.5x-5.5x faster on MiniSearch's own benchmarks, with a 3.3x-3.7x smaller index and a bigger bundle. | C | ✅ Holds up |
| [**SeekStorm (lexical search library and server)**](full-text-search/seekstorm-seekstorm.md) | Rust lexical and vector search engine that shards each index per core; 7-9x lower latency than single-threaded Lucene and tantivy in its own benchmark, much less per core. | A | 🟡 Holds up in part |
| [**Quickwit (log search engine on object storage)**](full-text-search/quickwit-oss-quickwit.md) | Log search engine on tantivy that searches straight from object storage; far faster than Loki on keyword search in its own test, level with Elasticsearch on ClickBench. | B | 🟡 Holds up in part |
| [**ParadeDB pg_search (BM25 full-text search extension for PostgreSQL)**](full-text-search/paradedb-paradedb.md) | Tantivy-based BM25 index inside Postgres; Neon measured 1.4x to 1,100x (median ~17x) faster queries than tuned GIN full-text search on 10M rows. | C | 🟡 Holds up in part |
| [**RISE (Rust inverted index library)**](full-text-search/angelosav-rise-rs.md) | Rust inverted-index library (PEF, BIC, block-max WAND/MaxScore); up to 2x faster than PISA on block-max MaxScore, but the C++ ds2i stays 10-20% faster on ranked OR, WAND and MaxScore. | C | 🟡 Holds up in part |
| [**simdphrase (AVX-512 phrase search, against Meilisearch)**](full-text-search/gab-menezes-simdphrase.md) | AVX-512 phrase-search index answering many phrase queries in microseconds; its '1600x faster than Meilisearch' discounts Meilisearch's time and compares different result sets. | C | 🟡 Holds up in part |
| [**PySubstringSearch (suffix-array substring search for Python, in Rust)**](full-text-search/intsights-pysubstringsearch.md) | A suffix-array substring index for Python whose 95-4100x over ripgrep compares indexed lookups with full scans, without the index build cost. | D | 🟡 Holds up in part |
| [**tantivy (full-text search library)**](full-text-search/quickwit-oss-tantivy.md) | Lucene-style full-text search library in Rust; its README claims 2x faster than Lucene, but the current runs of its own benchmark have Lucene 10 ahead on top-k. | A | ❌ Doesn't hold up |

## [Language detection, tokenization, spelling and hyphenation](nlp-text/README.md)

**The default:** CLD2 for language detection, MeCab or KyTea for Japanese, Python jieba for Chinese, Hunspell for spelling, the hyphenation crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**chunkr (text chunking for RAG, against LangChain text splitters)**](nlp-text/d1pankarmedhi-chunkr.md) | Rust text chunker with Python bindings: 3x LangChain's recursive splitter and 13x Rust text-splitter on one core, but slower on BPE token chunks. | A | ✅ Holds up |
| [**fasttext-new (pure-Rust drop-in replacement for the fasttext Python package)**](nlp-text/dat-cool-repo-fasttext-new.md) | A maintained, pure-Rust replacement for the archived fasttext package with bit-identical predictions, 1.2x faster on one thread and up to ~4x with batch threads. | A | ✅ Holds up |
| [**konan (Rust text chunkers for RAG with a Python API)**](nlp-text/4thel00z-konan.md) | Rust RAG chunkers for Python, about 13x faster than langchain-text-splitters for recursive splitting on one thread and about 3x for token chunking per core. | A | ✅ Holds up |
| [**langdetect-rs (bit-identical Rust port of Python's langdetect)**](nlp-text/syntaxspirits-langdetect-rs.md) | A Rust port of langdetect that reproduces its random walk bit for bit, about 40-52x faster per text and around 300x with the multi-core batch API. | A | ✅ Holds up |
| [**py3langid_rs (language identification, Rust port of py3langid)**](nlp-text/med1844-py3langid-rs.md) | Pure-Rust port of py3langid that classifies text 21-34x faster than the Python package with the same model. | A | ✅ Holds up |
| [**ruMorph (Russian morphological analyzer in Rust for Python)**](nlp-text/sergeyshk-rumorph.md) | Rust Russian morphology analyzer for Python, 6-8x faster than pymorphy3[fast] at parsing and lemmatization and more accurate on UD test sets. | A | ✅ Holds up |
| [**uccharan (Rust text-to-phoneme front end replacing espeak-ng's, PyPI: uccharan)**](nlp-text/cb-sigma-uccharan.md) | A Rust replacement for espeak-ng's text-to-phoneme step, about 5x faster on English with phoneme error rates near 1%. | A | ✅ Holds up |
| [**Vaporetto (pointwise Japanese tokenizer)**](nlp-text/daac-tools-vaporetto.md) | Rust reimplementation of KyTea's pointwise Japanese tokenizer: 5.7x faster than KyTea with the same model and 6.8x faster than MeCab with UniDic in its authors' paper. | A | ✅ Holds up |
| [**jieba-rs (Chinese word segmentation)**](nlp-text/messense-jieba-rs.md) | Rust port of the jieba Chinese segmenter: about 10x Python jieba through its Python binding in 2020, ahead of cppjieba in 2019, and 2.4x faster again since. | B | ✅ Holds up |
| [**Vibrato (MeCab-compatible Japanese tokenizer)**](nlp-text/daac-tools-vibrato.md) | A Rust reimplementation of the MeCab Japanese tokenizer that runs about 2x faster than MeCab on the same IPADIC or UniDic dictionary in its authors' benchmark. | B | ✅ Holds up |
| [**Whichlang (16-language detector)**](nlp-text/quickwit-oss-whichlang.md) | Quickwit's tiny logistic-regression language detector: about 5x CLD2 and 8x to 10x Whatlang in throughput, for 16 languages only. | B | ✅ Holds up |
| [**@node-rs/jieba (Chinese word segmentation for Node.js, against nodejieba)**](nlp-text/napi-rs-node-rs-jieba.md) | Node.js binding of jieba-rs that cut and tagged Chinese text about 2x faster than the C++ nodejieba binding in a September 2026 run. | C | ✅ Holds up |
| [**chamkho (wordcut Thai word segmentation)**](nlp-text/codeberg-org-mekong-lang-chamkho.md) | Dictionary-based Thai, Lao, Khmer and Myanmar word segmenter in Rust; 7-10x faster than PyThaiNLP's newmm and about 2x faster than the nlpo3 Rust port in its own 2021 runs. | C | ✅ Holds up |
| [**hypher (Typst's hyphenation)**](nlp-text/typst-hypher.md) | Typst's hyphenator with patterns compiled into finite automata: about 2x faster per word than the hyphenation crate on an M1, with no pattern-loading step. | C | ✅ Holds up |
| [**rustrict (profanity filter)**](nlp-text/finnbear-rustrict.md) | Evasion-resistant profanity filter; on 100,000 texts it ran in 6s vs 13s for censor and 29s for stfu, with the best recall of the three. | C | ✅ Holds up |
| [**Spellbook (Hunspell-compatible spellchecker)**](nlp-text/helix-editor-spellbook.md) | Rust rewrite of Nuspell that reads Hunspell dictionaries; checks words 1.5x to 15.6x faster than Hunspell in its author's en_US benchmark. | C | ✅ Holds up |
| [**textstat-rs (Rust readability metrics, drop-in for Python's textstat)**](nlp-text/czboop-textstat-rs.md) | textstat's readability formulas in Rust with embedded word lists, typically 3-7x faster on large texts and 10x faster to first result. | C | ✅ Holds up |
| [**upodesh (Bangla word suggestions, against OpenBangla's regex search)**](nlp-text/openbangla-upodesh.md) | FST-based Bangla word suggester, 21-58x faster than the regex search OpenBangla Keyboard used before. | C | ✅ Holds up |
| [**bun_nltk (NLTK port for Bun/Node.js with a Rust native and WASM core)**](nlp-text/seyamalam-bun-nltk.md) | A Rust/WASM-backed NLTK port for Bun and Node.js that streams bounded-vocabulary frequency counts about 10x faster than Python NLTK, but predicts with decision trees about 20x slower. | A | 🟡 Holds up in part |
| [**@napi-rs/pinyin (Chinese-to-pinyin for Node.js, against pinyin and pinyin-pro)**](nlp-text/brooooooklyn-pinyin.md) | Rust Chinese-to-pinyin converter for Node.js that wins by 2x on long text and 100x with segmentation, but lost to the pure-JavaScript pinyin package on a short phrase without segmentation. | B | 🟡 Holds up in part |
| [**ZSpell (affix-expanding Hunspell-format spellchecker)**](nlp-text/pluots-zspell.md) | Spellchecker that expands Hunspell affixes into hash sets at load: 4x to 27x faster checks than Hunspell on en_US, at 25x the memory and no compound support. | B | 🟡 Holds up in part |
| [**bleuscore (BLEU score calculator)**](nlp-text/shenxiangzhuang-bleuscore.md) | Rust BLEU scorer with Python and WASM bindings: 137-142x faster than sacrebleu and HF evaluate on 1M pairs, using all cores. | C | 🟡 Holds up in part |
| [**chunk (formerly memchunk; delimiter-based text chunking)**](nlp-text/chonkie-inc-chunk.md) | Size-targeted text chunker that cuts at the last delimiter before each target; fast because it skips most bytes, so its "1 TB/s" is not real throughput. | C | 🟡 Holds up in part |
| [**creature_feature (n-gram featurization, against unnamed n-gram crates)**](nlp-text/lambda-logan-creature-feature.md) | Composable n-gram featurizers generic over output type; its 4-60x is mostly borrowed or stack outputs vs others' heap Vecs. | C | 🟡 Holds up in part |
| [**fast2s (Traditional to Simplified Chinese conversion)**](nlp-text/tyrchen-fast2s.md) | Character-table Traditional-to-Simplified converter, 32x faster than OpenCC on its benchmark file but without OpenCC's phrase-level conversion. | C | 🟡 Holds up in part |
| [**ferrous-opencc (Simplified/Traditional Chinese conversion, against OpenCC C++)**](nlp-text/apoint123-ferrous-opencc.md) | Pure-Rust OpenCC with embedded FST dictionaries: about 34x faster to initialise, but its 3-6x conversion lead was against an OpenCC release that has since become faster than it. | C | 🟡 Holds up in part |
| [**folia (FoLiA linguistic annotation XML library)**](nlp-text/proycon-folia-rust.md) | Rust FoLiA XML library reporting 4x to 7x faster parsing, querying and serialising than the C++ libfolia, partly because it validates much less. | C | 🟡 Holds up in part |
| [**instant-segment (English word segmentation)**](nlp-text/instantdomain-instant-segment.md) | A Rust port of Python's wordsegment that its authors measured at 95x (by their own figures, 125x) faster on one short string in 2021; the README's ~500x is unpublished. | C | 🟡 Holds up in part |
| [**Lingua (accuracy-focused language detection)**](nlp-text/pemistahl-lingua-rs.md) | Language detector built for accuracy on short text; its own benchmarks put it 21x to 131x slower than CLD2 single-threaded, and faster only than pure-Python detectors. | C | 🟡 Holds up in part |
| [**nlprule (LanguageTool rules in Rust)**](nlp-text/bminixhofer-nlprule.md) | Rust re-implementation of LanguageTool's rule engine; claimed 1.7-2.8x faster than LanguageTool 5.2 while running only 85-90% of its grammar rules, and unmaintained since 2022. | C | 🟡 Holds up in part |
| [**papagan (Rust language detector for 10 languages with Node.js and Python bindings)**](nlp-text/suleymanozkeskin-papagan.md) | Rust language detector for 10 languages, 1.5-211x faster per token than Python detectors that cover far more languages, with no JavaScript baseline for its npm package. | C | 🟡 Holds up in part |
| [**punkt (Punkt sentence tokenizer)**](nlp-text/ferristseng-rust-punkt.md) | Rust port of NLTK's Punkt sentence tokenizer, 8-10x faster than NLTK in 2015, but nightly-only and unmaintained since 2019. | C | 🟡 Holds up in part |
| [**Rustfst (weighted finite-state transducers)**](nlp-text/garvys-org-rustfst.md) | A Rust port of OpenFst whose 2019 benchmarks beat OpenFst on every linear FST operation measured, by about 2x to 10x on the algorithm and 1.2x to 1.7x end to end. | C | 🟡 Holds up in part |
| [**seams (sentence splitting for narrative text, against nupunkt)**](nlp-text/knowseams-knowseams.md) | Dialog-aware sentence splitter whose 59x over nupunkt is 32 threads against one; single-threaded it is 4x faster on an i9 and slower on an M1. | C | 🟡 Holds up in part |
| [**syllarust (English syllable counter)**](nlp-text/cyalen-syllarust.md) | CMU-dictionary syllable counter with Python bindings: 200x the Python regex estimator by lookup, 2-3x on the same heuristic. | C | 🟡 Holds up in part |
| [**uroman-rs (universal romanizer, against uroman.py)**](nlp-text/stellanomia-uroman-rs.md) | Rust reimplementation of the uroman romanizer whose 188x over Python is start-up time on a 32-line file; no throughput figure is published. | C | 🟡 Holds up in part |
| [**wordninja-rs (English word splitting)**](nlp-text/chengyuhui-wordninja-rs.md) | Rust port of Python's wordninja; the 7.3x figure is one-string process start-up, not splitting throughput. | C | 🟡 Holds up in part |
| [**Harper (English grammar checker)**](nlp-text/automattic-harper.md) | Offline English grammar checker in Rust; its own table claims 10 ms per suggestion against LanguageTool's 650 ms, with no stated method or workload. | D | 🟡 Holds up in part |
| [**nauti (parallel Rust profanity filter for Node.js, against bad-words-plus)**](nlp-text/adamsoutar-nauti.md) | A 2020 Neon profanity filter whose 407x over bad-words-plus is one parallel-vs-serial leaderboard anecdote with no code. | D | 🟡 Holds up in part |
| [**pii-veil (PII and secrets redaction for LLM prompts)**](nlp-text/glastor-core-pii-veil.md) | Rust PII and secrets redactor for LLM prompts; 166 µs per 1 KB prompt measured, but its 212x lead over Presidio rests on an estimated 35 ms. | D | 🟡 Holds up in part |
| [**Whatlang (trigram language detection)**](nlp-text/greyblake-whatlang-rs.md) | Pure-Rust trigram language detector billed as performance-focused; the only published comparisons have it slower than CLD2 and far slower than Whichlang. | B | ❌ Doesn't hold up |
| [**Krira Chunker (Rust streaming text chunker for RAG, PyPI: krira-augment)**](nlp-text/krira-labs-krira-chunker.md) | A Rust streaming chunker for RAG whose '40x faster than LangChain' compares its own run with an unmeasured LangChain estimate. | D | ❌ Doesn't hold up |

## [Syntax highlighting](syntax-highlighting/README.md)

**The default:** Pygments, TextMate grammars in the editor, or tree-sitter highlight.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**limn (lexical syntax highlighter, against syntect)**](syntax-highlighting/ekesti-limn.md) | Lexical syntax highlighter with runtimes for Rust, Go, JS and Zig; its Rust side made HTML 66x-189x faster than syntect on small files, with less precise highlighting. | A | ✅ Holds up |
| [**rill-highlight (Shiki-compatible TextMate highlighter in Rust and WebAssembly, against Shiki)**](syntax-highlighting/2018kguo-rill-highlight.md) | Shiki's TextMate tokenizer reimplemented in Rust/WebAssembly with byte-identical output, about 4.6x to 5.5x faster than Shiki's JavaScript engine in Node. | C | ✅ Holds up |
| [**Rsgments (Rust state-machine engine for Pygments lexers)**](syntax-highlighting/memeviber-rsgments.md) | Compiles Pygments RegexLexer rules into native Rust state machines, producing the same token stream about 12x faster for the Python lexer. | C | ✅ Holds up |
| [**syntect (Sublime Text syntax highlighting)**](syntax-highlighting/trishume-syntect.md) | Library that highlights code with Sublime Text grammars; in 2017 hand timings it was about 3x faster than VS Code's highlighter but about 6x slower than Sublime Text itself. | B | 🟡 Holds up in part |

## [Text wrapping](text-wrapping/README.md)

**The default:** textwrap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@rust-js-replacements/wrap-ansi (Rust drop-in for chalk/wrap-ansi via napi-rs and wasm)**](text-wrapping/teddydarkvador-rust-js-replacements-wrap-ansi.md) | A same-output Rust wrap-ansi that is 1.6-3.8x faster on ASCII and coloured CLI text and 7-16x on emoji and CJK. | A | ✅ Holds up |
| [**bwrap (allocation-free greedy text wrapping)**](text-wrapping/micl2e2-bwrap.md) | A no_std greedy text wrapper whose README chart beats textwrap by a wide margin on multi-megabyte single paragraphs, against textwrap's slower optimal-fit default. | D | 🟡 Holds up in part |
