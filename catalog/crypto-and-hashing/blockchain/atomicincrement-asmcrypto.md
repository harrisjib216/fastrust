# asmcrypto (8-lane AVX-512 secp256k1 ecrecover and Keccak-256)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> AVX-512 IFMA batch ecrecover for Ethereum nodes: about 1.4x libsecp256k1's per-signature throughput on one Zen 5 core when eight signatures are processed together.

| | |
|---|---|
| **Beats** | libsecp256k1 (the C library behind Bitcoin Core, through the secp256k1 0.29 crate) recovering eight signatures one after another on the same core |
| **Claimed result** | Single Zen 5 core (AMD 9955HX), target-cpu=native: ECDSA batch recovery ~125 000 ns per 8 vs libsecp256k1 x 8 ~174 000 ns (~15.6 vs ~21.8 µs per lane, ~64 vs ~46 krecov/s; ~1.4× faster per lane); ~3.4× faster than its own scalar path. Keccak-256 batch ~0.24 µs per 8 vs ~1.46 µs for 8 scalar hashes (6× throughput) |
| **Workload** | secp256k1 public-key recovery plus Keccak-256 address derivation for eight signatures, and eight independent Keccak-256 hashes |
| **Metric** | ns per 8-batch (Criterion) |
| **Hardware** | AMD Ryzen 9955HX (Zen 5, AVX-512 IFMA) in a mini PC, single core |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native"; secp256k1 crate 0.29; rustc version not stated |
| **Last commit** | 2026-03-20 |
| **Platforms** | x86-64 with AVX-512 IFMA (tuned for Zen 5); binaries are built for the host CPU |
| **Install** | cargo add asmcrypto (build with -C target-cpu=native on an AVX-512 IFMA machine) |
| **Links** | [repository](https://github.com/atomicincrement/asmcrypto) · [documentation](https://docs.rs/asmcrypto) · [benchmark](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md) |

## Verdict

On one Zen 5 core, recovering eight Ethereum addresses in one AVX-512 IFMA batch took about 125 µs against about 174 µs for eight sequential libsecp256k1 recoveries, about 1.4x per lane; the Criterion bench calls libsecp256k1 through the secp256k1 crate in the same process. The gain is modest and specific: it needs AVX-512 IFMA, a target-cpu=native build and eight independent signatures at once, and the README warns performance is terrible on older hardware. The 6x Keccak figure is only against the crate's own scalar Keccak, not tiny-keccak or sha3.

**Why tier C:** First-party; Criterion benches with k256 and secp256k1 baselines are in the repository and the CPU and RUSTFLAGS are stated, but figures are rounded ('~'), the rustc version is not given and there are no committed results.

## Use it when

- Ethereum transaction-validation pipelines on Zen 5 or other AVX-512 IFMA hosts that can batch eight signatures

## Skip it when

- Hardware without AVX-512 IFMA, or virtualised cloud CPUs, where the README warns it is slow
- Single signatures or code that must run portably: use libsecp256k1 or k256

## How it is fast

Eight independent recoveries run in the eight 64-bit lanes of 512-bit ZMM registers, with Montgomery field multiplication on AVX-512 IFMA, batched modular inversion and affine conversion, and an 8-lane Keccak permutation, so there are no cross-lane dependencies.

## What it costs

- Not portable; constant-time properties not discussed (recovery uses public data)

## Problems with the evidence

- One CPU model; approximate figures with no committed results
- Keccak speedup is against its own scalar code
- Requires a host-specific build (target-cpu=native in .cargo/config.toml)
- Young, single-vendor crate with one release

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> > Benchmarks run on a single core (Zen 5 / AVX-512, `RUSTFLAGS="-C target-cpu=native"`). > Minisform A2 Mini PC AMD 9955HX.
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> | **asmcrypto batch × 8 (this crate)** | **~125 000** | **~15.6** | **~64** | | secp256k1 C library × 8 (sequential) | ~174 000 | ~21.8 | ~46 |
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> The AVX-512 batch path is **~1.4× faster per lane** than the highly-tuned libsecp256k1 C library, and **~3.4× faster** than eight sequential scalar recoveries.
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> | **asmcrypto batch × 8 (this crate)** | **~0.24** | **~30** | | scalar keccak256 × 8 (sequential) | ~1.46 | ~182 |
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> **6× throughput** over eight sequential hashes on identical hardware.
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> Note that performance will be terrible if you run this on legacy hardware!
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/README.md)

> secp256k1 = { version = "0.29", features = ["recovery", "global-context"] }
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/Cargo.toml)

> let sig = RecoverableSignature::from_compact(&compact, recid).expect("secp256k1 sig");
>
> — [github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719…](https://github.com/atomicincrement/asmcrypto/blob/4c322e46d06feeda81660b719d52939de1d6031e/benches/ecdsa.rs)

</details>
