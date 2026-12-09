# OxyJWT (JWT/JWS library for Python with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust-backed JWT library for Python, several times faster than PyJWT on HMAC tokens, though less than its README table suggests.

| | |
|---|---|
| **Beats** | PyJWT (also Authlib and python-jose) |
| **Claimed result** | README table (ops/sec): HS256 encode 597,012 vs PyJWT 55,928 (~10.7×), HS256 decode 431,802 vs 30,455 (~14.2×), EdDSA decode 24,858 vs 7,814, RS256 decode 45,293 vs 14,023. Benchmark page reference ratios for HS256: encode ~4×, decode ~3×; README feature list: up to 4× encode and 3.3× decode |
| **Workload** | Encoding and decoding JWTs with HS256, RS256, ES256 and EdDSA through each library's Python API |
| **Metric** | median operations per second |
| **Hardware** | 'modern Linux hardware' / 'a typical Linux dev machine' (not specified) |
| **OS** | Linux |
| **Toolchain** | maturin develop --release; fat LTO; versions not stated |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython 3.10+ wheels for major platforms |
| **Install** | pip install oxyjwt |
| **Links** | [repository](https://github.com/QueryaHub/OxyJWT) · [documentation](https://pypi.org/project/oxyjwt/) · [benchmark](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/README.md#-performance-benchmarks) |

## Verdict

The README's table shows HS256 encode 10.7x and decode 14.2x faster than PyJWT, but the project's own benchmark page gives reference ratios of about 4x and 3x for the same HS256 operations, the README's feature list says 'up to 4x', and the page notes the headline table used a key mode that favours OxyJWT on RSA. A 3-4x gain on HMAC tokens is the defensible figure.

**Why tier C:** First-party; the comparison script and CI workflow are public, but the README table says only 'modern Linux hardware' with no CPU, Python or PyJWT version, and its ratios disagree with the benchmark page.

## Use it when

- Services that sign or verify many HS256 or EdDSA tokens per second in Python

## Skip it when

- Token handling is a negligible share of request time, as it is in most web apps
- You need PyJWT's exact API surface and plugin ecosystem

## How it is fast

Token parsing, base64url, JSON and signature work happen in one Rust pass with aws-lc-rs cryptography, and keys can be parsed once into EncodingKey/DecodingKey objects instead of on every call.

## What it costs

- Young library compared with PyJWT
- Native wheels; some Linux aarch64 wheels use a different crypto backend

## Problems with the evidence

- README table (10.7x/14.2x) and the benchmark page (~4x/~3x) disagree for the same HS256 operations
- Asymmetric rows in the README were measured in 'pem' mode, where competitors may parse the PEM key on every call
- No hardware or versions for the README table

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Up to **4× faster** encoding and **3.3× faster** decoding than PyJWT for HS256 and EdDSA.
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/README.md)

> Measured on modern Linux hardware comparing median operations per second (`ops/sec`) across libraries (higher is better):
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/README.md)

> | **HS256** | **Encode** | **597,012** | 55,928 | 51,148 | 66,961 | **~10.7× faster** 🚀 | | **HS256** | **Decode** | **431,802** | 30,455 | 49,712 | 33,159 | **~14.2× faster** 🚀 |
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/README.md)

> | **EdDSA** | **Decode** | **24,858** | 7,814 | 7,398 | *N/A* | **~3.2× faster** 🚀 | | **RS256** | **Decode** | **45,293** | 14,023 | 18,609 | 16,642 | **~3.2× faster** 🚀 |
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/README.md)

> | encode | ~700k+ | ~175k+ | ~4× | | decode | ~450k+ | ~140k+ | ~3× |
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/docs-site/docs/benchmarks.md)

> The headline table in the root README was measured with defaults that favor OxyJWT on RSA unless noted otherwise.
>
> — [github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8dec…](https://github.com/QueryaHub/OxyJWT/blob/05129231d7fdd10472a6d4485ffb6e8decadeeaf/docs-site/docs/benchmarks.md)

</details>
