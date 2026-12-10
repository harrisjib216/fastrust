# @carbonteq/jwt (Node.js JWT via the Rust jsonwebtoken crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (napi-rs bindings) with a TypeScript API` · `MIT` · 🟡 stale

> Node.js JWT sign/verify backed by Rust's jsonwebtoken crate; about 2-4x the fastest JS libraries for HS256 verify, while its 100x+ lead over jsonwebtoken rests on an outlier baseline.

| | |
|---|---|
| **Beats** | jsonwebtoken 9.0.2 (auth0, the default Node.js JWT package), with jose 5 and fast-jwt 4.0.2 also measured; HS256, one small payload |
| **Claimed result** | Benchmark.js on an i7-10750H, HMAC-signed token. Sign ops/sec: jsonwebtoken 1,982; jose 55,908; fast-jwt 52,656; @carbonteq/jwt 362,540. Verify ops/sec: jsonwebtoken 2,110; jose 54,067; fast-jwt 108,051; fast-jwt with cache 221,852; @carbonteq/jwt 233,830; @carbonteq/jwt with cache 440,433. (About 2.2x fast-jwt and 4.3x jose for uncached verify, 183x and 111x jsonwebtoken for sign and verify, are ratios derived from page data.) napi-rs's run of jsonwebtoken sync sign on an M3 Max: 70,192 |
| **Workload** | Sign and verify an HS256 token for the payload { userId: 'abc123' } with a 28-character string secret, in a Benchmark.js suite with at least 100 samples per library. |
| **Metric** | throughput |
| **Hardware** | Intel Core i7-10750H (6 cores, 12 threads), 16 GB RAM |
| **OS** | Ubuntu 22.04 |
| **Toolchain** | napi-rs 2 cdylib with lto = true over jsonwebtoken 9.3.0 (Rust); Node.js version not stated |
| **Measured** | 2024-08 |
| **Last commit** | 2024-08-02 |
| **Platforms** | Node.js on the prebuilt napi targets (Linux, macOS, Windows) |
| **Install** | npm install @carbonteq/jwt (0.5.2) |
| **Links** | [repository](https://github.com/carbonteq/jwt) · [documentation](https://www.npmjs.com/package/@carbonteq/jwt) · [benchmark](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md) |

## Verdict

Against the fastest JavaScript libraries the result is modest and plausible: uncached HS256 verification at 233,830 ops/s against fast-jwt's 108,051 and jose's 54,067 (2.2x and 4.3x). The eye-catching ~110-180x over jsonwebtoken rests on a baseline of 1,982 sign and 2,110 verify ops/s, while napi-rs's benchmark of the same jsonwebtoken ^9.0.2 with a string HMAC secret recorded 70,192 sign ops/s on an M3 Max, a 35x gap that hardware does not explain. The signing comparison also rebuilds fast-jwt's signer inside the timed loop, and the 440,433 ops/s 'withCache' figure re-verifies one token that its cache has already seen.

**Why tier C:** First-party, with the machine and Benchmark.js scripts in the repository, but no Node.js version, numbers from mid-2024, and the jsonwebtoken baseline is far out of line with another published run of the same package.

## Use it when

- HS256 verification is a measurable share of request cost in a Node.js service
- The same tokens are verified many times within their lifetime, where the claims cache helps

## Skip it when

- You need the broad algorithm and JWK support of jose
- You want an actively maintained package: the last commit is from August 2024

## How it is fast

Signing and verification run in Rust's jsonwebtoken crate (HMAC through ring) behind a napi-rs binding, with the key prepared once in a JwtClient instead of per call; an optional mini-moka cache returns already-verified claims for repeated tokens without re-checking the signature.

## What it costs

- A native addon per platform instead of pure JavaScript
- The claims cache keeps verified tokens for its TTL, so revocation needs invalidate_cache

## Problems with the evidence

- jsonwebtoken's 1,982 sign ops/s here is about 35x below napi-rs's measurement of the same package version (70,192 on an M3 Max), so the jsonwebtoken multiples should not be trusted
- The signing benchmark calls fastJwt.createSigner inside the timed function, so fast-jwt pays key setup on every iteration while @carbonteq/jwt reuses a prebuilt client
- The cached verify figure measures cache hits on a single token
- Only HS256 with one small payload; no RSA or ECDSA, and no Node.js version recorded

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> merely to check whether this package is performant enough or not
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> OS: Ubuntu 22.04
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> Processor: Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz - Threads: 6 * 2
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> jsonwebtoken x 1,982 ops/sec ±0.57% (189 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> jose x 55,908 ops/sec ±0.78% (177 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> fast-jwt x 52,656 ops/sec ±0.59% (186 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> @carbonteq/jwt x 362,540 ops/sec ±0.35% (192 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> jsonwebtoken x 2,110 ops/sec ±0.95% (186 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> jose x 54,067 ops/sec ±0.35% (182 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> fast-jwt x 108,051 ops/sec ±0.65% (187 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> fast-jwt#withCache x 221,852 ops/sec ±1.00% (185 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> @carbonteq/jwt x 233,830 ops/sec ±3.21% (181 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> @carbonteq/jwt#withCache x 440,433 ops/sec ±9.85% (172 runs sampled)
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/README.md)

> const signer = fastJwt.createSigner({ key: secret });       signer(payload);
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/bench/sign.mjs)

> jwt.sign(payload, secret);
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/bench/sign.mjs)

> const cacheClient = new JwtCacheClient(secret, expires_in, 2);
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/bench/verify.mjs)

> jsonwebtoken = "9.3.0"
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/Cargo.toml)

> "jsonwebtoken": "^9.0.2",
>
> — [github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6…](https://github.com/carbonteq/jwt/blob/5e852144cda01d48941a33b89cece8ff662a6840/package.json)

> CPU         -  Apple M3 Max (16)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

> │ 3       │ 'jsonwebtoken sync'          │ '70,192'  │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jsonwebtoken/README.md)

</details>
