# YAML and TOML

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** serde_yaml (deprecated) and the toml crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ayaml (pure-Rust YAML 1.2.2 parser and Serde layer, against yaml-serde)**](git-zeropier-com-zeropier-ayaml.md) | Safe, pure-Rust YAML 1.2.2 library with Serde support that parses to a Value tree 4.2x faster than yaml-serde and streams events 2.9x faster than C libyaml. | A | ✅ Holds up |
| [**noyalib (YAML 1.2 with serde)**](sebastienrousseau-noyalib.md) | Pure-Rust YAML 1.2 library with serde and a lossless CST; parses 1.5x-2.8x faster than serde_yaml_ng and 2.5x-3.3x faster than serde-saphyr in its own runs. | A | ✅ Holds up |
| [**e-serde (one Python API for YAML, TOML, JSON, JSONC, INI and CSV with Rust codecs)**](edamlabs-e-serde.md) | A multi-format config library for Python whose Rust codecs decode YAML about 6x faster than PyYAML's C loader and INI about 11x faster than configparser. | C | ✅ Holds up |
| [**toml 0.9: new toml_parser-based parser**](toml-rs-toml.md) | toml 0.9 rewrote the default TOML crate's parser; its maintainer measured a large Cargo.toml parsing 1.7x faster than the toml_edit path toml 0.8 used. | C | ✅ Holds up |
| [**serde-saphyr (serde YAML deserializer)**](bourumir-wyngs-serde-saphyr.md) | Pure-Rust serde YAML deserializer, 1.4x-1.5x faster than the deprecated serde_yaml on one generated document in its author's benchmark. | A | 🟡 Holds up in part |
| [**rstoml (toml-rs exposed to Node.js via napi-rs, against @iarna/toml and other JS TOML parsers)**](rainy-me-rstoml.md) | A 2021 napi-rs wrapper of toml-rs that averaged 2.6x @iarna/toml's throughput but trailed the pure-JS @ltd/j-toml. | C | 🟡 Holds up in part |
