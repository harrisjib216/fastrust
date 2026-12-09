# String and byte search

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** str::find, contains and split.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**newline_normalizer (CRLF/LF normalization, against newline-converter and regex)**](digitalcortex-newline-normalizer.md) | Converts text to LF or CRLF line endings 2.5-7.6x faster than newline-converter and 3x faster than a regex, returning the input borrowed when nothing changes. | A | ✅ Holds up |
| [**std str::contains SSE2 fast path for short needles (Rust 1.67)**](std-str-contains-sse2.md) | Rust 1.67 made str::contains with short needles 6x to 9x faster in long-haystack benchmarks on x86_64 by replacing Two-Way with an SSE2 scan. | B | ✅ Holds up |
| [**@stll/aho-corasick (BurntSushi's aho-corasick for Node.js and Bun, against pure-JS Aho-Corasick packages)**](stella-aho-corasick.md) | Node-API bindings to the aho-corasick crate behind ripgrep, 13x to 30x faster than the best pure-JavaScript Aho-Corasick packages. | C | ✅ Holds up |
| [**@stll/fuzzy-search (Myers bit-parallel approximate substring search for Node.js and Bun)**](stella-fuzzy-search.md) | Approximate substring search (within k edits, with offsets) for Node.js and Bun on a Rust Myers bit-vector engine, 16x to 34x faster than fastest-levenshtein over a sliding window. | C | ✅ Holds up |
| [**cow-utils (allocation-avoiding str::replace and case conversion)**](rreverser-cow-utils-rs.md) | Cow-returning versions of str::replace and the case conversions; in its 2020 benchmark a replace that matched nothing took 54 ns instead of 99 ns. | C | ✅ Holds up |
| [**daachorse (double-array Aho-Corasick)**](daac-tools-daachorse.md) | Double-array Aho-Corasick that searched 1.1x to 4.3x faster than the aho-corasick crate in its authors' benchmarks, with far less memory than aho-corasick's DFA. | C | ✅ Holds up |
| [**memchr (memchr::memmem substring search)**](burntsushi-memchr.md) | SIMD substring search for &[u8] that runs about 5x to 6x faster than std's str::find across 53 benchmarks. | C | ✅ Holds up |
| [**memx (memchr/memmem and friends)**](aki-akaguma-memx.md) | Pure-Rust memchr/memmem/memcmp family with SSE2/AVX2; 10x faster than str::find on many short haystacks, but measured against memchr 2.5 in 2023. | A | 🟡 Holds up in part |
| [**naive_opt (memchr-accelerated naive substring search)**](aki-akaguma-naive-opt.md) | Naive substring search that jumps between candidate bytes with memchr; 7.5x faster than str::find on its own synthetic short-line benchmark from a 2007 CPU and rustc 1.66. | A | 🟡 Holds up in part |
| [**StringZilla (Rust bindings, substring search)**](ashvardanian-stringzilla.md) | SIMD string library in C with Rust bindings; reverse search is 3.5x-4.9x faster than memchr, but forward search beats memmem only on AVX-512 x86. | A | 🟡 Holds up in part |
| [**jetscii (SSE4.2 byte-set and substring search)**](shepmaster-jetscii.md) | SSE4.2 search for sets of up to 16 bytes and for substrings; beats std's substring search by about 1.7x, but memchr::memmem is about 2.7x faster still. | B | 🟡 Holds up in part |
| [**sliceslice (SIMD single-substring search)**](cloudflare-sliceslice-rs.md) | SIMD yes/no substring search; about 3.8x faster than current std across rebar's benchmarks, but memchr::memmem is as fast or faster and also returns offsets. | B | 🟡 Holds up in part |
| [**bset (const byte and ASCII sets)**](grego-bset.md) | Const-constructible byte and ASCII sets packed as bitmasks; the stacked byte-set variant beat std's is_ascii_* by 1.7-2.5x in a 2021 run, while the plain ASCII set was slower than std for letters. | C | 🟡 Holds up in part |
| [**bstr (byte strings with reusable Finder and line iteration)**](burntsushi-bstr.md) | Byte-string extension traits for &[u8]; a line-by-line grep ran 2.8x faster than String plus str::contains, measured before Rust 1.67. | C | 🟡 Holds up in part |
| [**bytecount (byte and UTF-8 char counting)**](llogiq-bytecount.md) | Counts a byte or UTF-8 chars in a slice; 5x to 8x faster than a naive count on 2016 rustc, but memchr's count beat it on x86_64 in 2026. | C | 🟡 Holds up in part |
| [**fast_whitespace_collapse (collapse runs of spaces/tabs)**](digitalcortex-fast-whitespace-collapse.md) | SIMD whitespace collapser that is 29x faster than a regex but only about 10% faster than a plain byte loop. | C | 🟡 Holds up in part |
| [**fastcmp (byte slice equality)**](saschagrunert-fastcmp.md) | A Compare trait whose feq replaces == on byte slices with a build-script-generated, length-specialised word compare; claims 2.5x over std at 256 bytes in one 2017 microbenchmark. | C | 🟡 Holds up in part |
| [**std str::find(char) and [u8]::contains via memchr (Rust 1.24)**](std-str-find-char-memchr.md) | Since Rust 1.24, str::find(char) and [u8]::contains scan with core's word-at-a-time memchr; claimed 10x and 3x faster, with no benchmark published. | C | 🟡 Holds up in part |
| [**suffix (suffix tables)**](burntsushi-suffix.md) | Suffix array for many substring queries over one fixed text in logarithmic time; its 478x lead over str::contains is a 2016 number, before std's scan gained memchr and SIMD paths. | C | 🟡 Holds up in part |
| [**flashtext2 (keyword extraction and replacement, Python package)**](shner-elmo-flashtext2.md) | A Rust rewrite of the flashtext keyword extractor; claims 2.5-3x faster extraction and about 10x faster replacement, with numbers only in charts. | D | 🟡 Holds up in part |
