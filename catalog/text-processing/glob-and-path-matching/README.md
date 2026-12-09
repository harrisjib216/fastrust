# Glob and path matching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** globset (or the glob crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-ignore-rs (Rust/napi-rs reimplementation of the fast-ignore gitignore matcher)**](drunktrader-fast-ignore-rs.md) | fast-ignore's gitignore matcher in Rust: up to 4.5x faster with many patterns or long paths, but slower than the JavaScript original on small rule sets unless you batch. | A | ✅ Holds up |
| [**Globlin (Rust napi-rs drop-in replacement for the glob v13 npm package)**](capsoftware-globlin.md) | A glob v13 drop-in in Rust that is 2-3x faster than glob but no faster than the pure-JS fast-glob on recursive patterns. | C | ✅ Holds up |
| [**rs-minimatch (regex-free Rust glob matcher with minimatch's API, via napi-rs)**](dilukangelosl-rs-minimatch.md) | A Rust glob matcher with minimatch's API and no regex compilation: 2.6x faster matching and 3.4x faster compiling than minimatch, on one directional run. | C | ✅ Holds up |
| [**zlob (SIMD glob and file walker, Zig with Rust bindings)**](dmtrkovalenko-zlob.md) | Zig glob and file-walking library with a Rust crate; 2.0x to 3.4x faster than the glob crate on a Linux kernel tree and 3.3x faster than walkdir for a plain walk. | C | ✅ Holds up |
| [**glob-match**](devongovett-glob-match.md) | Allocation-free glob matcher that interprets the pattern in place; beats globset only when globset recompiles each pattern, and is 2-4x slower than a compiled globset matcher. | B | 🟡 Holds up in part |
| [**@rust-gear/glob (file globbing for Node.js, against fast-glob)**](rust-gear-project-rust-gear-glob.md) | Rust glob for Node.js (globset matching and a rayon-parallel directory walk) whose globSync ran 2.4x-2.9x faster than fast-glob's sync API and 1.3x-1.6x faster than its async API on a 50k-file tree. | C | 🟡 Holds up in part |
| [**fast-glob (glob matching without a compile step)**](oxc-project-fast-glob.md) | Glob matcher with no compile step, from the oxc project; hundreds of times faster than compiling a globset per call, but not faster than a globset matcher compiled once. | C | 🟡 Holds up in part |
| [**wildflower (wildcard * and ? matching)**](cassaundra-wildflower.md) | Small no_std wildcard matcher (* and ?) that matched in 7 to 104 ns against 416 to 494 ns for 2023 wildmatch and 832 to 2,222 ns for glob in its own benchmark. | C | 🟡 Holds up in part |
| [**wildmatch (? and * wildcard matching)**](becheran-wildmatch.md) | A dependency-free ? and * wildcard matcher, 2.5-4.6x faster than glob at matching a string; its 20-50x lead over regex comes from benchmarking regex with its perf features off. | C | 🟡 Holds up in part |
| [**Picomatch Mortis (Rust port of picomatch)**](lubuseb-picomatch-mortis.md) | Rust port of picomatch's glob matcher that passes all 1,977 upstream tests but matches about 18x slower than picomatch on Node. | A | ❌ Doesn't hold up |
