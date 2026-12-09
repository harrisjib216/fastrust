# Locales and internationalization

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** ICU4C (the C/C++ ICU library), or ICU4X icu_locale in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**feruca**](theodore-s-beers-feruca.md) | Unicode Collation Algorithm in pure Rust, around 1.5x to 2x faster than the ICU4X collator by its author, with far fewer tailorings. | C | 🟡 Holds up in part |
| [**unic-langid (Unicode language identifier parsing)**](zbraniecki-unic-locale.md) | Rust parser for Unicode language identifiers; its README's ~50x over ICU4C's Locale comes from one cold C++ timing against a Criterion mean in a 2019 gist. | C | 🟡 Holds up in part |
