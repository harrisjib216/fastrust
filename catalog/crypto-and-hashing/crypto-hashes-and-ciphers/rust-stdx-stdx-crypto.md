# stdx/crypto (rust-stdx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust crypto in the stdx extended standard library; AES-GCM beats RustCrypto on aarch64 only, and is far behind aws-lc-rs in the one same-run table.

| | |
|---|---|
| **Beats** | RustCrypto aes-gcm; aws-lc-rs as the speed reference the author names |
| **Claimed result** | AES-256-GCM in the July post, x86_64 (AVX512) / aarch64: stdx/crypto 3.7 / 3.5 GB/s, RustCrypto 4.4 / 2.8 GB/s, aws-lc-rs 16.7 / 4.9 GB/s. November post, stdx/crypto alone: AES-256-GCM 10.5 GB/s on X86_64 and 3.5 GB/s on ARM64, AEGIS-256X4 28.8 GB/s on X86_64 |
| **Workload** | AEAD encryption throughput on one core; message size not stated |
| **Metric** | throughput (GB/s) |
| **Measured** | 2026-07 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Tier 1: x86_64 and aarch64 Linux, aarch64 macOS, wasm32-wasip1; workspace requires Rust 1.99 |
| **Install** | crypto = { git = "https://github.com/rust-stdx/stdx", branch = "main" } (stdx is deliberately not published to crates.io) |
| **Links** | [repository](https://github.com/rust-stdx/stdx) · [documentation](https://rust-stdx.github.io/stdx/crypto/index.html) · [benchmark](https://kerkour.com/rustcrypto-slow-simd-rust) |

## Verdict

The only same-run comparison, in the author's July 2026 post, has stdx/crypto AES-256-GCM slower than RustCrypto on x86_64 with AVX-512 (3.7 vs 4.4 GB/s) and faster on aarch64 (3.5 vs 2.8 GB/s). Both trail aws-lc-rs (16.7 and 4.9 GB/s). The November post reports 10.5 GB/s on x86_64 and calls stdx/crypto 'almost as fast as' aws-lc-rs, but it measures no baseline in the same run, names no hardware, and its faster-than-aws-lc-rs argument rests on AEGIS-256, which aws-lc-rs does not offer. The repository's benchmark suite has no published results.

**Why tier C:** First-party tables in blog posts; no hardware, toolchain or message size stated, and the newer table has no baseline column.

## Use it when

- You want pure-Rust AEADs including AEGIS-256 and prefer git dependencies over crates.io
- aarch64, where its AES-256-GCM beat RustCrypto in the author's table

## Skip it when

- Peak AES-GCM throughput on x86_64: aws-lc-rs was about 4.5 times faster in the same table
- You need a crates.io-published, externally audited library

## How it is fast

AES-GCM computes AES-CTR and GHASH in a single pass over each chunk with Rust SIMD intrinsics (AES-NI/VAES and ARMv8 AES), so data is loaded into vector registers once instead of running CTR and GHASH as separate passes.

## What it costs

- Git-only distribution; minor breaking changes on main are possible
- Young code, audited mainly by AI agents according to the author

## Problems with the evidence

- No hardware or message size stated for any table
- The 10.5 GB/s November figure has no baseline measured alongside it; comparing it with the July aws-lc-rs figure mixes runs
- The benchmark suite in the repository (benchmarks/crypto) has no published results

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> I was doing some benchmarking and stumbled upon intriguing results for AES-256-GCM:
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> x86_64 (AVX512)
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> aarch64
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 16.7 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 4.9 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 4.4 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 2.8 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 3.7 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> 3.5 GB/s
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> and the support for ARMv8 AES instructions, RustCrypto's AES-256-GCM implementation remains slower than the alternatives.
>
> — [kerkour.com/rustcrypto-slow-simd-rust](https://kerkour.com/rustcrypto-slow-simd-rust)

> It's almost as fast as
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> (actually faster when you consider that AEGIS-256 is not present in
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> X86_64
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> ARM64
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> 10.5 GB/s
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> 28.8 GB/s
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> Yes, AEGIS-256X4 is around 3 times faster than AES-256-GCM
>
> — [kerkour.com/rust-fast-cryptography](https://kerkour.com/rust-fast-cryptography)

> To avoid namespace clashes and supply chain risks, we do not use a centralized package repository.
>
> — [github.com/rust-stdx/stdx/blob/de96b3033ac3b4c732db567029a63b79240f…](https://github.com/rust-stdx/stdx/blob/de96b3033ac3b4c732db567029a63b79240fc227/README.md)

> | `crypto` | `crypto` hashes, MACs, AEADs, KEMs, signatures, KDFs |
>
> — [github.com/rust-stdx/stdx/blob/de96b3033ac3b4c732db567029a63b79240f…](https://github.com/rust-stdx/stdx/blob/de96b3033ac3b4c732db567029a63b79240fc227/benchmarks/README.md)

</details>
