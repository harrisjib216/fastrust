# valrs (Zod-compatible schema validation with a Rust/WebAssembly core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust compiled to WebAssembly, with a TypeScript API and JavaScript fallback` · `MIT` · 🟢 active

> A Zod-compatible validator advertised as Rust/WASM-powered and 15x faster than Zod, where the benchmarked 'valrs' entry is a hand-written JavaScript function and the WASM module is never loaded.

| | |
|---|---|
| **Beats** | Zod 3 (^3.24.0), the default TypeScript schema validator; also Valibot, ArkType, TypeBox and Yup |
| **Claimed result** | README: valrs 21.84M ops/sec, '15.1x faster' than Zod (1.45M) and '10.4x faster' than Valibot (2.11M); TypeBox 22.75M ('15.7x faster'); 'The API you already know, but **15x faster**'; 'Benchmarked on Apple M1 Pro'. |
| **Workload** | tinybench in Node.js: validate a User object (name, email regex, age, isActive, tags, optional nested address) in five valid and invalid cases, averaged. |
| **Metric** | throughput (validations per second) |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Measured** | 2026-01 |
| **Last commit** | 2026-01-01 |
| **Platforms** | Browsers (WASM); Node.js, Deno and edge runtimes through the JavaScript fallback |
| **Install** | npm install valrs |
| **Links** | [repository](https://github.com/douglance/valrs) · [documentation](https://www.npmjs.com/package/valrs) · [benchmark](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/README.md) |

## Verdict

The README credits Rust and WebAssembly for 21.84M ops/sec and '15x faster' than Zod (1.45M), but that table is the Node.js benchmark, which by the project's own notes never loads the WASM module. Worse, the 'valrs' validator in benchmark.ts is a hand-written JavaScript function (typeof checks and a regex) passed to createSchema, not a schema built with valrs's v.object API, so neither the Rust core nor valrs's own validation logic is measured. TypeBox's compiled validator is faster in the same table (22.75M).

**Why tier C:** First-party; the harness is public and the machine is named (Apple M1 Pro), but no Node or library versions beyond package ranges, and the measured code is not the product.

## Skip it when

- You are choosing it for speed: a compiled validator such as TypeBox or ArkType has comparable or better published numbers, and Zod 4 is much faster than the Zod 3 measured here
- You want WASM validation in Node.js: the project says its WASM loader needs browser APIs

## How it is fast

Unmeasured for the Rust part. The library compiles JSON-Schema-like definitions to direct JavaScript property checks (like TypeBox's TypeCompiler), and its primitives can call per-value WASM validators in browsers; the benchmark's speed comes from a hand-written JavaScript check function.

## What it costs

- WASM module and async init() in browsers
- New 0.1.0 library with a single release

## Problems with the evidence

- The Node.js benchmark uses the JavaScript fallback, not WASM
- The valrs adapter in the benchmark is a hand-written validator, not built with valrs schemas
- Compared with Zod 3; no runtime versions or browser numbers published

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | 🥇 | **TypeBox** | 22.75M | **15.7x faster** | 10.8x faster | | 🥈 | **valrs** | 21.84M | **15.1x faster** | 10.4x faster | | 🥉 | ArkType | 7.73M | 5.3x faster | 3.7x faster | | | Valibot | 2.11M | 1.5x faster | — | | | Zod | 1.45M | — | 0.7x slower |
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/README.md)

> <sup>Benchmarked on Apple M1 Pro. See examples/benchmark for methodology.</sup>
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/README.md)

> Migrate from Zod in minutes. The API you already know, but **15x faster**:
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/README.md)

> **18 million validations per second.** Powered by Rust and WebAssembly.
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/README.md)

> **Node.js benchmark** runs using valrs's pure JavaScript validation fallback. The WASM module requires browser APIs (`fetch()`) to load the `.wasm` binary.
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/README.md)

> | typebox |          22.75M |      0.00 ns |      1.04x | | valrs   |          21.84M |      0.00 ns | (baseline) |
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/README.md)

> // Note: We don't call init() here because WASM requires browser environment.   // The benchmark uses the pure JS fallback which is still the same validation logic.
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/benchmark.ts)

> const UserSchema = createSchema<User>((value: unknown) => {     if (typeof value !== 'object' || value === null) {       return fail('Expected object');     }
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/benchmark.ts)

> "zod": "^3.24.0",
>
> — [github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a…](https://github.com/douglance/valrs/blob/e87d29de84abd2339f469494cfb9be4433a31da7/examples/benchmark/package.json)

</details>
