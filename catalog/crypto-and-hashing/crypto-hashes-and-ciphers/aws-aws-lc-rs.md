# aws-lc-rs (AWS-LC with a ring-compatible API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust + C + assembly` · `ISC AND (Apache-2.0 OR ISC)` · 🟢 active

> Rust bindings to AWS-LC with ring's API: 3.5x RustCrypto's AES-GCM throughput and 11x its RSA-2048 signing rate on a Ryzen 9 7940HS.

| | |
|---|---|
| **Beats** | RustCrypto aes-gcm 0.11.1, p256 0.14.0, p384 0.14.0 and rsa 0.10.0-rc.19 on x86_64 and Apple M2 |
| **Claimed result** | Ryzen 9 7940HS, AES-256-GCM 8 KB: 10.3 GiB/s vs 2.98 GiB/s (3.5x, derived from page data); RSA-2048 signing: 5,523.3 vs 497.21 sigs/sec (11.1x, derived from page data); ECDSA P-384 signing: 16,648 vs 3,657.7 sigs/sec (4.6x, derived from page data); P-384 key agreement: 7,440.2 vs 788.77 kx/sec. Apple M2, AES-256-GCM 8 KB: 6.56 vs 3.53 GiB/s (1.9x, derived from page data) |
| **Workload** | graviola's criterion suite: AES-256-GCM encryption of 8 KB buffers, RSA-2048 and ECDSA P-256/P-384 signing and verification, X25519/P-256/P-384 key agreement, ML-KEM-768. |
| **Metric** | throughput |
| **Hardware** | Framework 16 laptop with AMD Ryzen 9 7940HS; MacBook Pro M2 (2022) |
| **OS** | Linux on the x86_64 laptop; macOS on the M2 |
| **Adoption** | 668 stars |
| **Last commit** | 2026-10-28 |
| **Platforms** | Linux, macOS, Windows and other targets AWS-LC supports; optional FIPS build |
| **Install** | cargo add aws-lc-rs |
| **Links** | [repository](https://github.com/aws/aws-lc-rs) · [documentation](https://docs.rs/aws-lc-rs) · [benchmark](https://jbp.io/graviola/) |

## Verdict

On the same independent benchmark (Ryzen 9 7940HS), aws-lc-rs encrypts AES-256-GCM at 10.3 GiB/s against 2.98 GiB/s for RustCrypto, signs RSA-2048 about 11x faster and ECDSA P-384 about 4.6x faster. It is first or second on every x86_64 row and well ahead of ring on P-384 and RSA signing. On the M2, now measured against aes-gcm 0.11.1, its AES-GCM lead over RustCrypto is 1.9x and it still tops that row.

**Why tier B:** Third-party benchmark by graviola's author with CPU and crate versions stated; rustc version and flags are not shown.

## Use it when

- rustls or other TLS stacks where handshake and AEAD cost matter
- FIPS requirements (aws-lc-fips-sys)
- P-384 or RSA-heavy workloads

## Skip it when

- Pure-Rust or no-C-toolchain builds
- Targets AWS-LC does not support

## How it is fast

AWS-LC is a BoringSSL fork with hand-written assembly for AES-GCM, RSA and the NIST curves; aws-lc-rs calls it through pre-generated FFI bindings. It carries AVX-512 code paths (the benchmark page marks its x86_64 AES-GCM and RSA signing results as using AVX-512) and much faster P-384 code than ring, which is where it pulls ahead of ring.

## What it costs

- Needs a C/C++ compiler; FIPS builds also need CMake and Go
- Large C dependency compiled into the binary

## Problems with the evidence

- No run date or rustc version on the page (served Last-Modified 2026-11-06)
- The page marks the x86_64 AES-GCM and RSA signing results as using AVX-512; CPUs without it will see smaller gaps
- History: until a page update between 2026-10-28 and 2026-11-06, the M2 run used aes-gcm 0.10.3, whose ARMv8 AES path needed opt-in flags, and showed RustCrypto at 0.142 GiB/s vs 6.47 GiB/s for aws-lc-rs; that version of the page is no longer online, and with aes-gcm 0.11.1 the M2 gap is 1.9x
- The lead over ring at AES-GCM is small (10.3 vs 9.51 GiB/s on x86_64, 6.56 vs 5.5 GiB/s on the M2)

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-05</summary>

> AES256-GCM encryption (8KB wide)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 10.3 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ring 9.51 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 2.98 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> RSA2048 signing
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 5,523.3 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 497.21 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 16,648 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 3,657.7 sigs/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 7,440.2 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 788.77 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 6.56 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ring 5.5 GiB/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 3.53 GiB/sec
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

> aws-lc-rs version: aws-lc-rs 1.18.2, aws-lc-sys 0.46.0
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto version: aes-gcm 0.11.1, p256 0.14.0, p384 0.14.0, rsa 0.10.0-rc.19, sha2 0.11.1
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Consuming projects will need a C/C++ compiler to build.
>
> — [github.com/aws/aws-lc-rs/blob/main/aws-lc-rs/README.md](https://github.com/aws/aws-lc-rs/blob/main/aws-lc-rs/README.md)

</details>
