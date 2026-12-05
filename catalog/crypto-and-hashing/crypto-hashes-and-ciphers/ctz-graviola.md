# graviola (pure-Rust-build crypto with formally verified assembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust + assembly (s2n-bignum, carried as Rust inline assembly) + intrinsics` · `Apache-2.0 OR ISC OR MIT-0` · 🟢 active

> Crypto library built by rustc alone, on formally verified s2n-bignum assembly: 3.1x RustCrypto's AES-GCM and 9.9x its P-256 signing on a Ryzen 9 7940HS.

| | |
|---|---|
| **Beats** | RustCrypto aes-gcm 0.11.1, p256 0.14.0, p384 0.14.0 and rsa 0.10.0-rc.19, and x25519-dalek 3.0.0, on x86_64 and Apple M2 |
| **Claimed result** | Ryzen 9 7940HS, graviola 0.4.4 vs RustCrypto: AES-256-GCM 8 KB 9.23 vs 2.98 GiB/s; RSA-2048 signing 2,519.2 vs 497.21 sigs/sec; RSA-2048 verification 84,685 vs 9,935.7; ECDSA P-256 signing 92,734 vs 9,340.6; P-384 signing 9,438.4 vs 3,657.7; P-256 key agreement 24,469 vs 2,096.6 kx/sec; ML-KEM-768 59,081 vs 12,676 KEM/sec; X25519 43,084 vs 19,580 kx/sec for x25519-dalek. Apple M2: AES-256-GCM 5.33 vs 3.53 GiB/s; ECDSA P-256 signing 88,482 vs 10,215; RSA-2048 signing 1,262.8 vs 577.65. Ratios: 3.1x, 5.1x, 8.5x, 9.9x, 2.6x, 11.7x, 4.7x and 2.2x on x86_64; 1.5x, 8.7x and 2.2x on the M2 (derived from page data) |
| **Workload** | graviola's criterion suite (graviola-bench): AES-256-GCM encryption of 8 KB buffers, RSA-2048 and ECDSA P-256/P-384 signing and verification, X25519/P-256/P-384 key agreement, ML-KEM-768. Single-threaded, each library called directly. |
| **Metric** | throughput |
| **Hardware** | Framework 16 laptop with AMD Ryzen 9 7940HS; MacBook Pro M2 (2022) |
| **OS** | Linux on the x86_64 laptop; macOS on the M2 |
| **Last commit** | 2026-12-04 |
| **Platforms** | x86_64 (needs AES, SSSE3, AVX, AVX2, ADX, BMI2 and PCLMULQDQ) and aarch64 (needs AES, SHA2, PMULL and NEON); other targets get a much-reduced API |
| **Install** | cargo add graviola; for TLS, cargo add rustls-graviola |
| **Links** | [repository](https://github.com/ctz/graviola) · [documentation](https://docs.rs/graviola) · [benchmark](https://jbp.io/graviola/) |

## Verdict

On its author's benchmark page graviola beats RustCrypto on every headline row on both machines: on a Ryzen 9 7940HS it encrypts AES-256-GCM at 9.23 GiB/s against 2.98 GiB/s, signs ECDSA P-256 about 10x faster and RSA-2048 about 5x faster, and does P-256 key agreement about 12x faster. The smallest lead is AES-GCM on the M2 (5.33 vs 3.53 GiB/s, 1.5x). The numbers are first-party, but they sit on the same page the ring and aws-lc-rs entries cite, and graviola does not top every row: it trails aws-lc-rs on RSA signing, P-384 and AES-GCM.

**Why tier C:** First-party numbers from graviola's author, with the CPUs, crate versions and Cargo.lock published and the criterion suite in the repository; the page states no rustc version, build flags or run date, and the runs are manual laptop runs.

## Use it when

- You want ring- or aws-lc-rs-class speed without a C compiler, CMake or NASM in the build (graviola builds with rustc alone in about a second)
- ECDSA P-256 signing, X25519 or ML-KEM-768 dominate: graviola tops all three rows on both machines, ahead of aws-lc-rs and ring
- As a rustls CryptoProvider through rustls-graviola

## Skip it when

- Targets other than x86_64 and aarch64, or older CPUs without the required extensions (x86_64 without ADX/BMI2/AVX2, Raspberry Pi 4 and earlier)
- RSA or P-384 heavy work: aws-lc-rs signs P-384 at 16,648/s against graviola's 9,438.4 on x86_64, and on the M2 graviola's RSA-2048 signing (1,262.8/s) trails aws-lc-rs (2,220.8/s)
- You need an algorithm outside its web-TLS set (no RSA encryption by policy, no general-purpose cipher or curve catalogue like RustCrypto's)

## How it is fast

The bignum and elliptic-curve field arithmetic (P-256, P-384, X25519, RSA, the ML-KEM NTT) is s2n-bignum's hand-written assembly, which is formally proven correct, and P-256 base-point multiplication uses a 7-bit Booth-encoded window over a 148 KB precomputed table. AES-GCM is a stitched by-8 AES-CTR plus by-8 GHASH on AES-NI/PCLMULQDQ (with an AVX-512 by-16 path chosen at runtime) or the ARMv8 crypto extensions; SHA-256 uses SHA-NI or the ARMv8 SHA instructions. Because the assembly ships as Rust inline assembly, no C compiler or assembler is needed.

## What it costs

- x86_64 and aarch64 only for the fast paths
- RSA key generation is not side-channel safe (the README says to avoid it in untrusted multi-tenant or physical environments)
- Narrower algorithm set than RustCrypto, focused on what TLS on the web uses
- A young project with a small user base compared with ring, aws-lc-rs and RustCrypto

## Problems with the evidence

- First-party: the page is written and run by graviola's author, who also maintains rustls
- No run date or rustc version on the page; graviola 0.4.4, which the page tests, was published on crates.io on 2026-11-05 and the page was served with Last-Modified 2026-11-06
- Benchmarking is manual, on two laptops; no repeat counts or variance are shown on the headline page
- The page marks graviola's x86_64 AES-GCM and ML-KEM-768 results as using AVX-512; on CPUs without it those two gaps will be smaller
- X25519 is compared with x25519-dalek; RustCrypto has no separate X25519 row on the page
- The README calls the project very new and says to exercise due caution

## Evidence

<details>
<summary>45 quotes from the sources, checked 2026-12-05</summary>

> AES256-GCM encryption (8KB wide)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 9.23 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 2.98 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> <span class='info' title='Uses AVX512'>ⓘ</span><h3>🥉 graviola</h3>
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> RSA2048 signing
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 2,519.2 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 497.21 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 84,685 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 9,935.7 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 92,734 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 9,340.6 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 9,438.4 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 3,657.7 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 16,648 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 24,469 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 2,096.6 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> <span class='info' title='Use AVX512'>ⓘ</span><h3>🥇 graviola</h3>
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ML-KEM-768
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 59,081 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 12,676 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 43,084 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> dalek 19,580 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 5.33 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 3.53 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 88,482 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 10,215 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 2,220.8 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 1,262.8 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 577.65 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola version: 0.4.4
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto version: aes-gcm 0.11.1, p256 0.14.0, p384 0.14.0, rsa 0.10.0-rc.19, sha2 0.11.1
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> dalek version: curve25519-dalek 5.0.0, x25519-dalek 3.0.0
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Framework 16 with AMD Ryzen 9 7940HS CPU
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Macbook Pro M2 (2022)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> go version go1.26.4 linux/amd64
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> go version go1.26.4 darwin/arm64
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> At the moment benchmarking is non-automated, and is run on two of my laptops.
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> *Fast*: Graviola beats or is competitive with other cryptography libraries for Rust.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> no C compiler, assembler or other tooling needed: just the Rust compiler. Compiles in less than one second.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> This project is very new, so exercise due caution.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> `x86_64` requires `aes`, `ssse3`, `avx`, `avx2`, `adx`, `bmi2`, and `pclmulqdq` CPU features.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> P256 base point multiplication uses a 7-bit exponent window with Booth encoding (this costs a 148KB constant table).
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> On x86_64, we have a stitched by-8 AES-CTR and a by-8 GHASH (they are not currently interleaved; this is future work.)  There is also an optional AVX-512 by-16 AES-CTR and GHASH.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> Unlike other private key operations in Graviola, RSA key generation is currently not side-channel safe.
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/README.md)

> [profile.bench] lto = "thin"
>
> — [github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca9…](https://github.com/ctz/graviola/blob/8e9010ad7c46e36ef7c3226edefd2db7920ca94b/Cargo.toml)

</details>
