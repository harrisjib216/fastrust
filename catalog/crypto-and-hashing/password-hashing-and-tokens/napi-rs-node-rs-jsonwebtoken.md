# @node-rs/jsonwebtoken (JWT signing and verification for Node.js, against jsonwebtoken)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Node.js binding of the Rust jsonwebtoken crate; its HS256 benchmark signs and verifies 4.7x-5.1x faster than auth0's jsonwebtoken when both are called synchronously.

| | |
|---|---|
| **Beats** | jsonwebtoken 9 (auth0's pure-JavaScript package over node:crypto), the default JWT library for Node.js |
| **Claimed result** | tinybench on an Apple M3 Max, HMAC-signed token: sign 327,344 ops/s (sync) and 91,244 ops/s (async) against jsonwebtoken's 70,192 (sync) and 59,972 (callback); verify 299,184 ops/s (sync) and 99,215 (async) against 58,633 and 53,938. That is 4.7x and 1.5x for signing and 5.1x and 1.8x for verifying (derived from page data) |
| **Workload** | Signing a small JWT (nested claims object, one-day exp) with a 32-character HMAC secret, and verifying a token signed by jsonwebtoken, one call at a time |
| **Metric** | operations per second (tinybench) |
| **Hardware** | Apple M3 Max (16 cores), Mac15,9 |
| **OS** | macOS 15.0.1 Sequoia |
| **Toolchain** | @node-rs/jsonwebtoken 0.5.7, jsonwebtoken ^9.0.2, tinybench; Node.js version not stated |
| **Measured** | 2024-10-27 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/jsonwebtoken |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/jsonwebtoken) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md) |

## Verdict

In the project's own HS256 run on an Apple M3 Max, the synchronous Rust calls signed 4.7x and verified 5.1x as many tokens per second as jsonwebtoken's synchronous calls, and the thread-pool async calls were 1.5x and 1.8x faster than jsonwebtoken's callback API. First-party and from October 2024, but the margins are wide.

**Why tier B:** First-party tinybench run (Apple M3 Max, HS256 only) plus an independent run by a competing JWT library (fast-jwt, mitata, Apple M1 Pro, Node 24.14.1) that tests the same sign and verify calls against jsonwebtoken; the independent run shows far smaller margins than the first-party one.

## Use it when

- An API gateway or auth service signs or verifies JWTs on every request and the work shows up in CPU profiles
- You can call the synchronous functions; for small HS256 tokens they are about 3.5x faster than the package's own async variants

## Skip it when

- You need jsonwebtoken's exact option surface or error types; the API is different
- You need JWE or browser support; jose covers more of the JOSE family in pure JavaScript

## How it is fast

Claims are serialized, base64url-encoded and HMAC'd in one native call through the Rust jsonwebtoken crate (ring at the time of the benchmark, RustCrypto backends now), so the JavaScript side pays one boundary crossing instead of jsonwebtoken's per-step JavaScript work: option validation, JSON and base64 handling, and a node:crypto Hmac object per token. The async variants move the work to the libuv thread pool, which adds scheduling overhead that eats most of the gain for tokens this small.

## What it costs

- A native addon per platform instead of pure JavaScript
- A different API from jsonwebtoken (Header/claims objects, Algorithm enums), so it is not a drop-in replacement

## Problems with the evidence

- Only HS256 with a single small payload is measured; RSA and ECDSA verification, where node:crypto's OpenSSL does the heavy lifting on both sides, are not
- Numbers are from October 2024 (package 0.5.7) with no Node.js version recorded
- jsonwebtoken's 'async' path is its callback API, which does the same synchronous work; the Rust async path really runs on the thread pool and is slower than its own sync path
- A competing library's mitata run (fast-jwt benchmarks, December 2026, Apple M1 Pro, Node 24.14.1, @node-rs/jsonwebtoken ^0.5.9) found much smaller HS256 margins: synchronous signing 2.99 µs against jsonwebtoken's 3.46 µs (about 1.16x) and verifying 3.22 µs against 4.13 µs (about 1.28x), its async signing at 11.44 µs was slower than jsonwebtoken, and RS512 verification was about 1.3x slower (77.02 µs against 59.27 µs) (ratios derived from page data)

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> 🚀 Fastest jsonwebtoken in Node.js
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

> CPU         -  Apple M3 Max (16)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

> │ 0       │ '@node-rs/jsonwebtoken'      │ '91,244'  │ 10959.520789952572 │ '±0.26%' │ 45623   │ │ 1       │ '@node-rs/jsonwebtoken sync' │ '327,344' │ 3054.88582722852   │ '±0.27%' │ 163673  │ │ 2       │ 'jsonwebtoken'               │ '59,972'  │ 16674.345716476044 │ '±1.26%' │ 29987   │ │ 3       │ 'jsonwebtoken sync'          │ '70,192'  │ 14246.519901985555 │ '±1.50%' │ 35097   │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

> │ 0       │ '@node-rs/jsonwebtoken'      │ '99,215'  │ 10079.106313498452 │ '±0.20%' │ 49608   │ │ 1       │ '@node-rs/jsonwebtoken sync' │ '299,184' │ 3342.421242972733  │ '±0.23%' │ 149593  │ │ 2       │ 'jsonwebtoken'               │ '53,938'  │ 18539.495365223007 │ '±1.51%' │ 26970   │ │ 3       │ 'jsonwebtoken sync'          │ '58,633'  │ 17055.03492853964  │ '±1.27%' │ 29317   │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

> "jsonwebtoken": "^9.0.2",
>
> — [github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94…](https://github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94ae7b2/packages/jsonwebtoken/package.json)

> const secretKey = 'qwertyuiopasdfghjklzxcvbnm123456'
>
> — [github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94…](https://github.com/napi-rs/node-rs/blob/ef96dda6e43208e8b54bce166f0c27eea94ae7b2/packages/jsonwebtoken/benchmark/jsonwebtoken.ts)

> cpu: Apple M1 Pro
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> runtime: node 24.14.1 (arm64-darwin)
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> HS256 - jsonwebtoken (sync)             3.46 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> HS256 - @node-rs/jsonwebtoken (sync)    2.99 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> HS256 - @node-rs/jsonwebtoken (async)  11.44 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> HS256 - jsonwebtoken (sync)             4.13 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> HS256 - @node-rs/jsonwebtoken (sync)    3.22 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> RS512 - jsonwebtoken (sync)            59.27 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> RS512 - @node-rs/jsonwebtoken (sync)   77.02 µs/iter
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/benchmarks/README.md)

> "@node-rs/jsonwebtoken": "^0.5.9",
>
> — [github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a…](https://github.com/nearform/fast-jwt/blob/99c6882111abc14fa138c43b27244a48a00d2e00/package.json)

</details>
