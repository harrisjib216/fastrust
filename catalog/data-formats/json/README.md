# JSON

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** serde_json.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**flexon (SIMD JSON parser)**](cyruspyre-flexon.md) | Young SIMD JSON parser with serde support; an independent benchmark has it deserializing 1.5x-1.9x faster than serde_json. | A | ✅ Holds up |
| [**metal-json (JSON parsing on the Apple GPU, against simdjson)**](brooooooklyn-metal-json.md) | Parses JSON on the Apple silicon GPU to a simdjson-style tape: 2.1-2.7x simdjson's single-core speed on 100-512 MiB documents, slower below about 4 MiB. | A | ✅ Holds up |
| [**serde_json_borrow (borrowed JSON Value)**](pseitz-serde-json-borrow.md) | A serde_json::Value replacement that borrows strings from the input and stores objects as vectors, parsing NDJSON 1.16x-2.48x faster than serde_json::Value. | A | ✅ Holds up |
| [**simd-json (SIMD JSON parser with a serde-style API)**](simd-lite-simd-json.md) | Rust port of simdjson with serde support; in an independent benchmark it deserializes 1.2x-1.5x and serializes about 1.6x faster than serde_json. | A | ✅ Holds up |
| [**bote (Rust-backed streaming JSON reader for Node.js)**](jankdc-bote.md) | A Node.js library with a Rust core that reads selected paths out of very large JSON files without loading them, about 1.9x faster than JSON.parse with a fifteenth of the memory on a 181 MB file. | C | ✅ Holds up |
| [**formatjson (JSON validator and formatter)**](tusharsadhwani-formatjson.md) | Small Rust JSON formatter/validator CLI: 400 ms vs 15.3 s for prettier on a 25MB file (~38x). | C | ✅ Holds up |
| [**genson-rs (JSON Schema inference CLI, Rust rewrite of Python GenSON)**](junyu-w-genson-rs.md) | Rust rewrite of Python's GenSON schema generator: 23x to 63x faster on 50 MB to 3 GB of JSON, mostly from multi-core parsing. | C | ✅ Holds up |
| [**json-escape-simd**](napi-rs-escape-simd-json-escape-simd.md) | sonic-rs's SIMD JSON string escaper as a standalone crate: 1.5-2.8x faster than serde_json::to_string on a &str on three of four tested machines. | C | ✅ Holds up |
| [**serde_fast_flatten (faster #[serde(flatten)] derive)**](maartendeprez-serde-fast-flatten.md) | Drop-in derive macros that make deserializing #[serde(flatten)] structs about 2.25x faster, as fast as an unflattened layout. | C | ✅ Holds up |
| [**simd-json5 (SIMD JSON5 parser and serializer)**](lxl66566-simd-json5.md) | SIMD JSON5 parser: 1.5x to 2.9x the json5 crate, about serde_json speed on strict JSON. | C | ✅ Holds up |
| [**typed-json (typed json! macro)**](conradludgate-typed-json.md) | A drop-in typed replacement for serde_json's json! macro that serializes a one-off document about 5x faster because it never builds a Value tree. | C | ✅ Holds up |
| [**actson (push-based, non-blocking JSON parser)**](michel-kraemer-actson-rs.md) | An event-based JSON parser for non-blocking I/O; it beats serde_json on multi-GB GeoJSON, but by 1.18x-1.25x against serde_json's own streaming mode, not the 1.8x-3.3x against Value. | A | 🟡 Holds up in part |
| [**deser**](mitsuhiko-deser.md) | Experimental serde alternative: much faster YAML and TOML reading and faster release builds, but not faster than serde_json for JSON. | A | 🟡 Holds up in part |
| [**sonic-rs (SIMD JSON parser and serializer)**](cloudwego-sonic-rs.md) | ByteDance's SIMD JSON library; its own runs parse 1.7x-2.3x (structs) and 3.4x-5.2x (untyped) faster than serde_json with target-cpu=native. | A | 🟡 Holds up in part |
| [**ajson (path queries over raw JSON text)**](importcjj-rust-ajson.md) | A Rust port of gjson that reads values by path straight from JSON text; 11x faster than serde_json in a benchmark that re-parses per lookup, about 2x otherwise. | C | 🟡 Holds up in part |
| [**datavalue-rs (arena-allocated JSON DOM)**](goplasmatic-datavalue-rs.md) | Bump-arena JSON DOM that parses 2.5x to 3.5x faster than serde_json::Value and walks trees 3x to 6x faster, though sonic-rs still parses faster and serialization is mixed. | C | 🟡 Holds up in part |
| [**hifijson (high-fidelity JSON lexer and parser)**](01mf02-hifijson.md) | Dependency-free JSON parser that keeps numbers and strings exactly as written; vs serde_json (arbitrary_precision) it was 1.2x to 1.8x faster on three synthetic inputs, 1.1x to 1.4x slower on three. | C | 🟡 Holds up in part |
| [**jiter (Pydantic's JSON parser, JsonValue)**](pydantic-jiter.md) | Pydantic's JSON parser; its README has JsonValue parsing 1.2x-6.8x faster than serde_json::Value, but against a serde_json built with slow non-default features. | C | 🟡 Holds up in part |
| [**json-deserializer (borrowing JSON parser)**](jorgecarleitao-json-deserializer.md) | Safe JSON parser into a borrowing Value; 2.3x faster than serde_json's owned Value on string arrays, 1.2x to 1.6x on other shapes, in 2022. | C | 🟡 Holds up in part |
| [**json-threat-protection (JSON limit validator)**](add-sp-json-threat-protection-rs.md) | Checks a JSON payload against depth, length, size and duplicate-key limits without parsing it into a value; its README measures it 1.46x to 2.14x faster than serde_json::Value plus a tree walk. | C | 🟡 Holds up in part |
| [**json_in_type**](lovasoa-json-in-type.md) | A JSON encoder that puts an object's shape in its type; about 1.24x faster than serde_json for derived structs in 2019, far faster only against serde_json's json! macro. | C | 🟡 Holds up in part |
| [**jsonbb (binary JSON value representation)**](risingwavelabs-jsonbb.md) | RisingWave's flat binary JSON value: parses 2.3x faster than serde_json's Value and copies subtrees 23x faster, but serializes and compares no faster, in 2023 benchmarks. | C | 🟡 Holds up in part |
| [**justjson**](khonsulabs-justjson.md) | Borrowing JSON Value parser without serde; 1.1x-1.4x faster than serde_json::Value on one small document in 2023. | C | 🟡 Holds up in part |
| [**scan_json and RJiter (streaming JSON transformation)**](olpa-streaming-json.md) | Streaming JSON parser (RJiter) and callback transformer (scan_json); 2.5x less CPU than a serde_json converter and 14x less than boto3, but similar wall time on an I/O-bound run. | C | 🟡 Holds up in part |
| [**json-rust (json crate, DOM parser)**](maciejhirsz-json-rust.md) | Untyped JSON DOM crate that beat serde_json's Value in a 2021 run but not serde_json struct parsing; unmaintained since 2020. | A | ❌ Doesn't hold up |
| [**json-five (JSON5 parser)**](spyoungtech-json-five-rs.md) | Round-tripping JSON5 parser that was 3x to 20x faster than json5 0.4.1, but the rewritten json5 1.x now parses about 2.1x faster than it. | C | ❌ Doesn't hold up |
| [**json_fast**](aidenaistar-json-fast.md) | Crate advertised as 35% faster than serde_json that is a lookup table of twelve literal strings with a serde_json fallback. | C | ❌ Doesn't hold up |
| [**polyglot-stream-heal (streaming JSON, Mermaid and HTML repair for LLM output)**](davidhcar-polyglot-stream-heal.md) | Incremental repair of half-streamed JSON, Mermaid and HTML from LLMs; its 61x and 264x speed claims over json-repair compare different units of work. | D | ❌ Doesn't hold up |
