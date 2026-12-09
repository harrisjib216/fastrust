# @xcodekit/xcode (Xcode .pbxproj parser and serializer in Rust, napi-rs and wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> A byte-identical Rust replacement for @bacons/xcode's pbxproj parse/build: 3-15x faster parsing, but slower serializing small projects.

| | |
|---|---|
| **Beats** | @bacons/xcode/json (Evan Bacon's TypeScript .pbxproj parser used by Expo tooling) |
| **Claimed result** | Parse, Apple M4 Pro: swift-protobuf (257 KB) 2.9 ms wasm / 3.7 ms native vs 43.9 ms (15.2x / 11.8x); project (19 KB) 0.3 ms vs 0.8 ms (2.9x). Build: 2.9x faster on 257 KB but 1.9x slower on 48 KB. Round trip 1.7x to 8.0x (wasm) |
| **Workload** | Parsing and serializing five real .pbxproj fixtures from 19 KB to 257 KB |
| **Metric** | median time per call over 200 iterations |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS |
| **Toolchain** | Node.js v24; napi-rs and wasm builds |
| **Last commit** | 2026-03-14 |
| **Platforms** | Prebuilt napi-rs binaries for macOS, Linux (x64 and arm64, glibc) and Windows x64; WebAssembly build |
| **Install** | npm install @xcodekit/xcode |
| **Links** | [repository](https://github.com/mozharovsky/xcode) · [documentation](https://www.npmjs.com/package/@xcodekit/xcode) · [benchmark](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md) |

## Verdict

The headline "3-15x faster parsing" matches the parse table for the wasm build: 2.9x to 15.2x, rising with file size (swift-protobuf, 257 KB: 2.9 ms against 43.9 ms). The native addon is 2.2x to 11.8x. The README also shows where it loses: build() is 1.2x to 2.7x slower than the TypeScript library on files under about 100 KB, because results have to be marshalled back to JS objects. A parse-then-build round trip is 1.3x to 8.0x faster.

**Why tier A:** Benchmark scripts are committed (benches/benchmark*.mjs, a Makefile bench target); hardware (Apple M4 Pro), Node v24 and median of 200 iterations stated; byte-identical output on 13 fixtures. First-party.

## Use it when

- Expo config plugins or CI scripts parse large .pbxproj files repeatedly

## Skip it when

- You mostly serialize small projects, where @bacons/xcode's build() is faster
- Milliseconds per run do not matter to you

## How it is fast

The NeXTSTEP plist grammar is parsed in Rust and handed back as a JS object in one pass. parseAndBuild avoids marshalling entirely, which is why it beats the TypeScript library even where build() alone loses.

## What it costs

- A native addon or wasm module instead of pure TypeScript

## Problems with the evidence

- First-party, one machine
- Absolute times are a few milliseconds either way

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Drop-in replacement for the low-level API of [`@bacons/xcode`](https://github.com/EvanBacon/xcode) — same `parse()` and `build()` interface, **3-15x faster parsing**, byte-identical output.
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> Benchmarked on Apple M4 Pro, Node.js v24. Median of 200 iterations.
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | swift-protobuf (257 KB)    | 2.9 ms     | 3.7 ms     | 43.9 ms       | **15.2x**    | **11.8x**    |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | project (19 KB)            | 0.3 ms     | 0.4 ms     | 0.8 ms        | **2.9x**     | **2.2x**     |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | swift-protobuf (257 KB)    | 4.1 ms     | 5.2 ms     | 12.0 ms       | **2.9x**     | **2.3x**     |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | watch (48 KB)              | 0.8 ms     | 1.1 ms     | 0.4 ms        | 1.9x slower  | 2.7x slower  |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | swift-protobuf (257 KB)    | 7.0 ms     | 9.0 ms     | 55.9 ms       | **8.0x**     | **6.2x**     |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> | project (19 KB)            | 0.6 ms     | 0.8 ms     | 1.0 ms        | **1.7x**     | **1.3x**     |
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> - 13/13 round-trip fixtures produce **byte-identical** output
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/README.md)

> license = "MIT"
>
> — [github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c…](https://github.com/mozharovsky/xcode/blob/056cc5c2f4d6b72503379f524a257534c4740463/Cargo.toml)

</details>
