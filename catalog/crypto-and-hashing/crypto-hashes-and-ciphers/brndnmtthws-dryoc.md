# dryoc (pure-Rust libsodium-compatible crypto with SIMD and asm! kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust + inline assembly (asm!) + intrinsics` · `MIT` · 🟢 active

> Pure-Rust libsodium replacement: 2.7x libsodium's secretbox and 4.3x its Poly1305 throughput on a Xeon 6975P-C, measured in the same binary.

| | |
|---|---|
| **Beats** | libsodium 1.0.22 (statically linked from libsodium-sys-stable's bundled source with its default flags, using its own runtime-selected code), called in the same benchmark binary on the same buffers |
| **Claimed result** | Xeon 6975P-C, native build, dryoc vs libsodium: Poly1305 1 MiB 19,087 vs 4,451 MB/s (4.29x); XSalsa20-Poly1305 secretbox 1 MiB 4,533 vs 1,676 MB/s (2.71x) and 1 KiB 2,678 vs 820 MB/s (3.27x); Argon2id t=2 m=64 KiB 4,446 vs 3,628 MB/s (1.23x); BLAKE2b 523,856 vs 611,391 ns (1.17x); ML-KEM-768 decapsulation 16,994 vs 36,593 ns (2.15x); X25519 public-key derivation 4,681.20 vs 10,709.01 ns (2.29×) and shared secret 20,387.67 vs 31,374.13 ns (1.54×). Without RUSTFLAGS on the Xeon: Poly1305 1 MiB 4.19x, Argon2id 1 MiB 374,195.30 vs 360,096.50 ns (1.04x slower). Neoverse V3, native: Poly1305 1 MiB 7,170 vs 1,968 MB/s (3.64x); secretbox 1 MiB 2,680 vs 671 MB/s (3.99x); Argon2id 64 KiB 4,031 vs 1,424 MB/s (2.83x); ML-KEM-768 decapsulation 7,051 vs 24,315 ns (3.45x); secretstream push 16 KiB 4,930.70 vs 29,749.91 ns (6.03×) |
| **Workload** | cargo bench micro-benchmarks, each with a libsodium twin in the same module on the same sizes: Poly1305 one-time auth (64 B to 1 MiB), crypto_secretbox_detached (XSalsa20-Poly1305), Argon2id (t=2, p=1, 64 KiB and 1 MiB), BLAKE2b over 694,200 bytes, ML-KEM-768 and X-Wing keygen/encaps/decaps, X25519 public-key derivation and shared secret (RFC 7748 inputs), and XChaCha20-Poly1305 secretstream push. Single core, pinned with taskset, median of three runs. |
| **Metric** | throughput |
| **Hardware** | Intel Xeon 6975P-C (Granite Rapids, AVX-512 and IFMA), AWS c8i.8xlarge and c8i.2xlarge; Arm Neoverse V3 r0p1 (NEON, SVE2, SHA-3 extensions), 64-vCPU cloud VM |
| **OS** | Debian 13, Linux 6.12.107/6.12.118 cloud kernels |
| **Toolchain** | rustc 1.100.0-nightly (2026-09-25) on the Xeon main tables, rustc 1.102.0-nightly (137d1d494) for the Xeon X25519 tables and the Arm runs; cargo +nightly bench --features nightly, with and without RUSTFLAGS=-Ctarget-cpu=native; libsodium 1.0.22 with its default C flags |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target with portable code; runtime-detected AVX2/AVX-512/IFMA kernels on x86_64 and NEON/SVE2/SHA-3 kernels on aarch64 (compile-time target features without std) |
| **Install** | cargo add dryoc |
| **Links** | [repository](https://github.com/brndnmtthws/dryoc) · [documentation](https://docs.rs/dryoc) · [benchmark](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md) |

## Verdict

On an Intel Xeon 6975P-C dryoc beats libsodium on every listed workload with -Ctarget-cpu=native (Poly1305 4.29x at 1 MiB, secretbox 2.71x, ML-KEM-768 decapsulation 2.15x, X25519 public-key derivation 2.29x) and on all but Argon2id at 1 MiB without build flags, where it is 1.04x slower. On an Arm Neoverse V3 it leads every default-backend row, but there much of libsodium 1.0.22 runs portable C, so the 3-6x Arm margins say more about libsodium's missing Arm kernels than about dryoc.

**Why tier A:** First-party, but the benchmark code is in the repository with same-process libsodium twins, and the page states CPUs, cloud instance types, OS kernels, exact nightly rustc versions, RUSTFLAGS, core pinning, median-of-three method and run-to-run spread.

## Use it when

- You want libsodium's API and wire formats (secretbox, box, secretstream, Argon2id, Ed25519) without linking C
- Bulk XSalsa20-Poly1305 or Poly1305 on AVX-512 or Arm servers, where the measured gaps are largest
- You need ML-KEM-768 or X-Wing hybrid sealed boxes next to the classic libsodium primitives

## Skip it when

- Argon2id with large memory costs on x86_64 without target-cpu=native: dryoc was 1.04x slower than libsodium at 1 MiB
- You need an independently audited library: the README says dryoc has not had one
- Your baseline is not libsodium: these numbers say nothing about ring, aws-lc-rs or RustCrypto

## How it is fast

dryoc carries its own kernels where libsodium has none or only older ones: Poly1305 in 3x44-bit lanes with AVX-512 IFMA (libsodium tops out at SSE2), XSalsa20 keystream 16 blocks per zmm register set, BLAKE2b rotations with AVX-512VL vprorq, AVX2 NTT and 4-way AVX2 Keccak for ML-KEM, and an IFMA X25519. On aarch64 it uses asm! Poly1305 block loops in radix 2^64, SVE2 Salsa20 and Argon2 kernels that also keep the integer pipes busy, and the SHA-3 extension for Keccak. Kernels are chosen by runtime CPU detection, so no build flags are needed.

## What it costs

- Much more unsafe code and asm! than a portable implementation, documented in an unsafe-code inventory
- Not independently audited, unlike libsodium
- The opt-in portable-SIMD BLAKE2b backend (simd_backend, nightly) is slower than libsodium on the Neoverse V3

## Problems with the evidence

- First-party benchmarks by the dryoc author, on cloud VMs
- On the Neoverse V3, libsodium 1.0.22 has NEON code only for Argon2; its Poly1305, Salsa20 and BLAKE2b rows there are portable C, and its ML-KEM is reference C with reference Keccak on both machines
- Rows come from different revisions and VMs (f33b8f8 of 2026-09-26 for the main Xeon tables; later commits for the X25519 and secretstream tables); the page says ratios of 1.00x-1.03x are within noise
- The libsodium baseline was built with libsodium-sys-stable's default flags rather than a distribution package
- The bench harness needs a nightly toolchain; the library itself builds on stable

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> dryoc measured against libsodium on the same machine, in the same process, on the same buffers.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Poly1305, 1 MiB | `19,087 MB/s` | `4,451 MB/s` | `4.29x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | XSalsa20-Poly1305 secretbox, 1 MiB | `4,533 MB/s` | `1,676 MB/s` | `2.71x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | XSalsa20-Poly1305 secretbox, 1 KiB | `2,678 MB/s` | `820 MB/s` | `3.27x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Argon2id, `t=2 m=64 KiB` | `4,446 MB/s` | `3,628 MB/s` | `1.23x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | BLAKE2b, 694,200 B (default) | `523,856 ns` | `611,391 ns` | `1.17x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | ML-KEM-768 decapsulation | `16,994 ns` | `36,593 ns` | `2.15x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | X25519 public-key derivation | 8,895.68 | 4,681.20 | 1.90× | 10,709.01 | 2.29× |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | X25519 shared-secret computation | 26,701.58 | 20,387.67 | 1.31× | 31,374.13 | 1.54× |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Poly1305, 1 MiB | `56,200.27 ns/iter` | `18,658 MB/s` | `235,266.88 ns/iter` | `4,457 MB/s` | `4.19x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Argon2id, 1 MiB | `374,195.30 ns/iter` | `5,604 MB/s` | `360,096.50 ns/iter` | `5,824 MB/s` | `1.04x slower` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Poly1305, 1 MiB | `7,170 MB/s` | `1,968 MB/s` | `3.64x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | XSalsa20-Poly1305 secretbox, 1 MiB | `2,680 MB/s` | `671 MB/s` | `3.99x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Argon2id, `t=2 m=64 KiB` | `4,031 MB/s` | `1,424 MB/s` | `2.83x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | ML-KEM-768 decapsulation | `7,051 ns` | `24,315 ns` | `3.45x faster` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Secretstream push, 16 KiB | 4,930.70 ns | 29,749.91 ns | 6.03× | 5,055.01 ns | 29,814.58 ns | 5.90× |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | Rust | `rustc 1.100.0-nightly (5ceaf6608 2026-09-25)` | `rustc 1.102.0-nightly (137d1d494 2026-11-22)` |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | CPU | Intel Xeon 6975P-C (Granite Rapids; AVX2, AVX-512F/VL, AVX-512 IFMA) | Arm Neoverse V3 r0p1 (NEON, SVE/SVE2, `sha2`, `sha3`, `sha512`) |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> | libsodium | `1.0.22`, statically linked from the `libsodium-sys-stable 1.24.0` bundled source, built with its default flags |
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> Ratios rounding to `1.00x`–`1.03x` are within that noise.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> libsodium 1.0.22 has AArch64 NEON code only for Argon2 here; its Poly1305/Salsa20/BLAKE2b Neoverse V3 rows are portable C.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> Its ML-KEM is reference C with reference Keccak;
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> execution. libsodium 1.0.22 has no AVX2/AVX-512 Poly1305 and tops out at SSE2.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/BENCHMARKS.md)

> dryoc has **not** had an independent security audit.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/README.md)

> CPU extensions are detected at runtime with `std`, or selected from compile-time target features without `std`; no special compiler flags are required.
>
> — [github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c…](https://github.com/brndnmtthws/dryoc/blob/4a14eedb80a9d1ebb7818b1bebea9490c3ab7fbb/README.md)

</details>
