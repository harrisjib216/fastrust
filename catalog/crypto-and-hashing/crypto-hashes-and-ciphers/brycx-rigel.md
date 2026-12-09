# rigel (HMAC-SHA512)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Minimal HMAC-SHA512 whose 2018 key-setup trick beat RustCrypto by about 23%, until the same trick was upstreamed into the hmac crate and the gap shrank to about 4%.

| | |
|---|---|
| **Beats** | RustCrypto hmac with sha2 (also ring and orion) |
| **Claimed result** | Old benchmarks (from 09-08-2018): rigel_one_shot 2,093 ns/iter vs RustCrypto 2,727 ns and ring 3,357 ns; new benchmarks (from 31-01-2019): rigel_one_shot 2,077 ns vs RustCrypto 2,168 ns, orion 2,207 ns, ring 1,463 ns |
| **Workload** | HMAC-SHA512 with a fresh key and a single message (key setup plus one input), one-shot API |
| **Metric** | ns/iter (libtest bench) |
| **Hardware** | MacBook Air, 1.6 GHz Intel Core i5, 4 GB |
| **OS** | macOS |
| **Toolchain** | Rust nightly |
| **Measured** | 2019-01-31 |
| **Last commit** | 2019-02-01 |
| **Platforms** | no_std targets; nightly Rust |
| **Install** | Not installable: every crates.io version is yanked |
| **Links** | [repository](https://github.com/brycx/rigel) · [benchmark](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html) |

## Verdict

In August 2018 rigel's key-setup precomputation made one-shot HMAC-SHA512 2,093 ns against RustCrypto's 2,727 ns. The author then upstreamed the idea into RustCrypto hmac 0.6.3 and ring adopted similar changes; on the same laptop in January 2019 RustCrypto took 2,168 ns against rigel's 2,077 ns and ring 1,463 ns. Every rigel release is now yanked.

**Why tier C:** First-party libtest benchmarks with the laptop stated; no rustc version; the author documents the default catching up.

## Skip it when

- Any use: releases are yanked and RustCrypto hmac includes the optimization
- You reuse a key for many messages: the author says RustCrypto, ring and orion outperform rigel there

## How it is fast

Builds K XOR ipad directly in one fixed array pre-filled with 0x36 and derives K XOR opad from it with a single XOR by 0x6A, avoiding separate padding and allocation steps during key setup.

## What it costs

- Required nightly Rust

## Problems with the evidence

- Benchmarks focus on key setup with one message per key
- No audit; author marks it use at own risk

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> The old benchmarks (from 09-08-2018) were as follows:
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> The new benchmarks (from 31-01-2019) are as follows:
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> test RustCrypto ... bench: 2,727 ns/iter (+/- 91)
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> test rigel_one_shot ... bench: 2,093 ns/iter (+/- 42)
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> test ring ... bench: 3,357 ns/iter (+/- 96)
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> I’ve integrated some of the key setup ideas into RustCrypto, which made it into the 0.6.3 release of the hmac crate.
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> they are focused on benchmarking the key setup steps of HMAC
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> RustCrypto, ring, and orion will outperform rigel on that matter.
>
> — [hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html](https://hybridkey.me/2018/08/06/hmac-and-precomputation-optimization.html)

> test RustCrypto     ... bench:       2,168 ns/iter (+/- 141)
>
> — [github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c07…](https://github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c079/README.md)

> test orion          ... bench:       2,207 ns/iter (+/- 52)
>
> — [github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c07…](https://github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c079/README.md)

> test rigel_one_shot ... bench:       2,077 ns/iter (+/- 53)
>
> — [github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c07…](https://github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c079/README.md)

> test ring           ... bench:       1,463 ns/iter (+/- 37)
>
> — [github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c07…](https://github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c079/README.md)

> This was benchmarked on a MacBook Air 1,6 GHz Intel Core i5, 4GB.
>
> — [github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c07…](https://github.com/brycx/rigel/blob/edbf38b53a387fe5b3ed0e435c3811206109c079/README.md)

</details>
