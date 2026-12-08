# ring (ChaCha20-Poly1305 AEAD)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust + C + assembly` · `Apache-2.0 AND ISC` · 🟢 active

> ring's ChaCha20-Poly1305 seals 16 KB messages about twice as fast as RustCrypto's chacha20poly1305 on both x86_64 and Apple M2, and 8.7x as fast at 32 bytes on x86_64.

| | |
|---|---|
| **Beats** | RustCrypto chacha20poly1305 0.11.0 (chacha20 0.10.2, poly1305 0.9.1) with its default runtime-detected backends, on x86_64 and Apple M2 |
| **Claimed result** | Ryzen 9 7940HS, ring vs RustCrypto chacha20poly1305, encrypting with 32 bytes of AAD: 16 KB 3.1830 vs 1.6207 GiB/s; 2 KB 2.5687 GiB/s vs 922.99 MiB/s; 32 B 129.58 ns vs 1.1223 µs. Apple M2: 16 KB 1.5981 GiB/s vs 769.58 MiB/s; 32 B 205.31 vs 465.56 ns. aws-lc-rs at 16 KB: 3.1608 GiB/s (Ryzen) and 1.6011 GiB/s (M2); graviola at 16 KB on the Ryzen: 1.5304 GiB/s. Ratios: 2.0x, 2.8x and 8.7x on the Ryzen, 2.1x and 2.3x on the M2 (derived from page data) |
| **Workload** | graviola-bench's chacha20poly1305 group: one-shot in-place seal (detached tag) of a zero-filled 32-byte, 2,048-byte or 16,384-byte message with a 32-byte AAD and a fixed key and nonce, the key set up outside the loop; each iteration also copies the input into a fresh Vec. |
| **Metric** | throughput |
| **Hardware** | Framework 16 laptop with AMD Ryzen 9 7940HS; MacBook Pro M2 (2022) |
| **OS** | Linux on the x86_64 laptop; macOS on the M2 |
| **Toolchain** | criterion 0.8, bench profile with thin LTO; rustc version and target-cpu not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-07 |
| **Platforms** | x86_64 (SSE4.1, with an AVX2+BMI2 path), aarch64 (NEON) and the other targets ring supports; needs a C compiler |
| **Install** | cargo add ring (ring::aead::CHACHA20_POLY1305); aws-lc-rs exposes the same API |
| **Links** | [repository](https://github.com/briansmith/ring) · [documentation](https://docs.rs/ring/latest/ring/aead/static.CHACHA20_POLY1305.html) · [benchmark](https://jbp.io/graviola/reports/x86_64/report/index.html) |

## Verdict

In graviola's criterion run, ring 0.17.14 seals 16 KB messages at 3.1830 GiB/s against 1.6207 GiB/s for RustCrypto's chacha20poly1305 on a Ryzen 9 7940HS, and at 1.5981 GiB/s against 769.58 MiB/s on an Apple M2: about 2x on both. The gap widens for short messages (8.7x at 32 bytes on x86_64). aws-lc-rs is level with ring on every size; graviola's pure-Rust-build ChaCha20-Poly1305 is no faster than RustCrypto at 16 KB.

**Why tier B:** Third-party criterion run by graviola's author with the benchmark code, CPUs and Cargo.lock published; no rustc version, flags beyond the bench profile, or run date.

## Use it when

- ChaCha20-Poly1305 throughput matters: TLS on CPUs without AES acceleration, WireGuard-style or QUIC packet protection
- Small messages, where RustCrypto's per-message cost was 8.7x ring's on x86_64
- You already depend on ring or aws-lc-rs for TLS (rustls), so the AEAD comes at no extra build cost

## Skip it when

- Pure-Rust builds without a C toolchain, wasm32 or targets ring does not support; RustCrypto's crate also has a WebAssembly SIMD backend
- You need XChaCha20-Poly1305 (ring has none; graviola-bench's XChaCha20-Poly1305 group measures only RustCrypto and graviola) or the RustCrypto aead traits
- Encryption is a small share of the work: at 1.6 GiB/s and up on x86_64, RustCrypto is rarely the bottleneck for large messages

## How it is fast

ring calls BoringSSL's integrated ChaCha20-Poly1305 assembly (chacha20_poly1305_x86_64.pl and chacha20_poly1305_armv8.pl), which encrypts and authenticates in one pass over the data, with SSE4.1 and AVX2+BMI2 variants on x86_64 and a NEON variant on aarch64. RustCrypto composes a ChaCha20 stream cipher (AVX2, SSE2 or NEON backends) with a separate Poly1305 pass, whose only SIMD backend is AVX2, so aarch64 uses portable Poly1305 code; fixed per-message costs dominate at 32 bytes.

## What it costs

- C and assembly from BoringSSL: needs a C compiler and inherits its build requirements
- ring's AEAD API is narrower (sealing in place with a nonce-sequence or LessSafeKey) than RustCrypto's aead traits

## Problems with the evidence

- Encryption only; no decryption (open) numbers are published
- graviola's report pages carry no run date and are overwritten when rerun; the copies cited were served with Last-Modified 2026-11-06
- RustCrypto's chacha20 has an AVX-512 backend that is only used when built with the chacha20_avx512 cfg flag (or the avx512 backend forced); the run used default builds, so it was not measured
- Graviola's author maintains rustls and graviola, competitors in this comparison; ring's own ChaCha20-Poly1305 is not his code

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Throughput 3.1808 GiB/s 3.1830 GiB/s 3.1844 GiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/16KB/report/in…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/16KB/report/index.html)

> Throughput 1.6136 GiB/s 1.6207 GiB/s 1.6271 GiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/16KB/rep…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/16KB/report/index.html)

