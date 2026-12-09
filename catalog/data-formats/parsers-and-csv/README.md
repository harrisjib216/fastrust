# Parsers and CSV

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The csv crate, nom, and hand-written str::split parsing.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fluent-uri (RFC 3986/3987 URI and IRI parser)**](yescallop-fluent-uri-rs.md) | A zero-copy RFC 3986/3987 URI parser that parses and normalizes the top-100 URL list 1.75x faster than the url crate in its author's benchmark, though slower than ada-url. | A | ✅ Holds up |
| [**nodejs-semver (npm-compatible SemVer)**](cijiugechu-nodejs-semver.md) | npm-style semver version and range parser for Rust package tooling; 2x to 25x faster than the node-semver crate it forked from, and 1.2x to 2.5x faster than vlt's semantic-versions. | A | ✅ Holds up |
| [**oxslt (XSLT 1.0 processor, against xsltproc)**](pernilsson1980-oxslt.md) | Memory-safe drop-in for xsltproc (XSLT 1.0) with byte-identical output that was 1.1x-3.9x faster and used about half the memory on 15 workloads. | A | ✅ Holds up |
| [**pgtk-sql (pure-Rust PostgreSQL parser, against sqlparser-rs and pg_query.rs)**](freshtonic-pgtk.md) | Pure-Rust PostgreSQL parser matching PostgreSQL's grammar on 43,474 regression statements; 1.8x faster than sqlparser-rs, 2.35x faster than pg_query.rs's Protobuf AST, half PostgreSQL's C speed. | A | ✅ Holds up |
| [**Uppsala**](kushaldas-uppsala.md) | Zero-dependency pure-Rust XML parser with DOM, XPath 1.0 and XSD 1.1 validation that parses 8x to 16x faster than libxml2 in its own harness. | A | ✅ Holds up |
| [**ada-url (Rust bindings to the Ada C++ URL parser)**](ada-url-rust.md) | Rust bindings to Ada, the WHATWG URL parser in Node.js; its own benchmarks parse URLs 3.7x to 5.9x faster than the url crate. | C | ✅ Holds up |
| [**bitter (bit reader)**](nickbabcock-bitter.md) | Bit reader 2x to 19x faster than bitstream-io and bitreader on small reads; only bitbuffer keeps up, and it wins at 57 to 63 bits. | C | ✅ Holds up |
| [**ini_core (streaming INI parser)**](casualx-ini-core.md) | Streaming, zero-allocation INI tokenizer; 19x to 33x faster than configparser and 3x to 18x faster than the streaming light_ini in the author's 2021 runs. | C | ✅ Holds up |
| [**pg_raw_parse (PostgreSQL parser over libpg_query's C structs, against pg_query.rs)**](pgdogdev-pg-raw-parse.md) | PgDog's PostgreSQL parser binding that skips libpg_query's Protobuf layer: 18x-59x faster parsing and 15x-18x faster deparsing than pg_query.rs, but normalization is only about 1.3x faster. | C | ✅ Holds up |
| [**rlibphonenumber (libphonenumber port)**](vloldik-rlibphonenumber.md) | A Rust port of Google's libphonenumber that parses numbers about 4.5x faster than the C++ library with RE2 and 3x faster than the phonenumber crate, by its own benchmarks. | C | ✅ Holds up |
| [**roxmltree (read-only XML tree)**](razrfalcon-roxmltree.md) | Read-only XML DOM that its author measured 8x-14x faster than xmltree and 2x-3.5x faster than libxml2 at building a tree. | C | ✅ Holds up |
| [**simd-csv (SIMD CSV reader)**](medialab-simd-csv.md) | CSV reader that pairs a state machine with SIMD byte searching; its author measures up to 4x-6x over the csv crate on long-cell data. | C | ✅ Holds up |
| [**ua-parser (uap-rust user-agent parser)**](ua-parser-uap-rust-ua-parser.md) | The ua-parser project's official Rust user-agent parser; on the same data it ran about 2.5x faster than uap-cpp in the README's single M1 Pro runs. | C | ✅ Holds up |
| [**blazing-smtlib (SMT-LIB 2 parser)**](onderjan-blazing-smtlib.md) | Zero-dependency Rust SMT-LIB 2 parser; in its paper at least 2.5x faster than the best existing parser on every corpus file and over 6x on the geometric mean. | D | ✅ Holds up |
| [**csimdv (SIMD CSV tokenizer with carry-less-multiply quote masks, against csv and simd-csv)**](juliusgeo-csimdv-rs.md) | Experimental SIMD CSV splitter using simdjson's carry-less-multiply quote trick: about 2x simd-csv's zero-copy reader; the 5-7x over csv uses its allocating records() path. | A | 🟡 Holds up in part |
| [**chumsky (parser combinators)**](codeberg-org-zesterer-chumsky.md) | Parser combinator library built for error recovery; 1.4x faster than nom 8 in a third-party run, and 2.5x faster than nom 7 in its own table. | B | 🟡 Holds up in part |
| [**quick-xml (streaming XML reader)**](tafia-quick-xml.md) | Pull-based XML reader and writer, 7.7x-19x faster than xml-rs in a 2023 third-party run; its own 50x figure is from 2019. | B | 🟡 Holds up in part |
| [**pg_query.rs, PgDog fork (parse_raw / deparse_raw)**](pgdogdev-pg-query-rs.md) | Fork of pg_query.rs that converts PostgreSQL parse trees between C and Rust structs directly instead of through Protobuf; reported 5x faster parsing and 10x faster deparsing in an unspecified build. | C | 🟡 Holds up in part |
| [**quick-xml (serde deserializer)**](tafia-quick-xml-serde.md) | serde support built on quick-xml's reader, about 10x faster than serde-xml-rs in its author's 2019 benchmark; no newer numbers. | C | 🟡 Holds up in part |
| [**sax-wasm (streaming XML/HTML/JSX parser in WebAssembly, against sax-js and saxes)**](justinwilaby-sax-wasm.md) | Rust SAX parser compiled to WebAssembly for XML, HTML and JSX; 4x faster than sax-js on a 3 MB file in its own benchmark, measured with no events subscribed. | C | 🟡 Holds up in part |
| [**simdxml**](simdxml-simdxml.md) | SIMD XML parser that builds a flat structural index with XPath 1.0; up to 4x faster than quick-xml on attribute-heavy files, near parity on text-heavy ones. | C | 🟡 Holds up in part |
| [**whitehole (parser combinators)**](discretetom-whitehole.md) | Parser-combinator library that lexed JSON about 3.3x faster than nom in its author's benchmark, but parsed it slightly slower. | C | 🟡 Holds up in part |
| [**winnow (parser combinators)**](winnow-rs-winnow.md) | Fork of nom that parsed canada.json 2.5x faster and built 3x faster than nom 8 in its author's comparison suite. | C | 🟡 Holds up in part |
| [**woothee (user-agent parser)**](woothee-woothee-rust.md) | Rust port of Project Woothee's rule-based user-agent parser; its bench is about 185x faster than uaparser per parse, but woothee extracts far less. | C | 🟡 Holds up in part |
| [**xmloxide (pure-Rust libxml2 reimplementation)**](jonwiggins-xmloxide.md) | Memory-safe Rust rewrite of libxml2; parses at roughly libxml2's speed (3-13% slower on most documents) and serializes 1.5x-2.4x faster. | C | 🟡 Holds up in part |
| [**rtf-parser (RTF lexer and parser)**](d0rianb-rtf-parser.md) | Dependency-free RTF 1.9 lexer and parser; a 2024 quick test had it lex and parse a 500 kB file in 7 ms vs 13 ms for rtf-grimoire's lexer alone. | D | 🟡 Holds up in part |
