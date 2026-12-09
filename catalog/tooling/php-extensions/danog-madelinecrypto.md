# MadelineCrypto (native AES, hash and HMAC primitives for PHP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PHP extension through ext-php-rs; ring and OpenSSL backends)` · `AGPL-3.0-only` · 🟢 active

> Native AES-GCM/CTR/CBC/IGE, hash and HMAC objects for MadelineProto and php-rtc; about 10x faster than openssl_encrypt on small packets, but on par with hash('sha256').

| | |
|---|---|
| **Beats** | PHP's built-in openssl_encrypt/openssl_decrypt, sodium_crypto_aead_aes256gcm_*, hash, hash_hmac and sha1 |
| **Claimed result** | ns per call from PHP, Intel N100, PHP 8.5, builtin vs extension at 160 B and 1200 B: openssl_encrypt AES-128-GCM 2189 vs 200 and 2879 vs 655; sodium AES-256-GCM 343 vs 209 and 1114 vs 736; openssl_encrypt AES-128-CTR 1617 vs 166 (117 with AesCtr) and 1930 vs 305 (277); hash_hmac SHA-1 1356 vs 349 and 3942 vs 825; hash_hmac SHA-256 589 vs 394 and 1218 vs 961; sha1() 602 vs 221 and 3287 vs 744; hash('sha256') 252 vs 238 and 1018 vs 813 |
| **Workload** | One call per operation from PHP on 160-byte and 1200-byte inputs (MTProto/WebRTC packet sizes), best of 5 runs of 200,000 calls. |
| **Metric** | time per call |
| **Hardware** | Intel N100 |
| **Toolchain** | PHP 8.5; ring for AES-GCM below 2 KiB, OpenSSL EVP contexts and low-level SHA contexts otherwise |
| **Measured** | 2026 |
| **Last commit** | 2026-11-20 |
| **Platforms** | PHP 8.2-8.5 on Linux (glibc 2.35+, x86_64 and arm64), macOS and Windows x86_64 |
| **Install** | pie install danog/madelinecrypto |
| **Links** | [repository](https://github.com/danog/MadelineCrypto) · [documentation](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/README.md) · [benchmark](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md) |

## Verdict

Against openssl_encrypt the per-call gains are large (AES-128-GCM 2189 vs 200 ns at 160 B, about 11x; CTR about 10-14x) and SHA-1 and HMAC-SHA1 are 2.7-4.8x faster, but 'hashes and HMAC several times faster' does not hold for SHA-256: hash('sha256') is 252 vs 238 ns and hash_hmac sha256 589 vs 394 ns, and against sodium's AES-256-GCM the gain is about 1.6x (derived from page data). The win is per-call overhead on small inputs, shrinking with size.

**Why tier C:** First-party; the CPU and PHP version are stated, but the timing script is not in the repository.

## Use it when

- Per-packet encryption in PHP (Telegram MTProto, WebRTC/SRTP) with many small messages under one key
- You already run MadelineProto or php-rtc, which pick it up automatically and fall back to PHP without it

## Skip it when

- Large payloads or one-off encryptions, where per-call overhead is a small share
- SHA-256 hashing alone: PHP's hash() is within 6-25% on these sizes
- AGPL-3.0 is a problem for your distribution

## How it is fast

openssl_encrypt looks up the cipher and builds and key-schedules a fresh EVP context on every call; the extension's key objects schedule the key once and keep it, take only strings, and parse arguments straight from the call frame. Small AES-GCM uses ring's kernels. Hashes reuse OpenSSL's low-level SHA contexts, which is why SHA-256 is no faster than PHP's own hash().

## What it costs

- Another native extension to install and keep in step with PHP versions
- Key objects cannot be cloned or serialized

## Problems with the evidence

- First-party, one machine, no timing script published
- Its own API (AesGcm, Hmac objects), so only code written for it benefits

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> hashes and HMAC several times faster than the PHP builtins on small inputs
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/README.md)

> Optional: without it, MadelineProto and php-rtc use their PHP implementations.
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/README.md)

> Per call, from PHP (ns, Intel N100, PHP 8.5, best of 5 runs of 200000):
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | Operation | 160 B | 1200 B |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `openssl_encrypt()` aes-128-gcm / `AesGcm(128)->encrypt()` | 2189 / 200 | 2879 / 655 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `sodium_crypto_aead_aes256gcm_encrypt()` / `AesGcm(256)->encrypt()` | 343 / 209 | 1114 / 736 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `openssl_encrypt()` aes-128-ctr / `AesCtrKey->apply()` / `AesCtr->process()` | 1617 / 166 / 117 | 1930 / 305 / 277 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `hash_hmac()` sha1 / `Hmac->mac()` | 1356 / 349 | 3942 / 825 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `hash_hmac()` sha256 / `Hmac->mac()` | 589 / 394 | 1218 / 961 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `sha1()` / `Hash::digest('sha1')` | 602 / 221 | 3287 / 744 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> | `hash('sha256')` / `Hash::digest('sha256')` | 252 / 238 | 1018 / 813 |
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

> hashes and HMAC OpenSSL's low-level SHA/MD5 contexts (SHA-NI), held inline.
>
> — [github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb…](https://github.com/danog/MadelineCrypto/blob/00e3e06e8419278bc3bb94d111f9eb3155d41320/DESIGN.md)

</details>