> Throughput 3.1488 GiB/s 3.1608 GiB/s 3.1715 GiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/aws-lc-rs/16KB/repo…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/aws-lc-rs/16KB/report/index.html)

> Throughput 1.5237 GiB/s 1.5304 GiB/s 1.5365 GiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/graviola/16KB/repor…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/graviola/16KB/report/index.html)

> Throughput 2.5624 GiB/s 2.5687 GiB/s 2.5736 GiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/2KB/report/ind…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/2KB/report/index.html)

> Throughput 918.99 MiB/s 922.99 MiB/s 926.67 MiB/s
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/2KB/repo…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/2KB/report/index.html)

> Slope 129.02 ns 129.58 ns 130.22 ns
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/32B/report/ind…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/ring/32B/report/index.html)

> Slope 1.1183 µs 1.1223 µs 1.1268 µs
>
> — [jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/32B/repo…](https://jbp.io/graviola/reports/x86_64/chacha20poly1305/rustcrypto/32B/report/index.html)

> Throughput 1.5938 GiB/s 1.5981 GiB/s 1.6015 GiB/s
>
> — [jbp.io/graviola/reports/aarch64/chacha20poly1305/ring/16KB/report/i…](https://jbp.io/graviola/reports/aarch64/chacha20poly1305/ring/16KB/report/index.html)

> Throughput 769.42 MiB/s 769.58 MiB/s 769.72 MiB/s
>
> — [jbp.io/graviola/reports/aarch64/chacha20poly1305/rustcrypto/16KB/re…](https://jbp.io/graviola/reports/aarch64/chacha20poly1305/rustcrypto/16KB/report/index.html)

> Throughput 1.6008 GiB/s 1.6011 GiB/s 1.6015 GiB/s
>
> — [jbp.io/graviola/reports/aarch64/chacha20poly1305/aws-lc-rs/16KB/rep…](https://jbp.io/graviola/reports/aarch64/chacha20poly1305/aws-lc-rs/16KB/report/index.html)

> Slope 205.27 ns 205.31 ns 205.34 ns
>
> — [jbp.io/graviola/reports/aarch64/chacha20poly1305/ring/32B/report/in…](https://jbp.io/graviola/reports/aarch64/chacha20poly1305/ring/32B/report/index.html)

> Slope 463.15 ns 465.56 ns 468.36 ns
>
> — [jbp.io/graviola/reports/aarch64/chacha20poly1305/rustcrypto/32B/rep…](https://jbp.io/graviola/reports/aarch64/chacha20poly1305/rustcrypto/32B/report/index.html)

> let aad = [0u8; 32];
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/chacha20poly1305.rs)

> for (size, size_name) in [(32, "32B"), (2048, "2KB"), (16384, "16KB")] {
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/chacha20poly1305.rs)

> name = "chacha20poly1305" version = "0.11.0"
>
> — [jbp.io/graviola/reports/x86_64/Cargo.lock](https://jbp.io/graviola/reports/x86_64/Cargo.lock)

> ring version: ring 0.17.14
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs version: aws-lc-rs 1.18.2, aws-lc-sys 0.46.0
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Framework 16 with AMD Ryzen 9 7940HS CPU
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Macbook Pro M2 (2022)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> if matches!(optional_cpu_features, Some((Avx2 { .. }, Bmi2 { .. }))) {                 declare_seal! { unsafe fn chacha20_poly1305_seal_avx2 }
>
> — [github.com/briansmith/ring/blob/b287c58f1dc2764e98c7c48583c2726ded5…](https://github.com/briansmith/ring/blob/b287c58f1dc2764e98c7c48583c2726ded52e6c7/src/aead/chacha20_poly1305/integrated.rs)

> To use the MSRV 1.89 AVX-512 support with autodetection, you must enable it using `chacha20_avx512` configuration flag.
>
> — [github.com/RustCrypto/stream-ciphers/blob/6ed73d673f46fcc33fde29c86…](https://github.com/RustCrypto/stream-ciphers/blob/6ed73d673f46fcc33fde29c861e232e5568e8c7c/chacha20/README.md)

</details>
