# SymCrypt Rust (SymCRust, verified with Aeneas and Lean)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (nightly), with AVX2/SSE2 and NEON intrinsics; linked into SymCrypt's C library` · `MIT` · 🟢 active

> Microsoft's Rust port of SymCrypt primitives, formally verified in Lean, measured 1.3-1.4x faster than SymCrypt C for ML-KEM but slower for SHA-2 and AES-GCM.

| | |
|---|---|
| **Beats** | SymCrypt's own C implementations of the same primitives (also OpenSSL, AWS-LC, HACL*, Formosa and libcrux on the same machine) |
| **Claimed result** | ML-KEM encaps/decaps 1.3-1.4x faster than SymCrypt C; ML-DSA verification 2.3-2.5x faster; SHA-3 8% faster; SHA-2 about 40% slower; AES-GCM about 89% of SymCrypt C's throughput; HPKE seal/unseal 5.6x and 4.7x faster than libcrux, with key generation twice slower |
| **Workload** | Per-primitive throughput on 16 KB messages (SHA-2, SHA-3/SHAKE, AES-GCM) and median latency over at least 500 iterations for ML-KEM-768, ML-DSA-65, FrodoKEM-640 and HPKE (ML-KEM-768 / HKDF-SHA256 / AES-128-GCM) |
| **Metric** | throughput and median latency relative to SymCrypt C |
| **Hardware** | Intel Xeon W-2155 (Skylake-SP), AES-NI and AVX2 enabled |
| **Measured** | 2026-09 |
| **Last commit** | 2026-07-12 |
| **Platforms** | x86-64 and AArch64 |
| **Install** | Build from the feature/verifiedcrypto branch of microsoft/SymCrypt (the symcrust crate under SymCRust/ is not on crates.io) |
| **Links** | [repository](https://github.com/microsoft/SymCrypt/tree/feature/verifiedcrypto) · [documentation](https://github.com/microsoft/SymCrypt/blob/c2e575ace0ea4b6b7a4184c1f19b81d1d5b2b5be/README-VERIFIEDCRYPTO.md) · [benchmark](https://arxiv.org/html/2609.15648v1) |

## Verdict

The paper's own numbers are mixed rather than uniformly faster: the Rust port beats SymCrypt C on SHA-3 (8%), ML-KEM encapsulation and decapsulation (1.3-1.4x) and ML-DSA verification (2.3-2.5x), but is about 40% slower on SHA-256, reaches about 89% of C's AES-GCM throughput, and its HPKE key generation is twice as slow as libcrux's. Several of the faster paths are experimental optimizations the authors say are not production-ready.

**Why tier C:** Paper by the code's authors (Microsoft Research and partners) naming the CPU; the Rust benches are in the branch, but the figures are relative-throughput charts and the paper doesn't tie the runs to a toolchain or commit.

## Use it when

- You need ML-KEM or ML-DSA in Rust with machine-checked functional correctness and panic-freedom proofs
- Post-quantum key exchange latency matters and you can build from SymCrypt's verified branch

## Skip it when

- SHA-256 or AES-GCM throughput is your bottleneck: SymCrypt C, OpenSSL and AWS-LC are faster there
- You need a crates.io dependency or a stable-toolchain build

## How it is fast

The ML-KEM NTT uses AVX2 intrinsics and the Keccak permutation is auto-vectorized well by rustc, so the post-quantum paths and SHA-3 run ahead of SymCrypt's portable C; SHA-2 and AES-GCM lack the C library's SIMD-optimized rounds and carry-less multiply pipelining.

## What it costs

- Lives on a feature branch with a nightly toolchain pin
- Verification covers functional correctness and panic freedom, not side-channel leakage

## Problems with the evidence

- First-party paper; most numbers are read from relative-throughput charts with a few stated in text
- ML-DSA, FrodoKEM and HPKE are experimental implementations the authors don't call production-ready
- One Skylake-SP machine; no ARM results are given in text

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> For ML-KEM, SymCrypt Rust with AVX2 intrinsics for the NTT is 1.3 − 1.4 × 1.3{-}1.4\times faster than SymCrypt C for encapsulation and decapsulation across all three parameter sizes, and competitive with OpenSSL.
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> For ML-DSA, SymCrypt Rust matches SymCrypt C’s signing speed and achieves 2.3 − 2.5 × 2.3{-}2.5\times faster verification across all sizes
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> SymCrypt’s Rust code is 8% faster than the C code, about 15% faster than libcrux, and matches AWS-LC
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> For SHA-2, SymCrypt Rust is ∼ 40 {\sim}40 % slower than SymCrypt C, which uses SIMD-optimized compression rounds
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> For AES-GCM, the stitched Rust kernel reaches ∼ 89 {\sim}89 % of SymCrypt’s SSE2 throughput
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> i.e. 5.6 × 5.6\times and 4.7 × 4.7\times faster, though key generation from ML-KEM is twice slower.
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> All benchmarks were collected on the same x86-64 platform (Intel Xeon W-2155 Skylake-SP, AES-NI and AVX2 enabled); throughput is measured on 16 KB messages (asymptotic regime); latency is the median over at least 500 iterations.
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> (Although verified, integrated, and tested, we do not claim our experimental code is production-ready.)
>
> — [arxiv.org/html/2609.15648v1](https://arxiv.org/html/2609.15648v1)

> Our evaluation shows that verified Rust can meet SymCrypt's performance, portability, deployment, and maintainability requirements.
>
> — [arxiv.org/abs/2609.15648](https://arxiv.org/abs/2609.15648)

> This branch of SymCrypt provides formal proofs of functional correctness and panic freedom for selected Rust implementations of cryptographic algorithms.
>
> — [github.com/microsoft/SymCrypt/blob/c2e575ace0ea4b6b7a4184c1f19b81d1…](https://github.com/microsoft/SymCrypt/blob/c2e575ace0ea4b6b7a4184c1f19b81d1d5b2b5be/README-VERIFIEDCRYPTO.md)

</details>
