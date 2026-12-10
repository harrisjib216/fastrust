# ed25519-wasm

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust bindings over C (a bundled lib25519 subset with libsodium field arithmetic, prebuilt as a static wasm library with Zig)` · `MIT` · 🟢 active

> Ed25519 signatures for Rust code compiled to WebAssembly, backed by lib25519; the author measures it 1.4x faster than libsodium's wasm build at signing and 1.1x at verifying.

| | |
|---|---|
| **Beats** | libsodium's Ed25519 compiled to WebAssembly, run under the same Wasmtime 45.0.2 |
| **Claimed result** | Ed25519 sign 128 B: 15.1 us vs 21.4 us for libsodium wasm (1.4x slower); verify 128 B: 49.1 us vs 53.1 us (1.1x slower). RustCrypto p256 ECDSA is 16.2x slower to sign and 5.6x slower to verify; RustCrypto rsa RSA-2048 signing is 212x slower |
| **Workload** | Ed25519 signing and verification of a 128-byte message in WebAssembly, compared with libsodium's wasm build and with other signature algorithms (P-256, ML-DSA-44, RSA) from RustCrypto and Zig's standard library |
| **Metric** | median time per operation |
| **Hardware** | Apple M4 |
| **Toolchain** | Wasmtime 45.0.2; lib25519 compiled to wasm32-freestanding with Zig |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-26 |
| **Platforms** | wasm32 targets only (wasm32-unknown-unknown, wasm32-wasip1, wasm32-wasip2); build.rs links the C archive only when the target is wasm32 |
| **Install** | cargo add ed25519-wasm |
| **Links** | [repository](https://github.com/jedisct1/rust-ed25519-wasm) · [documentation](https://docs.rs/ed25519-wasm) · [benchmark](https://github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dcd1d2ad06d18a6b50/README.md#performance) |

## Verdict

The author's table does show it ahead of libsodium's WebAssembly build, but only by 1.4x for signing and 1.1x for verification, on one machine, with no benchmark code in the repository. The Rust-native Ed25519 crates (ed25519-dalek, ed25519-compact) are not in the table, so the comparison says nothing about the usual Rust default, and the speed comes from lib25519's C code compiled with Zig rather than from Rust. The author's own advice is to keep using libsodium if you already ship it.

**Why tier C:** First-party README table and the author's release blog post; runtime and CPU (Apple M4) are named, but the benchmark harness, compiler flags and the libsodium build used are not published.

## Use it when

- You need only Ed25519 signing or verification from Rust compiled to WebAssembly and pay per unit of wasm CPU time
- You would otherwise ship the whole of libsodium to wasm just for signatures

## Skip it when

- You already ship libsodium in your wasm module; the author recommends keeping it, and the gap is 1.1x for verification
- You target native code: the crate only links its library for wasm32
- You need a pure-Rust dependency without a bundled C archive

## How it is fast

It links a prebuilt WebAssembly static library of lib25519's Ed25519 code (with libsodium's 51-bit-limb field arithmetic) built with Zig, so the hot loops are tuned C code compiled straight to wasm rather than a general crypto toolbox.

## What it costs

- Ships a prebuilt C static library (wasm-libs/libed25519.a); rebuilding it needs Zig
- Only the one-shot Ed25519 API; no batch verification or other primitives

## Problems with the evidence

- No benchmark harness in the repository, so the numbers can't be rerun as published
- The Rust-native defaults (ed25519-dalek, ed25519-compact) aren't measured; the other Rust rows are different algorithms (P-256, ML-DSA, RSA)
- One machine (Apple M4) and one runtime (Wasmtime 45.0.2); the libsodium wasm build's version and flags aren't stated
- The crate's author also maintains libsodium, the baseline, so both sides of the comparison are first-party

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were run under Wasmtime 45.0.2, using 128-byte messages.
>
> — [github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dc…](https://github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dcd1d2ad06d18a6b50/README.md)

> | Ed25519 / this crate                   |   15.1 us |     49.1 us |               1.0x |                 1.0x | | Ed25519 / libsodium wasm               |   21.4 us |     53.1 us |        1.4x slower |          1.1x slower | | ECDSA-P256/SHA-256 / RustCrypto `p256` |    245 us |      277 us |       16.2x slower |          5.6x slower |
>
> — [github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dc…](https://github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dcd1d2ad06d18a6b50/README.md)

> | RSA-2048 / RustCrypto `rsa`            |   3.21 ms |      171 us |        212x slower |          3.5x slower |
>
> — [github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dc…](https://github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dcd1d2ad06d18a6b50/README.md)

> `build.rs` links `wasm-libs/libed25519.a` for `wasm32` targets.
>
> — [github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dc…](https://github.com/jedisct1/rust-ed25519-wasm/blob/fcdf74d18acaa19f8c8a14dcd1d2ad06d18a6b50/README.md)

> But ed25519-wasm is slightly faster: 15.1 microseconds to sign and 49.1 microseconds to verify a 128-byte message on Apple M4.
>
> — [00f.net/2026/06/17/ed25519-wasm-signatures/](https://00f.net/2026/06/17/ed25519-wasm-signatures/)

> It’s backed by lib25519, compiled to WebAssembly using Zig, linked to Rust bindings
>
> — [00f.net/2026/06/17/ed25519-wasm-signatures/](https://00f.net/2026/06/17/ed25519-wasm-signatures/)

> If you already ship libsodium to WebAssembly, keep using it. The WebAssembly build performs well, and libsodium remains a good default crypto toolbox.
>
> — [00f.net/2026/06/17/ed25519-wasm-signatures/](https://00f.net/2026/06/17/ed25519-wasm-signatures/)

</details>
