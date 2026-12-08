# rust-secp256k1 (the secp256k1 crate, bindings to bitcoin-core/libsecp256k1)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust bindings + C (vendored libsecp256k1)` · `CC0-1.0` · 🟢 active

> Bindings to Bitcoin Core's libsecp256k1: k256's maintainer measured k256 1.8x slower at signing and 2.4x at verification, but in 2020.

| | |
|---|---|
| **Beats** | RustCrypto k256 (pure-Rust secp256k1), version 0.5 with endomorphism optimizations on, as measured in November 2020 by k256's own maintainer |
| **Claimed result** | Xeon E-2286M at 2.40GHz, Turbo Boost off: k256 is ~1.8x slower than rust-secp256k1 at ECDSA signing and ~2.4x slower at verification |
| **Workload** | ECDSA signing and verification on secp256k1 with criterion, one bench file per crate (k256, Parity's libsecp256k1 and rust-secp256k1), endomorphism optimizations enabled in k256 and rust-secp256k1. |
| **Metric** | latency |
| **Hardware** | Intel Xeon E-2286M at 2.40 GHz, Turbo Boost disabled |
| **Measured** | 2020-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any target with a C compiler; libsecp256k1 is portable C89 with 64-bit and 32-bit field and scalar code |
| **Install** | cargo add secp256k1 |
| **Links** | [repository](https://git.rust-bitcoin.org/rust-bitcoin/rust-secp256k1) · [documentation](https://docs.rs/secp256k1) · [benchmark](https://iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library) |

## Verdict

The only published head-to-head is directional and six years old: k256's maintainer wrote in November 2020 that k256 was about 1.8x slower than the libsecp256k1 bindings at ECDSA signing and 2.4x slower at verification on a Xeon E-2286M, with the timings themselves only in a chart. k256 has since added linear-combination ECDSA verification, optional precomputed tables and an optimized LinearCombinationExt, so the size of today's gap is unmeasured.

**Why tier D:** The ratios are stated in text by the baseline's maintainer, which makes them independent of the bindings' authors, and the criterion benchmark repository is public, but the timings are only in a chart image, no rustc version is given, and the run is from 2020.

## Use it when

- Bitcoin and other secp256k1-heavy workloads where ECDSA or Schnorr verification throughput matters
- You want the implementation Bitcoin Core itself uses, with its testing and review
- You need BIP-340 Schnorr, MuSig2 or ElligatorSwift modules that libsecp256k1 ships

## Skip it when

- You need a pure-Rust build or wasm without a C toolchain: use k256
- You need group-level arithmetic (custom protocols, zero-knowledge proofs): libsecp256k1 does not expose it, while k256 does
- You are making a decision on the 2020 numbers alone: rerun the benchmark against current k256

## How it is fast

libsecp256k1 specializes everything to secp256k1: field arithmetic in five 52-bit limbs modulo 2^256 - 0x1000003D1, an addition formula simplified for y^2 = x^3 + 7, safegcd modular inverses, and for verification wNAF with Shamir's trick plus the curve's endomorphism to split the scalar in half; signing uses a large precomputed table of generator multiples accessed with branch-free conditional moves. k256 instead uses complete projective formulas, which are simpler to make constant-time but cost more per operation.

## What it costs

- Needs a C compiler and links a vendored C library
- API limited to high-level operations by design

## Problems with the evidence

- From November 2020 (k256 0.5 era); k256 0.9.5 optimized ECDSA using a linear combination of points, 0.12 added precomputed tables and 0.13.2 an optimized LinearCombinationExt
- The absolute timings exist only as a chart image (read by eye: roughly 125 vs 70 µs signing and 190 vs 80 µs verification for k256 vs rust-secp256k1)
- Written by k256's maintainer; the benchmark repository was last updated in 2022 (k256 0.11, secp256k1 0.22) with no newer results
- Turbo Boost was disabled on a laptop-class Xeon, so absolute times are slower than on current desktops or servers

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Below is a benchmark comparing the ECDSA signing and verification performance of the k256 crate, the pure Rust libsecp256k crate, and the C FFI (rust-) secp256k1 crate which wraps the bitcoin-core/secp256k1 library respectively:
>
> — [iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library](https://iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library)

> The bitcoin-core/secp256k1 C library provides the best performance, but the k256 crate is not substantially slower: it’s ~1.8x slower at signing, and ~2.4x slower at verification, as benchmarked on an Intel® Xeon® E-2286M CPU @ 2.40GHz .
>
> — [iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library](https://iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library)

> The latter were previously patented, but the last remaining patent recently expired allowing us to enable the endomorphism optimizations by default
>
> — [iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library](https://iqlusion.blog/k256-crate-pure-rust-projective-secp256k1-library)

> Benchmarks performed on a Intel(R) Xeon(R) E-2286M  CPU @ 2.40GHz with Turbo Boost disabled.
>
> — [github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224…](https://github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224eb9c5b0938b28a1e33f183d1b/README.md)

> Endomorphism optimizations were enabled for both the `k256` and `rust-secp256k1` crates.
>
> — [github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224…](https://github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224eb9c5b0938b28a1e33f183d1b/README.md)

> k256 = { version = "0.11", features = ["ecdsa", "sha256"] }
>
> — [github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224…](https://github.com/tarcieri/rust-secp256k1-ecdsa-bench/blob/95e043ee8b16224eb9c5b0938b28a1e33f183d1b/Cargo.toml)

> - Optimize ECDSA using linear combination of points ([#380])
>
> — [github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba…](https://github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba0dc9de1231fa9239/k256/CHANGELOG.md)

> - `precomputed-tables` feature ([#697], [#705], [#707])
>
> — [github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba…](https://github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba0dc9de1231fa9239/k256/CHANGELOG.md)

> - Optimized implementation of `LinearCombinationExt` trait ([#974])
>
> — [github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba…](https://github.com/RustCrypto/elliptic-curves/blob/fd4844754fcbf2cd47b65dba0dc9de1231fa9239/k256/CHANGELOG.md)

> `rust-secp256k1` is a wrapper around [libsecp256k1](https://github.com/bitcoin-core/secp256k1), a C library implementing various cryptographic functions using the [SECG](https://www.secg.org/) curve
>
> — [github.com/rust-bitcoin/rust-secp256k1/blob/b7a6ff7ebf1eb4f39383c68…](https://github.com/rust-bitcoin/rust-secp256k1/blob/b7a6ff7ebf1eb4f39383c686c72794aca8557bc6/README.md)

> This repository is archived and has been moved to https://git.rust-bitcoin.org/rust-bitcoin/rust-secp256k1/
>
> — [github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501d…](https://github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501de397fde58ef7142d1/README.md)

> Use secp256k1's efficiently-computable endomorphism to split the P multiplicand into 2 half-sized ones.
>
> — [github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501d…](https://github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501de397fde58ef7142d1/secp256k1-sys/depend/secp256k1/README.md)

> Use a precomputed table of multiples of powers of 16 multiplied with the generator, so general multiplication becomes a series of additions.
>
> — [github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501d…](https://github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501de397fde58ef7142d1/secp256k1-sys/depend/secp256k1/README.md)

> Point addition formula specifically simplified for the curve equation (y^2 = x^3 + 7).
>
> — [github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501d…](https://github.com/rust-bitcoin/rust-secp256k1/blob/fe8b3bec962fc2c7052501de397fde58ef7142d1/secp256k1-sys/depend/secp256k1/README.md)

</details>
