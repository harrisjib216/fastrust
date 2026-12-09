# sourcemap-decoder (Neon binding to the sourcemap crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust and JavaScript` · `MIT` · 🔴 abandoned

> A 2018 Neon binding exposing getsentry's sourcemap crate to Node.js; its 50794 µs vs 39 µs claim against Mozilla's source-map times source-map's lazy mapping parse but not the binding's eager one.

| | |
|---|---|
| **Beats** | Mozilla's source-map 0.7 npm package (SourceMapConsumer.originalPositionFor) |
| **Claimed result** | One originalPositionFor-style lookup (line 1, column 195778) in a webpack source map: JavaScript parse time 50794 microseconds vs Rust parse time 39 microseconds. About 1300x (derived from page data) |
| **Workload** | One position lookup in a bundled webpack source map, after constructing each library's consumer object |
| **Metric** | time for one call (microseconds, from microtime) |
| **Hardware** | MacBook Pro (MacBookPro14,2), Intel Core i5 3.1 GHz, 2 cores, 16 GB |
| **OS** | macOS 10.13.3 |
| **Measured** | 2018-01 |
| **Last commit** | 2018-01-27 |
| **Platforms** | Node.js versions supported by Neon 0.1 (2018); builds Rust at npm install time |
| **Install** | npm install sourcemap-decoder (needs a Rust toolchain and neon-cli 0.1) |
| **Links** | [repository](https://github.com/brooooooklyn/sourcemap-decoder) · [benchmark](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/README.md) |

## Verdict

The README's 50794 µs vs 39 µs (about 1300x) compares unlike work: the Rust side parses the whole source map in the SourceMapDecoder constructor, outside the timed region, while source-map 0.7 parses its mappings lazily on the first originalPositionFor call, which is the call being timed; it is also one call timed once, and the two libraries returned different source paths.

**Why tier C:** First-party README with the benchmark script and a MacBook Pro hardware listing, but a single timed call, and the script times different work on each side.

## Use it when

- Studying a 2018 example of a Neon binding; for real use, call the sourcemap crate directly or use a maintained binding

## Skip it when

- Any current Node.js project: it depends on Neon 0.1 and has not been updated since January 2018
- You need a fair comparison: measure parse plus lookup on both sides

## How it is fast

The map is read and parsed by the sourcemap crate once in the constructor, and each lookup is a native call into the parsed index; the advertised gap comes mainly from where the parse cost falls, not from a faster lookup.

## What it costs

- Native addon compiled at install time, so every user needs a Rust toolchain
- Takes a file path rather than an in-memory map

## Problems with the evidence

- The timed JavaScript call includes source-map's lazy parse of all mappings; the Rust parse happens in the untimed constructor
- One call timed once, with no warm-up or repetition
- The two results differ: JavaScript returned webpack:///src/utils/logger/logger.ts and Rust webpack:///./src/utils/logger/logger.ts
- source-map 0.7 itself parses mappings with Rust compiled to WebAssembly, so the baseline is not plain JavaScript

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> JavaScript parse time 50794 microseconds Rust parse time: 39 microseconds JavaScript parse result, Source: webpack:///src/utils/logger/logger.ts, Line: 56 Rust parse result, Source: webpack:///./src/utils/logger/logger.ts, Line: 56
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/README.md)

> Model Identifier: MacBookPro14,2 Processor Name: Intel Core i5 Processor Speed: 3.1 GHz
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/README.md)

> const sourcemapDecoder = new SourceMapDecoder(mapPath)
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/benchmark/index.js)

> line: 1,     column: 195778
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/benchmark/index.js)

> const startJavascript = microtime.now()   const jsResult = sourcemapConsumer.originalPositionFor({
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/benchmark/index.js)

> let sm: SourceMap = SourceMap::from_reader(file_content).unwrap();       Ok(SourceMapCache { sm })
>
> — [github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a…](https://github.com/brooooooklyn/sourcemap-decoder/blob/b23dc7c74c38b5f8819a0e944ea313220f9309b4/native/src/lib.rs)

> BasicSourceMapConsumer.prototype._getMappingsPtr = function () {   if (this._mappingsPtr === 0) {     this._parseMappings(this._mappings, this.sourceRoot);   }
>
> — [github.com/mozilla/source-map/blob/86d105bfda30fc71aba95c21f2e665a3…](https://github.com/mozilla/source-map/blob/86d105bfda30fc71aba95c21f2e665a384b5b69f/lib/source-map-consumer.js)

</details>
