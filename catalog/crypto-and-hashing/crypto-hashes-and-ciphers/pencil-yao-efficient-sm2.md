# efficient-sm2 (SM2 signatures)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> SM2 sign/verify 2x and 4.8x faster than libsm; not compared with RustCrypto's sm2.

| | |
|---|---|
| **Beats** | libsm 0.6 (the citahub SM2/SM3/SM4 crate) |
| **Claimed result** | sign 52,532 ns vs libsm 105,183 ns (2.0x, derived from page data); sign without SM3 27,474 ns vs 82,389 ns (3.0x, derived from page data); verify 117,975 ns vs 562,687 ns (4.8x, derived from page data) |
| **Workload** | SM2 sign and verify on the sm2p256 curve with a fixed key; efficient-sm2 hashes a 128-byte message, libsm 'hello world' |
| **Metric** | time per operation (libtest bench) |
| **Toolchain** | nightly (cargo +nightly bench) |
| **Measured** | 2024-07 |
| **Last commit** | 2026-05-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add efficient-sm2 |
| **Links** | [repository](https://github.com/Pencil-Yao/efficient-sm2) · [documentation](https://docs.rs/efficient-sm2) · [benchmark](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md) |

## Verdict

The July 2024 README run has efficient-sm2 signing in 52.5 microseconds against libsm's 105.2 and verifying in 118.0 against 562.7, about 2x and 4.8x, even though its benchmark hashes a 128-byte message to libsm's 11 bytes. The README says it beats 'other sm2' libraries, but libsm is the only one measured. The RustCrypto sm2 crate, which reached 0.14.0 in October 2026, is not compared, and the hardware is not stated.

**Why tier C:** First-party libtest benchmarks in the source tree; no hardware or toolchain beyond nightly.

## Use it when

- You need SM2 signatures and currently use libsm

## Skip it when

- You are on RustCrypto's sm2 crate: no comparison exists
- You need SM2 encryption or key exchange: the public API covers key pairs, signing and verification

## How it is fast

Montgomery-form field arithmetic on 64-bit limbs in Jacobian coordinates, with a precomputed base-point table for signing and windowed point multiplication for verification.

## What it costs

- Signature-only public API
- Still depends on libsm, which it calls for the SM3 message digest

## Problems with the evidence

- Only libsm is compared
- Messages differ in length between the two sides (favours libsm)
- No hardware stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> this repo is pure rust to achieve sm2 signing/verification algorithm, and it's performance better than other sm2
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::es_sign_bench                ... bench:      52,532 ns/iter (+/- 730)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::es_sign_without_sm3_bench    ... bench:      27,474 ns/iter (+/- 336)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::es_verify_bench              ... bench:     117,975 ns/iter (+/- 992)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::libsm_sign_bench             ... bench:     105,183 ns/iter (+/- 1,347)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::libsm_sign_without_sm3_bench ... bench:      82,389 ns/iter (+/- 1,235)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> test ec::signing::sign_bench::libsm_verify_bench           ... bench:     562,687 ns/iter (+/- 43,833)
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/README.md)

> let test_word = b"hello world";         let ctx = libsm::sm2::signature::SigCtx::new();
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/src/ec/signing.rs)

> libsm = "0.6"
>
> — [github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fb…](https://github.com/Pencil-Yao/efficient-sm2/blob/e9a0dbd74280ed4fb7b714e0fbe5d3560044fb89/Cargo.toml)

</details>
