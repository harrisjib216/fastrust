# purecrypto (pure-Rust cryptography toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust crypto toolkit with no C or assembly; on Zen 5 it beats OpenSSL 1.3x to 3.6x on AES modes and Poly1305 but trails on P-256 verify and ECDH.

| | |
|---|---|
| **Beats** | OpenSSL 3.5 (openssl speed) and libsodium, run on the same machine; the RustCrypto crates and ring were not compared |
| **Claimed result** | AMD Zen 5, GB/s at 16 KiB, purecrypto vs OpenSSL 3.5: AES-128-GCM encrypt 32.7 vs 24.8 (1 MiB: 37.6 vs 31.1); AES-128-CTR 43.7 vs 14.4; AES-128-CBC decrypt 55.1 vs 15.4, encrypt 1.90 vs 1.91; ChaCha20 8.9 vs 8.8; Poly1305 33.4 vs 16.0; ChaCha20-Poly1305 7.4 vs 5.8. SHA-512 1 MiB 780 vs 798 µs (libsodium 1292). P-256 µs/op: sign 10.6 vs 11.3, verify 41.9 vs 34.8, ECDH 40.6 vs 26.4. RSA-2048 sign 149 vs 176 µs, verify 4.9 vs 11 |
| **Workload** | Single-thread microbenchmarks: AEAD, CTR and CBC throughput at 16 KiB and 1 MiB, SHA-512 and HMAC-SHA512 per message, ECDSA/ECDH on P-256 and RSA PKCS#1 v1.5 sign and verify, each against openssl speed and libsodium pinned to the same core |
| **Metric** | throughput (GB/s) and latency (µs/op), median of five runs |
| **Hardware** | AMD Zen 5 with AVX-512, VAES and IFMA (Threadripper PRO 9995WX for SHA-512 and P-256; a shared Zen 5 server, model not stated, for the AES, ChaCha20 and RSA tables) |
| **OS** | Linux (taskset pinning) |
| **Toolchain** | rustc 1.96.0 and 1.97, --release with thin LTO |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | no_std core; x86_64 backends for AES-NI, VAES, PCLMULQDQ, SHA-NI, AVX2 and AVX-512; ARM AES/PMULL and SHA extensions on aarch64; C ABI and WebAssembly builds |
| **Install** | cargo add purecrypto |
| **Links** | [repository](https://github.com/karpeleslab/purecrypto) · [documentation](https://docs.rs/purecrypto) · [benchmark](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md) |

## Verdict

On an AVX-512 Zen 5 machine the crate beat OpenSSL clearly on AES-CTR (43.7 vs 14.4 GB/s at 16 KiB), AES-CBC decryption (55.1 vs 15.4), Poly1305 (33.4 vs 16.0) and RSA with IFMA (2048-bit sign 149 vs 176 µs), and modestly on AES-GCM (32.7 vs 24.8). It matched OpenSSL on ChaCha20, CBC encryption and large-message SHA-512, and was slower on P-256 verification (41.9 vs 34.8 µs), ECDH (40.6 vs 26.4 µs) and short HMAC-SHA512 (0.482 vs 0.268 µs, partly a keying difference). The wins depend on AVX-512, VAES and IFMA: the project says the 256-bit AES tier gives about half these numbers and the 128-bit tier a quarter.

**Why tier A:** First-party, but each table names its runnable example, rustc 1.96/1.97 and the CPU (AMD Zen 5, a Threadripper PRO 9995WX for the SHA-512 and P-256 rows), with medians of five pinned runs interleaved with OpenSSL. Several tables ran on a shared server.

## Use it when

- You want OpenSSL-class symmetric throughput without linking C or assembly
- Your servers have AVX-512/VAES/IFMA (recent AMD Zen or Intel Xeon) and do bulk AES-GCM, CTR or RSA work

## Skip it when

- You need an audited or FIPS-validated library: the project says it has had no third-party human audit
- Your hot path is P-256 verification, ECDH or Ed25519, where constant-time scalar code is slower than OpenSSL's assembly
- You deploy to CPUs without AVX-512, where the AES numbers fall to about a half or a quarter

## How it is fast

Runtime-dispatched kernels written with Rust intrinsics: AES modes run 128-, 256- or 512-bit wide (AES-NI, VAES with AVX-512) with eight vectors in flight and GCM's GHASH stitched into the AES rounds, a 16-way ChaCha20 and an IFMA Poly1305 kernel, a two-block vectorized SHA-512 message schedule, and 52-bit radix IFMA Montgomery multiplication for RSA with both CRT halves in lock step.

## What it costs

- Constant-time elliptic-curve code trades speed for side-channel resistance
- Unaudited cryptography

## Problems with the evidence

- Compared with OpenSSL and libsodium only, not with ring, aws-lc-rs or the RustCrypto crates most Rust projects use
- Most comparison tables ran on a shared Zen 5 server; results on CPUs without AVX-512 or IFMA are much lower
- OpenSSL's speed -hmac reuses one keyed context, so short HMAC rows are not like for like
- A very young and fast-moving codebase: the benchmark page changed on the day it was checked

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | AES-128-GCM encrypt | 32.7 | 37.6 | 24.8 | 31.1 | 6.5 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | AES-128-CTR | 43.7 | 46.6 | 14.4 | 14.7 | 9.7 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | AES-128-CBC encrypt | 1.90 | 1.98 | 1.91 | 1.82 | 1.11 | | AES-128-CBC decrypt | 55.1 | 58.0 | 15.4 | 13.7 | 8.0 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | ChaCha20 | 8.9 | 8.9 | 8.8 | 8.6 | | Poly1305 | 33.4 | 40.2 | 16.0 | 17.7 | | ChaCha20-Poly1305 (seal) | 7.4 | 8.2 | 5.8 | 5.8 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | SHA-512, 1 MiB | 1628 | 780 | 1292 | 798 | | HMAC-SHA512, 64 B | 0.855 | 0.482 | 0.745 | 0.268 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | ECDSA sign (SHA-256, RFC 6979) | 10.6 | 11.3 | | ECDSA verify | 41.9 | 34.8 | | ECDH (shared secret) | 40.6 | 26.4 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> | RSA-2048 sign | 149 | 176 | 720 | | RSA-2048 verify | 4.9 | 11 | 15.5 |
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> Medians of five runs, each on a random core in 100–180 of a shared AMD Zen 5 server (`taskset`), GB/s = 10⁹ bytes/s; OpenSSL 3.5 (`openssl speed -evp …`; Poly1305 through `EVP_MAC`) and libsodium measured the same way, interleaved with ours:
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> On the same machine the 256-bit tier gives about half the 512-bit numbers (AES-128-GCM 17, CTR 23 GB/s at 16 KiB) and the 128-bit tier about a quarter (GCM 7, CTR 11).
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> different machine (AMD Ryzen Threadripper PRO 9995WX, rustc 1.97, pinned with `taskset` to one core, median of five runs on random cores)
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> - **rustc**: 1.96.0 (MSRV is 1.95; newer compilers may differ slightly).
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> The HMAC rows include keying (`Hmac::mac`); OpenSSL's `speed -hmac` reuses one keyed context, so its short-message figures leave out the two key-block compressions.
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/docs/benchmarks.md)

> This crate has **not** had a third-party human security audit, and is **not** FIPS/CMVP validated.
>
> — [github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a…](https://github.com/karpeleslab/purecrypto/blob/260e62a276b5276c127df936b94a52748da6781e/SECURITY.md)

</details>
