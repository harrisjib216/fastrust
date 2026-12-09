# ChaCha20-BLAKE3

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Committing AEAD built from ChaCha20 and BLAKE3; about twice RustCrypto's AEAD throughput on large messages, slower on small ones.

| | |
|---|---|
| **Beats** | RustCrypto chacha20poly1305 (XChaCha20-Poly1305) and aes-gcm (AES-256-GCM), 0.11.0-rc.2 |
| **Claimed result** | Single core, AMD EPYC 9R45 (AWS ma8.xlarge), ChaCha20-BLAKE3 vs XChaCha20-Poly1305 vs AES-256-GCM: 10 MB 3,353 vs 1,664 vs 1,477 MB/s; 1 MB 3,297 vs 1,654 vs 1,476; 64 KB 2,153 vs 1,636 vs 1,475; 1 KB 523 vs 767 vs 1,287; 64 B 103 vs 116 vs 540 MB/s |
| **Workload** | Encrypt one message of 64 B to 10 MB on one core |
| **Metric** | throughput (MB/s) |
| **Hardware** | AMD EPYC 9R45, virtualized (AWS ma8.xlarge) |
| **Last commit** | 2026-11-18 |
| **Platforms** | Any target; scales with SIMD width (AVX2 and AVX-512 on x86_64, NEON and SVE on ARM); no AES instructions needed |
| **Install** | chacha20-blake3 = { git = "https://github.com/skerkour/chacha20-blake3", branch = "main" } (the crates.io package of the same name is published from a different repository) |
| **Links** | [repository](https://github.com/skerkour/chacha20-blake3) · [documentation](https://kerkour.com/chacha20-blake3) · [benchmark](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md) |

## Verdict

The speed claim holds only for large messages. From 64 KB up, ChaCha20-BLAKE3 runs at 2,153-3,353 MB/s, against about 1,475 MB/s for RustCrypto AES-256-GCM and 1,636-1,664 MB/s for XChaCha20-Poly1305. At 1 KB and 64 B it is the slowest of the three (103 MB/s vs 540 MB/s for AES-256-GCM at 64 B). The README labels the figures 'indicative' and 'non-optimized'. The author's own July 2026 post measures aws-lc-rs AES-256-GCM at 16.7 GB/s on an AVX-512 x86_64 machine, and in November 2026 the author recommended AEGIS-256 instead of this cipher.

**Why tier C:** First-party single-core figures with the machine named and benchmark code in the repository; no toolchain, flags or method stated, and labelled indicative.

## Use it when

- Bulk encryption of large messages (64 KB and up) on CPUs without fast AES, or where key commitment and long, randomly generated nonces are wanted
- You want a pure-Rust AEAD with context commitment

## Skip it when

- Small messages: at 64 B and 1 KB it was the slowest of the three
- Interoperability: it is not a standard AEAD, while AES-GCM and ChaCha20-Poly1305 are
- Peak AES speed on modern x86: aws-lc-rs AES-256-GCM measured far higher in the author's own post, and the author now points to AEGIS-256

## How it is fast

ChaCha20 and BLAKE3 are both built on 32-bit add-rotate-xor rounds that vectorize across SIMD lanes, and BLAKE3 hashes 1 KiB chunks in parallel, so throughput grows with message size and vector width rather than relying on AES or carry-less multiply instructions.

## What it costs

- A BLAKE3 pass per message on top of the stream cipher, which shows at small sizes
- Not a standardized AEAD

## Problems with the evidence

- The README calls the numbers indicative single-core performance of non-optimized implementations; no compiler flags are stated, so target-specific SIMD paths may not have been enabled
- The baselines are release candidates of RustCrypto 0.11
- Author-designed construction; the specification is on the author's site

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Indicative single-core performance of pure-Rust, non-optimized implementations from the
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> | 64 B | 103 MB/s | 116 MB/s | **540 MB/s** |
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> | 1 KB | 523 MB/s | 767 MB/s | **1,287 MB/s** |
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> | 64 KB | **2,153 MB/s** | 1,636 MB/s | 1,475 MB/s |
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> | 1 MB | **3,297 MB/s** | 1,654 MB/s | 1,476 MB/s |
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> | 10 MB | **3,353 MB/s** | 1,664 MB/s | 1,477 MB/s |
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> Machine: *AMD EPYC 9R45 (virtualized, AWS ma8.xlarge)*
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> It's way more efficient, up to 5-10x faster with AVX-512, and provide commitement, so I recommend it instead.
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/README.md)

> aes-gcm = { version = "0.11.0-rc.2" }
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/benchmarks/Cargo.toml)

> chacha20poly1305 = { version = "0.11.0-rc.2" }
>
> — [github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3b…](https://github.com/skerkour/chacha20-blake3/blob/cca3e2e6f2215120bc6f343c3bd7d3a14a836225/benchmarks/Cargo.toml)

> I was doing some benchmarking and stumbled upon intriguing results for AES-256-GCM:
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 16.7 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

</details>
