# argon2-rust (pure-Rust Argon2 port with runtime-dispatched SIMD)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust + intrinsics` · `MIT` · 🟢 active

> Pure-Rust Argon2id that hashes a single lane 2.4x faster than RustCrypto's argon2 on a Sapphire Rapids core and beats the C reference's own AVX-512 build.

| | |
|---|---|
| **Beats** | RustCrypto argon2 (default features, so lanes are computed one after another) and rust-argon2 for the crate rows; the phc-winner-argon2 C reference built with its own -march=native AVX-512 code (x86-64) or its portable ref.c (Apple Silicon) for the C rows |
| **Claimed result** | Argon2id against RustCrypto argon2 on Sapphire Rapids (AVX-512 backend): 64 MiB t=1 p=1 23.6 ms vs 57.0 (2.4x); 256 MiB t=1 p=1 99.3 ms vs 253.0 (2.5x); 64 MiB t=3 p=4 23.7 ms vs 133.7 (5.6x). On Apple Silicon (NEON backend): 64 MiB t=1 p=1 14.5 ms vs 22.4 (1.6x); 256 MiB t=1 p=1 66.9 ms vs 93.2 (1.4x); 64 MiB t=3 p=4 13.7 ms vs 65.0 (4.8x). Against rust-argon2 on Sapphire Rapids: 3.6x (64 MiB t=1 p=1) and 8.4x (64 MiB t=3 p=4). Against the C reference's AVX-512 build on EPYC Genoa: 43.93 vs 55.99 ms (1.27x) at 64 MiB t=1 p=1 and 151.59 vs 206.89 ms (1.36x) at 256 MiB t=3 p=4; on Sapphire Rapids 24.9 vs 50.0 ms (2.01x) at 64 MiB t=1 p=1 and 309.9 vs 471.0 ms (1.52x) at 256 MiB t=3 p=1; on an Apple M5 Max against the portable ref.c, 13.64 vs 20.88 ms (1.53x). Against OpenSSL 3.5.5's Argon2: 24.1 vs 85.4 ms (3.5x) at 64 MiB t=1 p=1 |
| **Workload** | Whole Argon2id hashes (version 0x13) at 64 MiB and 256 MiB memory cost, 1 or 3 passes, 1 or 4 lanes; wall-clock medians with the two implementations interleaved rep by rep and the output tags asserted equal on every repetition. |
| **Metric** | time |
| **Hardware** | Intel Sapphire Rapids (GCE c3-standard-4, 4 vCPU); AMD EPYC Zen 4 (Genoa) at 2.55 GHz, 4 vCPU in a Cloudflare Containers standard-4 Firecracker VM; Apple M5 Max (12P + 6E). The crate rows say only 'Apple Silicon' for aarch64. |
| **OS** | macOS 26.5.2 (M5 Max); Linux under Firecracker 6.18.36 (EPYC); GCE Linux (Sapphire Rapids) |
| **Toolchain** | rustc 1.97.1, bench profile with opt-level=3, lto="thin", codegen-units=1; C reference with -O3 (gcc 11.4.0 on the EPYC, Apple cc on the M5 Max), built with its own OPTTARGET=native |
| **Measured** | 2026-08 |
| **Last commit** | 2026-10-05 |
| **Platforms** | x86-64 (runtime AVX-512, AVX2, SSE2/SSSE3 or scalar), aarch64 (NEON or scalar), wasm32 (SIMD128 at compile time); no_std + alloc |
| **Install** | cargo add argon2-rust |
| **Links** | [repository](https://github.com/Brooooooklyn/argon2-rust) · [documentation](https://docs.rs/argon2-rust) · [benchmark](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md) |

## Verdict

With one lane, argon2-rust computes Argon2id 2.4-2.5x faster than RustCrypto's argon2 on a Sapphire Rapids core and 1.4-1.6x faster on Apple Silicon, and it also beats the C reference's own AVX-512 build by 1.25-1.36x on Zen 4. The 4.7-5.6x rows at p=4 compare its worker pool with RustCrypto run lane by lane; RustCrypto argon2 0.6.0, released two weeks after these numbers, added a rayon-based parallel feature that closes part of that gap.

**Why tier C:** First-party. The C-reference rows would rate A (the bench harness is in the repository, with rustc 1.97.1, the bench profile, CPUs, OS, C compiler and a disassembly check of which C kernel ran), but the rows against RustCrypto and rust-argon2, the default this category measures against, come from a harness that is not in the repository and with crate versions unstated.

## Use it when

- Password hashing or key derivation is a measurable share of login or unlock latency and you want more Argon2 memory cost for the same time budget
- You hash with several lanes (p > 1) and want them computed in parallel without pulling in rayon
- You need bit-exact output with the C reference, including Argon2 version 0x10

## Skip it when

- You need an audited implementation: the README says it has not had an independent third-party security audit
- Generic aarch64 Linux builds: the README says rustc does not enable the sha3 target feature there, so the Apple Silicon ratios should not be assumed
- You already use RustCrypto argon2 0.6 with its parallel feature and only multi-lane hashes: the measured p=4 gaps predate that feature

## How it is fast

The block fill is fully unrolled (823 to 574 dynamic instructions per block) with software prefetch of the reference block on the data-independent passes, and is dispatched at run time to AVX-512, AVX2, SSE2 or NEON kernels (the NEON path relies on the SHA-3 XAR rotate-and-XOR instruction). Fixed costs are cut with an mmap arena using transparent huge pages on Linux and a persistent worker pool for lanes > 1, so a t=3, p=4 hash spawns 3 threads instead of the C reference's 48.

## What it costs

- A young crate (1.0 released in August 2026) with far more unsafe SIMD code than RustCrypto's argon2
- Spawns OS threads for lanes > 1; the thread count follows the lanes parameter of strings being verified unless it is capped with a ceiling

## Problems with the evidence

- First-party numbers from the crate author
- The harness for the RustCrypto, rust-argon2 and OpenSSL rows is not in the repository, and the crate versions are not stated; the measurements predate RustCrypto argon2 0.6.0 (2026-08-27)
- The README says the RustCrypto and rust-argon2 crates compute lanes sequentially, so only the p=1 rows compare kernel with kernel
- On an EPYC Genoa the scalar fallback loses to the reference's compiler-vectorised ref.c by up to 11%
- Faster password hashing also helps an attacker who uses the same code; the gain is worth having only if you raise the cost parameters to match

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> The two most-downloaded Argon2 crates on crates.io — [`argon2`](https://crates.io/crates/argon2) (RustCrypto, 41.6M downloads) and [`rust-argon2`](https://crates.io/crates/rust-argon2) (19.7M downloads) — interleaved, tags asserted identical, Argon2id:
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 23.6 ms | 57.0 | 85.8 | **2.4x** | **3.6x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=3, p=4 | 23.7 ms | 133.7 | 199.1 | **5.6x** | **8.4x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 256 MiB, t=1, p=1 | 99.3 ms | 253.0 | 367.3 | **2.5x** | **3.7x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 14.5 ms | 22.4 | 26.7 | **1.6x** | **1.9x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=3, p=4 | 13.7 ms | 65.0 | 83.5 | **4.8x** | **6.1x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 256 MiB, t=1, p=1 | 66.9 ms | 93.2 | 112.2 | **1.4x** | **1.7x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> Both crates compute lanes sequentially even at `p > 1`, so the margin grows with parallelism; the single-thread rows are the honest kernel-vs-kernel comparison.
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | config | rust scalar | rust avx512 | C AVX-512 | C / rust |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 83.30 ms | **43.93 ms** | 55.99 ms | **1.27x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 256 MiB, t=3, p=4 | 266.63 ms | **151.59 ms** | 206.89 ms | **1.36x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 50.0 ms | 24.9 ms | **2.01x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 256 MiB, t=3, p=1 | 471.0 ms | 309.9 ms | **1.52x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 20.64 ms | **13.64 ms** | 20.88 ms | **1.53x** | 1.01x |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | config | OpenSSL 3.5.5 | argon2-rust | speedup |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | 64 MiB, t=1, p=1 | 85.4 ms | 24.1 ms | **3.5x** |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | **M5 Max** | Apple M5 Max, 12P + 6E | 1 and 4 | 128 GiB | macOS 26.5.2 | Apple `cc`, `-O3` |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | **EPYC Genoa** | AMD EPYC (family 25, model 17 = Zen 4), 2.55 GHz, 1 MiB L2/core | 4 vCPU | 12.5 GiB | Cloudflare Containers `standard-4`, Firecracker `6.18.36` | gcc 11.4.0, `-O3` |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> | **Sapphire Rapids** | Intel, `c3-standard-4`, 105 MiB L3 | 4 vCPU | — | GCE | gcc, `-O3` |
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> Rust is `rustc 1.97.1` everywhere, bench profile (`opt-level=3`, `lto="thin"`, `codegen-units=1`).
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> is a portable fallback racing vectorised C and loses by up to 11%.
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> This crate implements security-sensitive cryptographic code and has **not yet received an independent third-party security audit**.
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> `rustc` enables `sha3` for `aarch64-apple-darwin` but **not** for `aarch64-unknown-linux-gnu`, so a generic aarch64 Linux build lowers those rotations another way and should not be assumed to reach these ratios.
>
> — [github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9…](https://github.com/Brooooooklyn/argon2-rust/blob/159c74db31f8fa4625cf6adfb9ca9bab71e614f3/README.md)

> ## 0.6.0 (2026-08-27) ### Added - Detect allocation failures in `hash_password_into` ([#568]) - `parallel` feature ([#547])
>
> — [github.com/RustCrypto/password-hashes/blob/b26f94fc39afe15839caef7d…](https://github.com/RustCrypto/password-hashes/blob/b26f94fc39afe15839caef7d5dd1a505f2d10a4a/argon2/CHANGELOG.md)

</details>
