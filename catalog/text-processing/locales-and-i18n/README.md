# Locales and internationalization

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** ICU4C (the C/C++ ICU library), or ICU4X icu_locale in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Ferrocat (Gettext PO and ICU catalog toolkit in Rust, with Node.js bindings)**](sebastian-software-ferrocat.md) | A Rust Gettext/ICU catalog library that parses PO files about 8x faster than pofile-ts and 500x faster than npm pofile, and updates catalogs about 85x faster than GNU msgmerge. | A | ✅ Holds up |
| [**lingui-swc (native Lingui macro transformer and message extractor in Rust via napi-rs)**](timofei-iatsenko-lingui-rust-tools.md) | A native Lingui macro transformer that processes 1,000 files 29x faster than Babel and 2.7x faster than Lingui's SWC wasm plugin, by doing only the macro step. | C | ✅ Holds up |
| [**text-transliterate (Unicode to ASCII transliteration)**](davidbm-text-transliterate-rust.md) | Locale-aware Unicode-to-ASCII transliterator with 1.4-2.5x the throughput of the next fastest crate on Latin, Cyrillic, Han and kana text, but up to 6x slower on Thai. | A | 🟡 Holds up in part |
| [**feruca**](theodore-s-beers-feruca.md) | Unicode Collation Algorithm in pure Rust, around 1.5x to 2x faster than the ICU4X collator by its author, with far fewer tailorings. | C | 🟡 Holds up in part |
| [**unic-langid (Unicode language identifier parsing)**](zbraniecki-unic-locale.md) | Rust parser for Unicode language identifiers; its README's ~50x over ICU4C's Locale comes from one cold C++ timing against a Criterion mean in a 2019 gist. | C | 🟡 Holds up in part |
