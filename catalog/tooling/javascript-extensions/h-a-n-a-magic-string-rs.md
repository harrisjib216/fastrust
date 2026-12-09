# @napi-rs/magic-string (magic-string-rs, Rust port of MagicString for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Rust port of MagicString for Node.js that is 1.6x to 2x faster on string edits and about 2x slower on high-resolution source maps.

| | |
|---|---|
| **Beats** | magic-string (Rich Harris's pure-JavaScript string editor with source maps), the version current in 2021-2022 |
| **Claimed result** | Apple M1 MacBook Pro, ops/s against magic-string: overwrite 483 950 vs 238 584; prepend\|append 561 981 vs 290 244; add banner#toString 483 586 vs 301 467; generateMap.toUrl 243 019 vs 182 161; but generateMapHires 90 780 vs 177 783, generateMapHires.toString 95 510 vs 157 685 and generateDecodedMap 229 899 vs 233 702. That is 1.6x to 2.0x on edits and 0.5x to 0.6x on hires source maps (derived from page data) |
| **Workload** | benny suites of single MagicString operations on a small source string, each with the JS library and the Rust port |
| **Metric** | operations per second (benny) |
| **Hardware** | MacBook Pro (MacBookPro17,1), Apple M1, 8 cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Node.js version not stated; @napi-rs/magic-string 0.3.x |
| **Measured** | 2022-11-07 |
| **Last commit** | 2023-06-28 |
| **Platforms** | Node.js addon (napi-rs); WebAssembly not supported; also a Rust crate (magic_string) |
| **Install** | npm install @napi-rs/magic-string |
| **Links** | [repository](https://github.com/h-a-n-a/magic-string-rs) · [documentation](https://www.npmjs.com/package/@napi-rs/magic-string) · [benchmark](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md) |

## Verdict

The Rust port about doubles throughput on plain edits (overwrite, prepend/append, banner + toString), but loses on what bundlers lean on most: high-resolution source maps run at about half magic-string's speed and decoded maps are level, which the README attributes to the overhead of reproducing the API across Node-API.

**Why tier C:** First-party benny output with the Apple M1 machine stated; no Node.js version, and the numbers are from 2022.

## Use it when

- You do many edits and toString() calls without generating high-resolution source maps

## Skip it when

- You generate hires source maps, as bundlers and Vite plugins do: magic-string was about 2x faster there
- You need move, indent, clone, slice or snip, which the port doesn't implement
- You need a maintained dependency: the last npm release is from December 2021

## How it is fast

Edits are recorded as chunks in Rust and the string is rebuilt natively, so edit-heavy operations avoid JavaScript string concatenation. Source maps have to be built in Rust and then handed back across Node-API as JavaScript objects or strings; the README says that reproducing the generateMap API in Node carries a huge overhead, which is why hires maps come out slower.

## What it costs

- A native addon per platform and no browser build
- An incomplete API surface

## Problems with the evidence

- Measured against the magic-string of 2021-2022; magic-string has had many releases and performance work since
- No Node.js version; microbenchmarks on a tiny input
- Several MagicString APIs are missing, so it isn't a drop-in replacement

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> MagicString port for Node and modern browsers, also, for rust, of course.
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Model Name:	MacBook Pro Model Identifier:	MacBookPro17,1 Chip:	Apple M1
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "overwrite" suite... Progress: 100%    MagicString:     238 584 ops/s, ±0.34%   | slowest, 50.7% slower    MagicStringRust:     483 950 ops/s, ±2.13%   | fastest
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "prepend|append" suite... Progress: 100%    MagicString:     290 244 ops/s, ±1.35%   | slowest, 48.35% slower    MagicStringRust:     561 981 ops/s, ±6.71%   | fastest
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "add banner#toString" suite... Progress: 100%    MagicString:     301 467 ops/s, ±0.29%   | slowest, 37.66% slower    MagicStringRust:     483 586 ops/s, ±5.50%   | fastest
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "add banner#generateDecodedMap" suite... Progress: 100%    MagicString:     233 702 ops/s, ±0.76%   | fastest    MagicStringRust:     229 899 ops/s, ±2.68%   | slowest, 1.63% slower
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "add banner#generateMapHires" suite... Progress: 100%    MagicString:     177 783 ops/s, ±1.84%   | fastest    MagicStringRust:     90 780 ops/s, ±1.00%    | slowest, 48.94% slower
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "add banner#generateMapHires.toString" suite... Progress: 100%    MagicString:     157 685 ops/s, ±0.18%   | fastest    MagicStringRust:     95 510 ops/s, ±1.00%    | slowest, 39.43% slower
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> Running "add banner#generateMap.toUrl" suite... Progress: 100%    MagicString:     182 161 ops/s, ±0.65%   | slowest, 25.04% slower    MagicStringRust:     243 019 ops/s, ±0.98%   | fastest
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

> generateMap: Note that there is a huge overhead for rust for implementing the same API in Node
>
> — [github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8…](https://github.com/h-a-n-a/magic-string-rs/blob/ed8e9933c3f69967ad8f991c7d8930e083e38fb9/README.md)

</details>
