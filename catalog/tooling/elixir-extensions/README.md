# Rust-powered Elixir/Erlang packages (Rustler NIFs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** the pure-Elixir/Erlang Hex package, OTP module, or C NIF for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**MDEx (Markdown for Elixir on comrak)**](leandrocp-mdex.md) | CommonMark/GFM for Elixir on the comrak crate via a Rustler NIF; about 100x to 140x faster than Earmark on Markdown → HTML, though the archived cmark NIF is a little faster. | A | ✅ Holds up |
| [**Qrusty (QR code generation NIF for Elixir)**](nbw-qrusty.md) | A QR code NIF for Elixir; 7-27x faster than EQRCode for PNG, about 42x for SVG and about 12x faster than QRCode in its 2022 benchmark. | A | ✅ Holds up |
| [**Spreadsheet (calamine spreadsheet reader NIF for Elixir)**](fltoss-spreadsheet.md) | A calamine-backed spreadsheet reader NIF for Elixir (.xlsx, .xls, .xlsb, .ods); 10-19x faster than the pure-Elixir xlsx_reader and xlsx_parser in its own benchmark. | A | ✅ Holds up |
| [**Torque (sonic-rs JSON NIF for Elixir and Erlang)**](lpgauth-torque.md) | A Rustler NIF around sonic-rs that decodes JSON 3-5x faster than OTP json and Jason and encodes 2-6x faster, level with the fastest C NIF on decode. | A | ✅ Holds up |
| [**FEnum (Rust NIF replacement for Enum on integer lists)**](pjullrich-f-enum.md) | A drop-in Enum replacement that sends sort, uniq and frequencies on integer lists to Rust, 4-19x faster on a million elements, and forwards everything else to Enum. | C | ✅ Holds up |
| [**SortedSet (Discord's Rust NIF sorted set for Elixir)**](discord-sorted-set-nif.md) | Discord's Rust NIF sorted set for Elixir; inserts stayed under 4 µs up to a million items where Erlang's ordsets took 27 ms at 250,000. | C | ✅ Holds up |
| [**FastRSS (RSS and Atom parsing NIF for Elixir)**](avencera-fast-rss.md) | RSS/Atom parsing NIF for Elixir on the rss crate; 6-51x faster than feeder_ex in a 2020 run, but its millions-x memory claim is a measurement artifact. | A | 🟡 Holds up in part |
| [**RustyCSV (NimbleCSV-compatible CSV NIF for Elixir)**](jeffhuen-rustycsv.md) | A NimbleCSV-compatible CSV NIF for Elixir; 3.5-18.6x faster on synthetic files, but only 13-28% faster on the real-world TSV in its own report. | A | 🟡 Holds up in part |
| [**RustyXML (Rust NIF XML parser and XPath engine for Elixir, against SweetXml and Saxy)**](jeffhuen-rustyxml.md) | Rust NIF XML parser for Elixir whose 8-72x headline is index-only parsing; XPath returning Elixir terms is 1.5-3.7x faster than SweetXml and SAX 1.3-1.8x faster than Saxy. | A | 🟡 Holds up in part |
| [**encoding_rs for Elixir (WHATWG text encoding NIF)**](jeffhuen-encoding-rs.md) | Mozilla's encoding_rs as an Elixir NIF; 7-15x codepagex and iconv on 10 KB inputs, but only 1.2-2.7x codepagex at 100 B and 1 MB, below its '3x to 15x' claim. | C | 🟡 Holds up in part |
| [**ExPBKDF2 (RustCrypto PBKDF2 NIF for Elixir)**](ayrat555-ex-pbkdf2.md) | A RustCrypto PBKDF2 NIF for Elixir; about 5-6x faster per hash than pbkdf2_elixir in 2021 Benchee output, but with unpublished parameters and no comparison with OTP's own :crypto.pbkdf2_hmac. | C | 🟡 Holds up in part |
| [**RustyJson (Rust NIF JSON encoder/decoder for Elixir, against Jason)**](jeffhuen-rustyjson.md) | Jason-compatible JSON for Elixir with a Rust NIF core: about 5-6x faster encoding and 2.5-3.5x faster decoding of large payloads than Jason on an M1 Pro, untested against OTP's :json. | C | 🟡 Holds up in part |
| [**sediment (Elixir driver for the Turso engine, against exqlite)**](flmngco-sediment.md) | Elixir driver for the Rust Turso engine: faster Ecto-path queries and 2.2x concurrent MVCC writes vs exqlite, but slower per-statement inserts. | C | 🟡 Holds up in part |
| [**serde_rustler (Serde for Elixir NIF terms)**](sunny-g-serde-rustler.md) | Serde serializer/deserializer for Erlang terms in Rustler NIFs; encoded JSON faster than jiffy and Jason on most inputs in 2019 but decoded up to 2-3x slower. | C | 🟡 Holds up in part |
| [**Jsonrs (serde_json JSON NIF for Elixir)**](benhaney-jsonrs.md) | A serde_json NIF for Elixir with a Jason-like API; a 2019 chart shows about 10x faster encoding of one 8 MB file than Jason, and nothing newer or for decoding. | D | 🟡 Holds up in part |
| [**YamlRustler (yaml-rust2 YAML parsing NIF for Elixir)**](joerichsen-yaml-rustler.md) | A yaml-rust2 YAML parser NIF for Elixir; its only benchmark is a statistical tie with fast_yaml (1.06x, ±126% deviation) and the default yaml_elixir is never measured. | C | ❌ Doesn't hold up |
