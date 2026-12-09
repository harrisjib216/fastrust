# Rust-powered npm packages (napi-rs and WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** JavaScript built-ins (Array, Map, sort) or the usual pure-JS npm package for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Benchpress (NodeBB template compiler in Rust/WASM)**](benchpressjs-benchpressjs.md) | NodeBB's template compiler, rewritten in Rust and shipped as WASM; claimed 30x faster than its old JS compiler, but only Rust-vs-Rust runs were published. | D | 🟡 Holds up in part |
| [**MiLost (Rust-style collections and utilities for TypeScript with a Rust/WebAssembly core)**](npmjs-com-package-milost.md) | TypeScript library of Rust-style collections with a Wasm core, advertised as 33-96x faster than JavaScript with round, workload-free numbers and an example its own API does not support. | D | ❌ Doesn't hold up |
