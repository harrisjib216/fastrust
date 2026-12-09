# Rust-powered npm packages (napi-rs and WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** JavaScript built-ins (Array, Map, sort) or the usual pure-JS npm package for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**divot (diff engine with Node.js and Python bindings)**](hsputra-divot.md) | A Rust diff engine with a jsdiff-shaped Node API; about 4x faster per line diff than jsdiff through the real addon, and more with its parallel batch API. | C | ✅ Holds up |
| [**ffi-rs (foreign function calls from Node.js in Rust, against ffi-napi)**](zhangyuang-node-ffi-rs.md) | A Rust (napi-rs + libffi) foreign function interface for Node.js that replaces the unmaintained ffi-napi and ran 157x more calls per second in its README benchmark. | C | ✅ Holds up |
| [**@fusionstrings/swisseph-wasm**](fusionstrings-swisseph-wasm.md) | Swiss Ephemeris compiled to WebAssembly: 1.44x faster than astronomy-engine for the Moon, 1.8x-2.4x slower for the Sun. | C | 🟡 Holds up in part |
| [**@napi-rs/magic-string (magic-string-rs, Rust port of MagicString for Node.js)**](h-a-n-a-magic-string-rs.md) | A Rust port of MagicString for Node.js that is 1.6x to 2x faster on string edits and about 2x slower on high-resolution source maps. | C | 🟡 Holds up in part |
| [**@toeverything/file-type (napi-rs binding of the file-format crate, against the file-type package)**](toeverything-file-type.md) | AFFiNE's Rust file-type sniffer for Node and browsers, 2.3x faster than file-type on one JPEG, partly because it is synchronous. | C | 🟡 Holds up in part |
| [**eyeliner for Node (Neon binding of the eyeliner CSS inliner, against Juice)**](dfrankland-node-eyeliner.md) | A 2018 Neon binding of the eyeliner CSS inliner, 3x to 5x faster than Juice 5 on two pages; unmaintained since 2019. | C | 🟡 Holds up in part |
| [**fervid (Vue SFC compiler in Rust, @fervid/napi)**](phoenix-ru-fervid.md) | Alpha Vue single-file-component compiler in Rust; about 6.8x faster than @vue/compiler-sfc single-threaded in its own 2023 benchmark, with the 63x headline coming from 23 threads. | C | 🟡 Holds up in part |
| [**Peisar (Markdown parser in Rust for Node.js)**](phothinmg-peisar.md) | CommonMark/GFM Markdown parser written in Rust for Node.js; about 2x marked's throughput in its own benchmark, though its memory comparison leaves out native memory. | C | 🟡 Holds up in part |
| [**Benchpress (NodeBB template compiler in Rust/WASM)**](benchpressjs-benchpressjs.md) | NodeBB's template compiler, rewritten in Rust and shipped as WASM; claimed 30x faster than its old JS compiler, but only Rust-vs-Rust runs were published. | D | 🟡 Holds up in part |
| [**@napi-rs/escape**](napi-rs-fast-escape.md) | napi-rs HTML escaper; on real pages a third-party run found it 12-14% slower than plain escape-html, and its README only beats escape-goat. | B | ❌ Doesn't hold up |
| [**sourcemap-decoder (Neon binding to the sourcemap crate)**](brooooooklyn-sourcemap-decoder.md) | A 2018 Neon binding exposing getsentry's sourcemap crate to Node.js; its 50794 µs vs 39 µs claim against Mozilla's source-map times source-map's lazy mapping parse but not the binding's eager one. | C | ❌ Doesn't hold up |
| [**MiLost (Rust-style collections and utilities for TypeScript with a Rust/WebAssembly core)**](npmjs-com-package-milost.md) | TypeScript library of Rust-style collections with a Wasm core, advertised as 33-96x faster than JavaScript with round, workload-free numbers and an example its own API does not support. | D | ❌ Doesn't hold up |
