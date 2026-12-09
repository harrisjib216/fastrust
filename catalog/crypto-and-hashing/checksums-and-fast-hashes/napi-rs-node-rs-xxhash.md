# @node-rs/xxhash (xxHash for Node.js, against xxhashjs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Node.js binding of xxhash-rust (XXH32, XXH64, XXH3); 7.5x-528x faster than pure-JavaScript xxhashjs in its own benchmark, and only 5-16% ahead of an older C++ addon.

| | |
|---|---|
| **Beats** | xxhashjs 0.2.2, the pure-JavaScript xxHash package; also the xxhash 0.3.0 C++ addon and webpack's WebAssembly xxhash64 |
| **Claimed result** | tinybench on an Apple M3 Max, one-shot hash of a yarn.lock file: XXH32 20,146 ops/s against 17,348 for the xxhash C++ addon and 2,697 for xxhashjs; XXH64 50,159 ops/s against 47,980 (C++ addon), 33,916 (webpack Wasm) and 95 (xxhashjs). That is 7.5x and 528x over xxhashjs, 1.16x and 1.05x over the C++ addon (derived from page data). Streaming update/digest: XXH32 17,111 vs 2,738, XXH64 46,603 vs 34,681 (Wasm) and 96 (xxhashjs) |
| **Workload** | Hashing the repository's yarn.lock file (size not stated) with seed 0, one-shot and through the streaming update/digest API |
| **Metric** | operations per second (tinybench) |
| **Hardware** | Apple M3 Max (16 cores), Mac15,9 |
| **OS** | macOS 15.0.1 Sequoia |
| **Toolchain** | @node-rs/xxhash 1.7.4 (xxhash-rust 0.8), xxhash ^0.3.0, xxhashjs ^0.2.2, webpack's xxhash64 Wasm; Node.js version not stated |
| **Measured** | 2024-10-27 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/xxhash |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/xxhash) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md) |

## Verdict

Hashing one file in the project's October 2024 run, the Rust binding did 7.5x the XXH32 throughput of pure-JavaScript xxhashjs and 528x its XXH64 throughput (xxhashjs emulates 64-bit arithmetic). Against other native code the lead is small: 1.16x and 1.05x over the old C++ addon, 1.48x over webpack's Wasm XXH64. 'Fastest' holds in that run, narrowly.

**Why tier C:** First-party tinybench run with the script in the repository and the machine stated (Apple M3 Max, macOS 15.0.1); no Node.js version, one input file of unstated size, and the published table predates the current script.

## Use it when

- You hash large buffers with xxHash in Node.js and currently use xxhashjs or another pure-JavaScript port
- You need XXH3/XXH128 in Node.js with prebuilt binaries

## Skip it when

- You only need a fast non-cryptographic hash and don't need xxHash compatibility: node:crypto's hash() with a native algorithm, or a Wasm build, avoid a native dependency
- You run in browsers without WASI thread support; hash-wasm or webpack's Wasm XXH64 are within 1.5x

## How it is fast

xxhash-rust computes the hash in native code over the Buffer's bytes in place, using 64-bit multiplies and SIMD where XXH3 allows. xxhashjs implements the same arithmetic on JavaScript numbers through a UINT32/UINT64 emulation library that allocates objects per step, which is why its XXH64 is two orders of magnitude slower than its XXH32. Against another native implementation the only difference left is call overhead.

## What it costs

- A native addon per platform instead of pure JavaScript
- Results are returned as number or BigInt (64-bit), which some callers must convert

## Problems with the evidence

- The xxhash 0.3.0 C++ addon in the table is long unmaintained; the current benchmark script uses xxhash-addon instead and has not published results
- The input file's size is not stated and changes with the repository's yarn.lock
- Numbers are from October 2024 with no Node.js version recorded

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> CPU         -  Apple M3 Max (16)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md)

> │ 0       │ '@node-rs/xxhash h32' │ '20,146' │ 49637.20101250711 │ '±0.20%' │ 10074   │ │ 1       │ 'xxhash c++'          │ '17,348' │ 57642.4387319887  │ '±0.19%' │ 8675    │ │ 2       │ 'xxhashjs h32'        │ '2,697'  │ 370657.902149741  │ '±0.24%' │ 1349    │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md)

> │ 0       │ '@node-rs/xxhash h32' │ '17,111' │ 58440.61746142987  │ '±0.20%' │ 8556    │ │ 1       │ 'xxhashjs h32'        │ '2,738'  │ 365160.82262773765 │ '±0.19%' │ 1370    │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md)

> │ 0       │ '@node-rs/xxhash 64' │ '50,159' │ 19936.33995215147  │ '±0.11%' │ 25080   │ │ 1       │ 'xxhash C++'         │ '47,980' │ 20841.790588135264 │ '±0.17%' │ 23991   │ │ 2       │ 'wasm'               │ '33,916' │ 29484.03756117805  │ '±0.21%' │ 16959   │ │ 3       │ 'xxhashjs h64'       │ '95'     │ 10431058.97916674  │ '±0.57%' │ 48      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md)

> │ 0       │ '@node-rs/xxhash 64' │ '46,603' │ 21457.79825765685  │ '±0.20%' │ 23302   │ │ 1       │ 'wasm'               │ '34,681' │ 28834.205985814675 │ '±0.19%' │ 17341   │ │ 2       │ 'xxhashjs h64'       │ '96'     │ 10411336.75510195  │ '±0.73%' │ 49      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/README.md)

> "xxhash": "^0.3.0",     "xxhashjs": "^0.2.2"
>
> — [github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94…](https://github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94ae7b2/packages/xxhash/package.json)

> const FX = readFileSync(join(fileURLToPath(import.meta.url), '..', '..', '..', '..', 'yarn.lock'))
>
> — [github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94…](https://github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94ae7b2/packages/xxhash/benchmark/xxhash.ts)

> import xxhashAddon from 'xxhash-addon'
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/xxhash/benchmark/xxhash.ts)

</details>
