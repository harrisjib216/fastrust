# YAML and TOML

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** serde_yaml (deprecated) and the toml crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**toml 0.9: new toml_parser-based parser**](toml-rs-toml.md) | toml 0.9 rewrote the default TOML crate's parser; its maintainer measured a large Cargo.toml parsing 1.7x faster than the toml_edit path toml 0.8 used. | C | ✅ Holds up |
| [**serde-saphyr (serde YAML deserializer)**](bourumir-wyngs-serde-saphyr.md) | Pure-Rust serde YAML deserializer, 1.4x-1.5x faster than the deprecated serde_yaml on one generated document in its author's benchmark. | A | 🟡 Holds up in part |
