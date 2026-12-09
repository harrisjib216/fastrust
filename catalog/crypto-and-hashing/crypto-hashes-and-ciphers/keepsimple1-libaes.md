# libaes (AES-CBC/CFB in safe Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> Dependency-free AES-CBC/CFB port of OpenSSL's portable C core; 3.5x faster than RustCrypto aes 0.6 + block-modes in 2021, a comparison that predates aes's runtime AES-NI detection.

| | |
|---|---|
| **Beats** | RustCrypto aes 0.6 + block-modes 0.7 (AES-128-CBC) as of January 2021, built without target-feature flags |
| **Claimed result** | AES-128 CBC, criterion: encrypt 641.24 ns (libaes) vs 2.2125 us (aes + block-modes); decrypt 679.57 ns vs 2.4985 us. The bench README says more than 300% faster and the libaes README more than 3X faster. |
| **Workload** | AES-128-CBC encryption and decryption of one small message in a criterion loop |
| **Metric** | time per operation (criterion median) |
| **Hardware** | MacBook Pro Mid-2015 |
| **OS** | macOS |
| **Toolchain** | Rust 1.49, cargo bench, criterion 0.3; aes 0.6.0, block-modes 0.7.0, libaes 0.6.0 |
| **Measured** | 2021-01 |
| **Last commit** | 2023-10-01 |
| **Platforms** | Any Rust target; no dependencies; MSRV 1.46 |
| **Install** | cargo add libaes |
| **Links** | [repository](https://github.com/keepsimple1/libaes) · [documentation](https://docs.rs/libaes) · [benchmark](https://github.com/keepsimple1/libaes-utils/blob/1f8f190ed612743afb51642b3d2f91fff50845ef/README.md) |

## Verdict

The 3.5x lead is from January 2021 (Rust 1.49), against aes 0.6, which used AES-NI only when built with explicit target features and otherwise fell back to its constant-time bitsliced software path. Current aes releases detect AES-NI at runtime and block-modes was replaced by the cbc crate. Nobody has re-measured, so the claim is stale; libaes is also a port of OpenSSL's table-based aes_core.c, which is not constant-time.

**Why tier A:** Public criterion bench (benches/cbc.rs in libaes-utils), Rust 1.49 and the machine (MacBook Pro Mid-2015) stated; first-party.

## Use it when

- You need AES-CBC/CFB with zero dependencies and accept a table-based implementation
- You target a platform without AES instructions and timing side channels are not in your threat model

## Skip it when

- Side-channel resistance matters: table lookups leak key-dependent cache timing
- You run on x86-64 or ARMv8 with AES instructions, where current RustCrypto aes uses them at runtime
- You need authenticated encryption (AES-GCM, ChaCha20-Poly1305) rather than raw CBC/CFB

## How it is fast

It ports OpenSSL 1.1.1's portable aes_core.c, which uses precomputed T-table lookups, while RustCrypto's software fallback is a constant-time bitsliced (fixslice) implementation that does more work per block. Neither uses AES-NI in this comparison.

## What it costs

- Not constant-time (T-table lookups)
- Only CBC and CFB128 modes; no authenticated encryption

## Problems with the evidence

- Measured in January 2021 against aes 0.6/block-modes 0.7; both have since been superseded (aes 0.8 with runtime CPU detection, cbc instead of block-modes)
- Not re-measured since; the README still cites the 2021 number
- Single small-message benchmark on one 2015 laptop

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> This is a small implementation of AES in safe Rust, with no dependencies. The core algorithm is ported from AES core of [OpenSSL 1.1.1 stable](https://github.com/openssl/openssl/blob/OpenSSL_1_1_1-stable/crypto/aes/aes_core.c). It is hardware-independent and fast (for example, as of January 2021, its AES-128 CBC mode is more than 3X faster than RustCrypto [`aes`](https://crates.io/crates/aes) + [`…
>
> — [github.com/keepsimple1/libaes/blob/e45afaa1e9f248375e797a52eaf40eeb…](https://github.com/keepsimple1/libaes/blob/e45afaa1e9f248375e797a52eaf40eeb0ba8515a/README.md)

> We run benchmark using `criterion` with `libaes` against `RustCrypto` crates `aes` + `block-modes`. The code is here.  The current result on MacBook Pro Mid-2015 with Rust 1.49, running `cargo bench`:  ```text libaes 128 cbc encrypt  time:   [639.89 ns 641.24 ns 642.72 ns] aes-block-modes 128 cbc encrypt                         time:   [2.2069 us 2.2125 us 2.2193 us]  libaes 128 …
>
> — [github.com/keepsimple1/libaes-utils/blob/1f8f190ed612743afb51642b3d…](https://github.com/keepsimple1/libaes-utils/blob/1f8f190ed612743afb51642b3d2f91fff50845ef/README.md)

> aes = "0.6.0" block-modes = "0.7.0"
>
> — [github.com/keepsimple1/libaes-utils/blob/1f8f190ed612743afb51642b3d…](https://github.com/keepsimple1/libaes-utils/blob/1f8f190ed612743afb51642b3d2f91fff50845ef/Cargo.toml)

</details>
