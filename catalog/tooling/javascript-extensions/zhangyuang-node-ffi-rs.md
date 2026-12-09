# ffi-rs (foreign function calls from Node.js in Rust, against ffi-napi)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust (napi-rs + libffi) foreign function interface for Node.js that replaces the unmaintained ffi-napi and ran 157x more calls per second in its README benchmark.

| | |
|---|---|
| **Beats** | ffi-napi (node-ffi-napi, the N-API port of node-ffi with ref-napi) |
| **Claimed result** | benny suite calling sum, concatenateStrings and atoi through each library: ffi-rs 318 467 ops/s against ffi-napi 2 028 ops/s, which the README reports as 99.24% slower; that is about 157x (derived from page data) |
| **Workload** | One round of three C calls (int sum, string concatenation, atoi) per operation |
| **Metric** | operations per second (benny) |
| **Measured** | 2024-04-04 |
| **Last commit** | 2026-08-09 |
| **Platforms** | Node.js addon with prebuilt binaries for macOS, Linux (glibc and musl, x64, arm64, armv7), Windows and Android |
| **Install** | npm install ffi-rs |
| **Links** | [repository](https://github.com/zhangyuang/node-ffi-rs) · [documentation](https://www.npmjs.com/package/ffi-rs) · [benchmark](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/README.md) |

## Verdict

The README's benny run shows ffi-rs completing about 157 times as many call rounds per second as ffi-napi, a gap large enough that the missing hardware details don't change the conclusion. It says nothing about koffi, the other maintained FFI for Node.js.

**Why tier C:** First-party benny output with the script in the repository, but no hardware, OS or Node.js version.

## Use it when

- You call into C or Rust shared libraries from Node.js and are on ffi-napi or node-ffi
- You want FFI without writing a C++ addon

## Skip it when

- You haven't compared it with koffi, which the README doesn't benchmark
- You need the browser or a runtime without native addons

## How it is fast

Arguments are described with a flat DataType enum and converted in Rust before a libffi call, so each call is one Node-API crossing. ffi-napi builds every call through ref-napi type objects and JavaScript-side marshalling of Buffers, which costs far more than the C function itself for calls this small.

## What it costs

- Calls are described at runtime with DataType values rather than with declared signatures
- A native addon per platform

## Problems with the evidence

- No hardware, OS or Node.js version is given, and the table was last updated in April 2024
- The baseline ffi-napi is unmaintained; koffi, the other actively maintained option, isn't measured
- One micro-workload of tiny calls

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> is a high-performance module with small binary size written in Rust and N-API that provides FFI (Foreign Function Interface) features for Node.js.
>
> — [github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa…](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/README.md)

> The node-ffi module has been unmaintained for several years and is no longer usable, so ffi-rs was developed to fill that void.
>
> — [github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa…](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/README.md)

> ffi-napi:     2 028 ops/s, ±4.87%     | slowest, 99.24% slower    ffi-rs:     318 467 ops/s, ±0.17%   | fastest
>
> — [github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa…](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/README.md)

> 'sum': ['int', ['int', 'int']],   concatenateStrings: ['string', ['string', 'string']],
>
> — [github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa…](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/bench/bench.js)

> libffi = { version = "5.1.0" }
>
> — [github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa…](https://github.com/zhangyuang/node-ffi-rs/blob/d93e1748d68f5f688e9d57cb8efa8e4007ac29f4/Cargo.toml)

</details>
