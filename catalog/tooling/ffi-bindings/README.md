# FFI binding generators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** UniFFI for Swift/Kotlin/Python, wasm-bindgen for JavaScript.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**zaw (zero-allocation WebAssembly interop, against wasm-bindgen)**](stylearcade-zaw.md) | Shared-buffer WebAssembly calling convention: 4-7x more calls per second than wasm-bindgen when returning arrays, with the same Rust kernel. | A | ✅ Holds up |
| [**BoltFFI (bindings generator for Swift, Kotlin, Java, C#, Python and WASM)**](boltffi-boltffi.md) | Rust bindings generator; hundreds of times faster than UniFFI on Swift calls and wasm-bindgen on struct arrays, but 1.1x to 6.4x on JVM record calls and level on WASM scalars. | C | 🟡 Holds up in part |
| [**serde_v8 (Rust to V8 value serialization in Deno)**](denoland-deno-serde-v8.md) | Serde bridge that converts Rust values straight to and from V8 values; Deno 1.9 credited it with up to ~65x lower op-call overhead than its old JSON/ArrayBuffer payloads. | D | 🟡 Holds up in part |
| [**rustgo (calling Rust from Go without cgo)**](filosottile-ed25519-dalek-rustgo.md) | A 2017 hack that called a Rust staticlib from Go through an assembly trampoline, 15x cheaper per call than cgo then; it no longer builds on current Go, and cgo has since got much cheaper. | C | ❌ Doesn't hold up |
