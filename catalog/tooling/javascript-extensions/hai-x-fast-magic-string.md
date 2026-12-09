# strion (formerly fast-magic-string; magic-string-compatible string editing and source maps in Rust via N-API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust with napi-rs bindings` · `MIT` · 🟢 active

> A Rust N-API reimplementation of magic-string that is 1.1-1.3x faster for plain edits and 1.8-3.3x faster for source maps, indent and large transforms.

| | |
|---|---|
| **Beats** | magic-string 0.30.17, the string-editing and source-map library used by Rollup, Vite and Svelte |
| **Claimed result** | README (µs, magic-string vs strion): api suite 8.4 vs 7.4 (1.14x); transform 38KB + toString 319.1 vs 240.8 (1.33x); + generateMap 642.9 vs 275.7 (2.33x); + generateMap(hires) 1034.2 vs 486.5 (2.13x); + generateDecodedMap 532.0 vs 293.0 (1.82x); transform 384KB + toString + generateMap(hires) 15165.8 vs 5255.9 (2.89x); indent 38KB 316.5 vs 95.2 (3.32x); trim + clone 38KB 66.9 vs 45.4 (1.48x). |
| **Workload** | Bundler-like edit plan (rename/wrap about 900 identifier occurrences) applied to magic-string's own 38KB bundle (and a 384KB version with 8,910 edits), followed by toString, source-map generation, indent, trim or clone; fresh inputs per run. |
| **Metric** | time per operation (µs) |
| **Hardware** | Apple M1 Pro (MacBookPro18,3), 8 cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Node 24.12.0 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Node.js (N-API) |
| **Install** | Build from source (the npm package fast-magic-string was unpublished on 2026-11-30; strion is not yet on npm) |
| **Links** | [repository](https://github.com/hai-x/fast-magic-string) · [benchmark](https://github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b63c535a64d7838/README.md) |

## Verdict

On an Apple M1 Pro with Node 24.12.0 it beat magic-string in every listed scenario, modestly for plain edits (1.14x on the API suite, 1.33x for 891 edits + toString) and more where real work happens per call: 2.33x for generateMap, 2.89x for a 384KB transform with hires maps, 3.32x for indent. The README itself says edit-only workloads are bounded to roughly parity because each call crosses N-API (~200ns).

**Why tier A:** Public benchmark script with hardware (MacBookPro18,3, Apple M1 Pro, 16 GB) and versions (Node 24.12.0, magic-string 0.30.17) stated; first-party, rustc version not given.

## Use it when

- Your plugin or bundler step generates source maps or indents/trims large outputs
- Inputs are large (hundreds of KB) with thousands of edits

## Skip it when

- You mostly make small edits and call toString: gains are near parity
- You need an npm-installable package today: it is not currently published

## How it is fast

The chunk list and source-map encoding (VLQ mappings, hires segments) are built in Rust, so generateMap, indent, trim and clone walk native data instead of many small JavaScript strings; each edit call still pays about 200ns to cross N-API.

## What it costs

- Native addon instead of a pure-JS dependency
- Per-call N-API overhead on every edit

## Problems with the evidence

- First-party, one machine; no rustc version
- Not currently installable from npm

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Model Identifier: MacBookPro18,3     Chip: Apple M1 Pro     Total Number of Cores: 8 (6 performance and 2 efficiency)     Memory: 16 GB
>
> — [github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b6…](https://github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b63c535a64d7838/README.md)

> node: 24.12.0     magic-string: 0.30.17
>
> — [github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b6…](https://github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b63c535a64d7838/README.md)

> | api suite (66B, fresh instance)                              | 8.4               | 7.4         | 1.14x   | | transform 38KB (891 edits) + toString                        | 319.1             | 240.8       | 1.33x   | | transform 38KB + generateMap                                 | 642.9             | 275.7       | 2.33x   | | transform 38KB + generateMap(hires)                          | 1034.2  …
>
> — [github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b6…](https://github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b63c535a64d7838/README.md)

> Edit-only workloads   are therefore bounded to roughly parity with the JS implementation
>
> — [github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b6…](https://github.com/hai-x/fast-magic-string/blob/e8407f37f1494c13c60600d66b63c535a64d7838/README.md)

> "unpublished":{"time":"2026-11-30T16:27:32.500Z"
>
> — [registry.npmjs.org/fast-magic-string](https://registry.npmjs.org/fast-magic-string)

</details>
