# bulletproofs (Ristretto range proofs; zkcrypto fork of dalek-cryptography/bulletproofs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Pure-Rust Bulletproofs over Ristretto255 whose 2018 benchmark verified 64-bit range proofs about 2x faster than libsecp256k1's implementation and 4.6x faster than Monero's.

| | |
|---|---|
| **Beats** | The original libsecp256k1-based Bulletproofs implementation (C, with and without the GLV endomorphism) and Monero's 2018 Bulletproofs implementation |
| **Claimed result** | 64-bit range proof on an i7-7800X: proving 7300 µs (AVX2) and 11300 µs (u64) vs 14300 (libsecp+endo), 16800 (libsecp-endo) and 53300 (Monero); verification 1040 / 1490 µs vs 1900, 2080 and 4810 µs, i.e. 1.83x, 2.00x and 4.63x. The IFMA backend gives another 1.5x on a Cannonlake i3-8121U (3x over libsecp, 7x over Monero). |
| **Workload** | Proving and verifying a single 64-bit range proof |
| **Metric** | time (µs) |
| **Hardware** | Intel Skylake-X i7-7800X @ 3.5 GHz, Turbo Boost disabled; Cannonlake i3-8121U for IFMA |
| **Measured** | 2018-10 |
| **Last commit** | 2025-09-13 |
| **Platforms** | Any Rust target; the AVX2 and IFMA speedups come from curve25519-dalek backends on x86-64 |
| **Install** | cargo add bulletproofs |
| **Links** | [repository](https://github.com/zkcrypto/bulletproofs) · [documentation](https://docs.rs/bulletproofs) · [benchmark](https://github.com/zkcrypto/bulletproofs/blob/04bce4e66013ff857ed462fd4206210544101461/README.md) |

## Verdict

The 2018 table supports 'approximately twice as fast': 64-bit range-proof verification took 1040 µs against 1900 µs (libsecp with endomorphism) and 2080 µs (without), and 4810 µs for Monero. Those are eight-year-old measurements with curve25519-dalek 1.x-era code, Monero has since replaced Bulletproofs with Bulletproofs+, and the 'fastest ever' label has not been re-checked against newer implementations.

**Why tier C:** First-party table with the CPU stated (i7-7800X, Turbo Boost disabled) and criterion benchmarks in the crate, but no toolchain, no code for the C and Monero runs, and from 2018.

## Use it when

- You need range proofs or R1CS proofs over Ristretto255 in Rust

## Skip it when

- You need compatibility with secp256k1-based systems such as Bitcoin sidechains or Monero, which use other curves or Bulletproofs+

## How it is fast

It uses curve25519-dalek's Ristretto group with the parallel Edwards formulas in its AVX2 (and IFMA) backends, and multiscalar multiplication for the verifier's single large check.

## What it costs

- Proofs are over Ristretto255, so they do not interoperate with secp256k1 proofs
- The R1CS constraint-system API is marked as under development

## Problems with the evidence

- Numbers from 2018 with curve25519-dalek 1.x-era backends; not re-measured since
- Monero's Bulletproofs implementation in the table has been replaced by Bulletproofs+ (2022)
- Different groups (ristretto255 vs secp256k1 vs ed25519) are compared
- Crate published from the zkcrypto fork of the original dalek-cryptography repository
- The HashWires authors at Novi Financial, who propose a competing range-proof scheme, ran bulletproofs 4.0.0 around June 2021 on a MacBook Pro with a 2.4 GHz 8-core Core i9: a 64-bit range proof took 12,099 µs to prove and 1,555 µs to verify, or 6,516 and 938 µs with AVX2, in line with the README's own figures, but they did not time libsecp256k1 or Monero, so the speedup over those is not retested.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-10</summary>

> This library implements Bulletproofs using [Ristretto][ristretto], using the `ristretto255` implementation in [`curve25519-dalek`][curve25519_dalek].  When using the [parallel formulas][parallel_edwards] in the `curve25519-dalek` AVX2 backend, it can verify 64-bit rangeproofs **approximately twice as fast** as the original `libsecp256k1`-based Bulletproofs implementation.
>
> — [github.com/zkcrypto/bulletproofs/blob/04bce4e66013ff857ed462fd42062…](https://github.com/zkcrypto/bulletproofs/blob/04bce4e66013ff857ed462fd4206210544101461/README.md)

> The following table gives comparative timings for proving and verification of a 64-bit rangeproof on an Intel Skylake-X i7-7800X (@3.5GHz, Turbo Boost disabled).  Times are in microseconds (lower is better), with the relative speed compared to the fastest implementation.  | Implementation | Group            | Proving (μs) |       rel | Verification (μs) |       rel | |----------------|------------…
>
> — [github.com/zkcrypto/bulletproofs/blob/04bce4e66013ff857ed462fd42062…](https://github.com/zkcrypto/bulletproofs/blob/04bce4e66013ff857ed462fd4206210544101461/README.md)

> The benchmarks were run on a MacBook Pro2.4 GHz 8-Core Intel Core i9 CPU with 32GB or RAM.
>
> — [github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0…](https://github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0947f0a111311e/README.md)

> | Bulletproofs            | 71          | 12099      | 1555         | | Bulletproofs AVX2       | 36          | 6516       | 938          |
>
> — [github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0…](https://github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0947f0a111311e/README.md)

> Efficiency comparison (in microseconds) between Bulletproofs with and without AVX2 support, and HashWires for 64-bit  integers, different bases and hash functions.
>
> — [github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0…](https://github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0947f0a111311e/README.md)

> bulletproofs = "4.0.0"
>
> — [github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0…](https://github.com/novifinancial/hashwires/blob/473f726f243c8ac1329d9eccda0947f0a111311e/Cargo.toml)

</details>
