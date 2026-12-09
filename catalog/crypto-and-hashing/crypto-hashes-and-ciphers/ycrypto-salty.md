# salty (Ed25519 for Cortex-M4/M33, Haase assembly field arithmetic)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with Cortex-M assembly` · `Apache-2.0 OR MIT` · 🟢 active

> Ed25519 for microcontrollers; its UMAAL-assembly backend signs in 8.5M cycles vs 52.6M for its TweetNaCl transcription on a Cortex-M33, but nothing is compared with dalek or C.

| | |
|---|---|
| **Beats** | salty's own portable backend, a Rust transcription of TweetNaCl's Ed25519 (the slow-motion feature), on the same LPC55S69; no comparison with ed25519-dalek or a C library is published |
| **Claimed result** | NXP LPC55S69 at 96Mhz, tweetnacl backend: signing prehashed message 52,632,954 cycles, verifying 100,102,158 cycles, code size 19,724 bytes; haase backend: signing 8,547,161 cycles, verifying 16,046,465 cycles, code size similar. About 6.2x fewer cycles for both, roughly 89 ms vs 548 ms per signature at 96 MHz (derived from page data) |
| **Workload** | Ed25519 signing of a prehashed message and its verification on the microcontroller, in cycles. |
| **Metric** | CPU cycles per sign and verify; code size |
| **Hardware** | NXP LPC55S69 (Cortex-M33) at 96 MHz |
| **OS** | bare metal |
| **Last commit** | 2026-03-23 |
| **Platforms** | Cortex-M4 and Cortex-M33 for the fast backend; portable TweetNaCl-derived code elsewhere |
| **Install** | cargo add salty |
| **Links** | [repository](https://github.com/ycrypto/salty) · [documentation](https://docs.rs/salty) · [benchmark](https://github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70665/src/lib.rs) |

## Verdict

The fast backend does cut signing from 52,632,954 to 8,547,161 cycles and verification from 100,102,158 to 16,046,465 (about 6.2x) on a 96 MHz Cortex-M33. But the baseline is the crate's own transcription of TweetNaCl, a library written for size and auditability rather than speed, not ed25519-dalek or an optimised C library, and the numbers are undated with no toolchain.

**Why tier C:** First-party numbers in the crate documentation, with chip and clock but no rustc version, optimisation level, run count or date, and no benchmark code referenced.

## Use it when

- Ed25519 on Cortex-M4 or M33 security keys and firmware where a no_std, allocation-free signer is needed, and TweetNaCl-level code is too slow: about 8.5M vs 52.6M cycles per signature

## Skip it when

- You need an audited library: the README calls salty work in progress and unaudited
- Other architectures, where only the slow portable backend is available
- You have not benchmarked ed25519-dalek or a C library on your chip: no such comparison is published

## How it is fast

Most of Ed25519's time is in arithmetic modulo 2^255-19. The default backend on Cortex-M4/M33 uses Bjoern Haase's hand-written field arithmetic built on the UMAAL instruction (32x32+32+32 to 64 bits without overflow), instead of TweetNaCl's 16-limb schoolbook code, which was written for size and auditability.

## What it costs

- Assembly field arithmetic is opaque and specific to Cortex-M4/M33
- The fast path depends on UMAAL, which Cortex-M0/M3 lack

## Problems with the evidence

- The baseline is the crate's own slow backend; no external baseline
- Undated numbers without toolchain or optimisation settings

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> The `tweetnacl` implementation is portable but quite slow, and the `haase` implementation, which makes use of the `UMAAL` assembly instruction, which is only available on Cortex-M4 and Cortex-M33 microcontrollers.
>
> — [github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70…](https://github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70665/src/lib.rs)

> Current numbers on an NXP LPC55S69 running at 96Mhz, with "tweetnacl" implementation: - signing prehashed message: 52,632,954 cycles - verifying said message: 100,102,158 cycles - code size for this: 19,724 bytes
>
> — [github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70…](https://github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70665/src/lib.rs)

> Current numbers on an NXP LPC55S69 running at 96Mhz, with "haase" implementation: - signing prehashed message: 8,547,161 cycles - verifying said message: 16,046,465 cycles - code size: similar
>
> — [github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70…](https://github.com/ycrypto/salty/blob/c7d3975b5c0e232391373446df657c5f62a70665/src/lib.rs)

</details>
