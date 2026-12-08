# Schema validation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The jsonschema crate (valico before it).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jsonschema (JSON Schema validator, compiled Validator)**](stranger6667-jsonschema.md) | The most used Rust JSON Schema validator; its own suite validates 4.3x-114x faster than boon and 112x-1,843x faster than valico, with outliers above 450x from targeted optimizations. | C | ✅ Holds up |
