# Locales and internationalization

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** ICU4C (the C/C++ ICU library), or ICU4X icu_locale in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**unic-langid (Unicode language identifier parsing)**](zbraniecki-unic-locale.md) | Rust parser for Unicode language identifiers; its README's ~50x over ICU4C's Locale comes from one cold C++ timing against a Criterion mean in a 2019 gist. | C | 🟡 Holds up in part |
