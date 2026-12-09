# p256-cm4 (P-256 ECDSA for Cortex-M4 in Rust with naked assembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with inline (naked) Thumb-2 assembly` · `MIT` · 🟢 active

> Rust port of Emill's P256-Cortex-M4 assembly; on an STM32WLE5 signs in ~443k cycles vs 7.9M for RustCrypto's p256 (about 18x) using a fifth of the flash.

| | |
|---|---|
| **Beats** | RustCrypto's p256 crate (ECDSA signing and verification) on the same STM32WLE5, plus the chip's hardware PKA accelerator |
| **Claimed result** | STM32WLE5 (signing cycles / verify cycles / flash, approximate): Hardware PKA 5,211,859 / 10,516,860 / 1,582 B; RustCrypto 7,856,436 / 14,303,277 / 49 kiB; p256-cm4 442,754 / 1,225,746 / 10 kiB. About 17.7x fewer signing cycles and 11.7x fewer verify cycles than RustCrypto, and 11.8x / 8.6x fewer than the hardware PKA (derived from page data) |
| **Workload** | One ECDSA P-256 signature and one verification on the microcontroller, timed in cycles; flash footprint of each implementation. |
| **Metric** | CPU cycles per sign and verify; flash bytes |
| **Hardware** | STM32WLE5 (Cortex-M4) |
| **OS** | bare metal |
| **Toolchain** | Rust 1.88 or later (naked_asm); otherwise not stated |
| **Last commit** | 2026-08-02 |
| **Platforms** | Cortex-M4 and M4F (thumbv7em); no fallback for other targets |
| **Install** | cargo add p256-cm4 |
| **Links** | [repository](https://github.com/newAM/p256-cm4) · [documentation](https://docs.rs/p256-cm4) · [benchmark](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md) |

## Verdict

On an STM32WLE5 the README measures about 442,754 cycles to sign and 1,225,746 to verify, against 7,856,436 and 14,303,277 for RustCrypto: about 17.7x and 11.7x fewer cycles, in 10 kiB of flash instead of 49. It also beats the chip's PKA accelerator. The speed comes from Emill's hand-written Cortex-M4 assembly (P256-Cortex-M4), which the crate ports to Rust's naked_asm, so this is the C/assembly library's performance without its build tooling.

**Why tier C:** First-party table of approximate cycle counts on one named chip; the test suite is public, but the README gives no RustCrypto version, rustc version, optimisation settings or how many runs.

## Use it when

- ECDSA or ECDH on P-256 on a Cortex-M4/M4F, for example security keys and device attestation, where signing time and flash matter: about 443k vs 7.9M cycles and 10 vs 49 kiB
- You want the P256-Cortex-M4 speed without a C toolchain or build.rs

## Skip it when

- You need RustCrypto trait interoperability or other targets: the README says it lacks both (ycrypto/p256-cortex-m4 wraps the C original with a fallback)
- Cortex-M0/M0+ or M33-only builds where the assembly is not validated, or chips whose hardware accelerator you must use for certification

## How it is fast

Field arithmetic modulo the P-256 prime is hand-scheduled Thumb-2 assembly built around the Cortex-M4's single-cycle UMAAL multiply-accumulate, with scalar multiplication and constant-time table lookups tuned for the M4's pipeline. Rust's stable naked_asm (1.88) lets the crate carry that assembly without a build script or external assembler, so it matches the C original's speed. Portable RustCrypto code instead uses generic big-integer arithmetic that LLVM cannot map onto UMAAL chains.

## What it costs

- Architecture-specific assembly: no portable fallback in this crate
- Narrow API compared with the RustCrypto p256 crate

## Problems with the evidence

- Approximate first-party numbers from one chip; no RustCrypto version, clock or build profile stated
- The README says the crate is not yet complete and lacks the original's compile-time configurability
- Assembly code is only as constant-time as the original; a port is a new place for mistakes

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A (mostly) rust re-implementation of [Emill/P256-Cortex-M4].
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> Rust 1.88.0 stabilized the [naked_asm] macro which allows for this to be compiled without any additional tooling.
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> As measured on a STM32WLE5.
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> | Hardware PKA   |             5,211,859 |           10,516,860 |           1,582 B |
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> | [RustCrypto]   |             7,856,436 |           14,303,277 |            49 kiB |
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> | `p256-cm4`     |               442,754 |            1,225,746 |            10 kiB |
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

> This is not yet complete, it lacks interoperability with other targets (via RustCrypto traits or compile-time switches).
>
> — [github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276c…](https://github.com/newAM/p256-cm4/blob/5c6079e0ee063cb6b6a304b657f01eef276cd12a/README.md)

</details>
