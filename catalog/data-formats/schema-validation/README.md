# Schema validation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The jsonschema crate (valico before it).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**valgebra (runtime type and schema validation for Python, compiled in Rust)**](ppigazzini-valgebra.md) | A membership-only runtime validator that compiles a schema to a Rust tree: 4-11x faster than strict pydantic and hundreds to thousands of times faster than jsonschema. | A | ✅ Holds up |
| [**jsonschema (JSON Schema validator, compiled Validator)**](stranger6667-jsonschema.md) | The most used Rust JSON Schema validator; its own suite validates 4.3x-114x faster than boon and 112x-1,843x faster than valico, with outliers above 450x from targeted optimizations. | C | ✅ Holds up |
| [**ajv-napi (Ajv-compatible JSON Schema validator on the Rust jsonschema crate via napi-rs)**](gauravsaini-ajv-napi.md) | Ajv's API on Rust's jsonschema crate: more spec-compliant, but 61% slower than Ajv on small payloads and only ~10% faster on large Buffer batches. | C | 🟡 Holds up in part |
| [**@node-rs/jsonschema (napi-rs binding of the Rust jsonschema crate, against ajv)**](ahungrynoob-jsonschema.md) | A napi-rs wrapper of Rust's jsonschema crate that its own README shows to be about 14x slower than ajv. | C | ❌ Doesn't hold up |
