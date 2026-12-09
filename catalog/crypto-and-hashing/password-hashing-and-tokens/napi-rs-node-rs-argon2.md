# @node-rs/argon2 (Argon2 for Node.js, against node-argon2 and node:crypto)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Node.js binding of the SIMD argon2-rust crate that hashed Argon2id 1.5x-2.0x faster than node-argon2 and Node.js's built-in crypto.argon2 at identical parameters.

| | |
|---|---|
| **Beats** | argon2 0.45 (node-argon2, the C reference implementation through node-gyp) and node:crypto's argon2() (added in Node.js 24.7.0) |
| **Claimed result** | Apple M5 Max, Node 24, median ms per raw Argon2id hash (async): m=19456 KiB t=2 p=1 7.58 vs node-argon2 15.41 and node:crypto 13.05; m=65536 KiB t=3 p=1 49.35 vs 84.57 and 71.71; m=65536 KiB t=3 p=4 13.62 vs 22.54 and 20.83. That is 2.03x, 1.71x and 1.65x over node-argon2 and 1.72x, 1.45x and 1.53x over node:crypto (derived from page data). Pure JS/Wasm at m=19456: hash-wasm 19.79, @noble/hashes 86.14 |
| **Workload** | Raw Argon2id v19 key derivation with a fixed password, 16-byte salt and 32-byte tag at three m/t/p settings, async calls, native implementations interleaved |
| **Metric** | median milliseconds per hash |
| **Hardware** | Apple M5 Max |
| **OS** | macOS (arm64) |
| **Toolchain** | Node 24; @node-rs/argon2 on argon2-rust 1.1.0; argon2 (node-argon2) ^0.45.1; node:crypto argon2; tinybench |
| **Measured** | 2026-08-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/argon2 |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/argon2) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md) |

## Verdict

With identical Argon2id parameters, salt and tag length, the argon2-rust binding took 7.58 ms per OWASP-sized hash against 15.41 ms for node-argon2 and 13.05 ms for node:crypto, and stayed 1.5x-2.0x ahead of both at 64 MiB with one and four lanes. A pure-Wasm hash-wasm run was 2.6x slower still.

**Why tier A:** First-party, but the benchmark script is in the repository, the parameters and tag are pinned and asserted equal, and hardware, Node.js major version and crate version are stated.

## Use it when

- You hash passwords with Argon2id in Node.js and want lower login latency or more headroom at the same parameters
- You want Argon2 without node-gyp and with a small install (476K vs 3.7M)

## Skip it when

- You can't add a native dependency and are on Node.js 24.7+: node:crypto's argon2() was within 1.2x-1.7x
- You compare defaults rather than parameters: @node-rs/argon2 defaults to m=19456,t=2,p=1 while node-argon2 defaults to m=65536,t=3,p=4

## How it is fast

argon2-rust dispatches its block-fill kernel at run time to AVX-512, AVX2, SSE2 or NEON code with the BlaMka rounds fully unrolled, prefetches reference blocks, and runs lanes on a persistent worker pool instead of spawning threads per pass. node-argon2 ships the C reference implementation and node:crypto uses OpenSSL's Argon2, which do the same memory-hard work with less specialised kernels and per-call thread setup.

## What it costs

- A native addon per platform; the Wasm fallback needs WASI threads in browsers

## Problems with the evidence

- Measured on one Apple M5 Max; x86-64 numbers are not published here
- Node.js minor version and the node-argon2 resolved version are not recorded beyond 'Node 24' and ^0.45.1
- Faster password hashing also helps an attacker with the same hardware; pick parameters by target latency, not by default

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> - Faster than node-argon2 and `node:crypto.argon2` at the same m/t/p (see Benchmarks).
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> This bench pins the same password, salt, Argon2id v=19, m, t, p, and 32-byte tag. Only the **raw** KDF is timed. The tag is asserted equal on every run.
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> Apple M5 Max / arm64 / Node 24 / [argon2-rust 1.1.0](https://crates.io/crates/argon2-rust). Median ms.
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> | m=19456 KiB, t=2, p=1 |        **7.58** |       15.41 |       13.05 | | m=65536 KiB, t=3, p=1 |       **49.35** |       84.57 |       71.71 | | m=65536 KiB, t=3, p=4 |       **13.62** |       22.54 |       20.83 |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> | m=19456 KiB, t=2, p=1 |     19.79 |         86.14 |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> Smaller file size after npm installation(476K vs [node-argon2](https://github.com/ranisalt/node-argon2) 3.7M).
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> `@node-rs/argon2` defaults to `m=19456,t=2,p=1`; `argon2` (node-argon2) defaults to `m=65536,t=3,p=4`.
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/README.md)

> "argon2": "^0.45.1",
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/package.json)

> import { argon2, argon2Sync } from 'node:crypto'
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/argon2/benchmark/argon2.ts)

> crypto.argon2(algorithm, parameters, callback) # Added in: v24.7.0
>
> — [nodejs.org/api/crypto.html](https://nodejs.org/api/crypto.html)

</details>
