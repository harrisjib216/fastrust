# Rust-powered Ruby gems

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Ruby's own core and standard-library methods (Pathname, File) or the common C-extension gem for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Inkmark (pulldown-cmark Markdown renderer for Ruby)**](yaroslav-inkmark.md) | A CommonMark/GFM Markdown gem for Ruby on pulldown-cmark; matches or beats redcarpet (up to 1.29x) and is 3-9x faster than commonmarker and markly in its own feature-parity benchmark. | A | ✅ Holds up |
| [**nosj (json-gem-compatible JSON parser and generator for Ruby)**](yaroslav-nosj-ruby.md) | A SIMD JSON parser/generator for Ruby that mirrors the json gem's API; 1.0-1.8x faster than the bundled json gem, more against Oj/Yajl, and up to 14x on Rails encoding. | A | ✅ Holds up |
| [**ziperu (rubyzip-compatible zip library for Ruby on the zip crate)**](caplanmaor-ziperu.md) | A drop-in rubyzip replacement with a Rust core; 2.5-7.8x faster than rubyzip 3.7 on Linux for reading, inflating, deflating and appending, and up to 16.8x on Windows. | A | ✅ Holds up |
| [**OSV (CSV reader for Ruby on the csv crate)**](njaremko-osv.md) | A read-only CSV parser for Ruby on BurntSushi's csv crate; about 8-9x faster than Ruby's CSV for array rows and about 4.7x for hash rows on a 1M-record file. | C | ✅ Holds up |
| [**oxcel (Excel reader and writer for Ruby on calamine and rust_xlsxwriter)**](ken3ypa-oxcel.md) | A Rust-backed Excel gem for Ruby replacing caxlsx and roo; 15.8x faster writes and 35.9x faster streaming reads on 100,000 rows with about a sixth of the memory. | C | ✅ Holds up |
| [**Selma (lol_html HTML sanitizer and rewriter for Ruby)**](gjtorikian-selma.md) | An HTML sanitizer and CSS-selector rewriter for Ruby on Cloudflare's streaming lol_html; 8-28x faster than the sanitize gem and 3.8-6.9x faster than Nokogiri rewrites. | C | ✅ Holds up |
| [**Commonmarker (comrak Markdown renderer for Ruby)**](gjtorikian-commonmarker.md) | Ruby's most-downloaded Markdown gem, wrapping Rust's comrak; 5-38x faster than pure-Ruby kramdown, but slower than the C gems redcarpet and markly in an independent run. | B | 🟡 Holds up in part |
| [**blake3-rb (Digest::Blake3 for Ruby on the blake3 crate)**](shopify-blake3-ruby.md) | Shopify's Digest-compatible BLAKE3 for Ruby; hashes about 9x faster than Digest::SHA1/MD5 and 26x faster than Digest::SHA256, but that compares different algorithms. | C | 🟡 Holds up in part |
| [**FasterPath (Rust Pathname methods for Ruby)**](danielpclark-faster-path.md) | A Ruby gem reimplementing hot Pathname and File path methods in Rust; single methods run about 1.4x to 22x faster than CRuby's, but app-level gains depend on how much you still use Pathname. | C | 🟡 Holds up in part |
| [**Troml (TOML parsing for Ruby on the toml crate)**](pawandubey-troml.md) | An alpha Ruby TOML parser on the toml crate whose '30 thousand times faster' claim comes from a benchmark-ips block that ignores its iteration count. | C | ❌ Doesn't hold up |
