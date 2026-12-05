# Parsers and CSV

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The csv crate, nom, and hand-written str::split parsing.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ada-url (Rust bindings to the Ada C++ URL parser)**](ada-url-rust.md) | Rust bindings to Ada, the WHATWG URL parser in Node.js; its own benchmarks parse URLs 3.7x to 5.9x faster than the url crate. | C | ✅ Holds up |
| [**simd-csv (SIMD CSV reader)**](medialab-simd-csv.md) | CSV reader that pairs a state machine with SIMD byte searching; its author measures up to 4x-6x over the csv crate on long-cell data. | C | ✅ Holds up |
| [**quick-xml (streaming XML reader)**](tafia-quick-xml.md) | Pull-based XML reader and writer, 7.7x-19x faster than xml-rs in a 2023 third-party run; its own 50x figure is from 2019. | B | 🟡 Holds up in part |
| [**winnow (parser combinators)**](winnow-rs-winnow.md) | Fork of nom that parsed canada.json 2.5x faster and built 3x faster than nom 8 in its author's comparison suite. | C | 🟡 Holds up in part |
