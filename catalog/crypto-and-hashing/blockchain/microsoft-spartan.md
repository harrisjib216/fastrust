# Spartan (libspartan zkSNARK)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (curve25519-dalek)` · `MIT` · 🟢 active

> Transparent zkSNARK library whose CRYPTO 2020 paper reported provers 36-152x faster than other transparent SNARKs of the time.

| | |
|---|---|
| **Beats** | Other transparent SNARKs of 2019-2020 (Ligero, Aurora, Fractal, Hyrax, Bulletproofs) and Groth16 with trusted setup |
| **Claimed result** | Prover speedups of 36–152× and verification speedups of 3.6–1326× over other transparent SNARKs; prover 2× faster than the state-of-the-art trusted-setup zkSNARK for arbitrary R1CS and 16× for data-parallel workloads (CRYPTO 2020 paper) |
| **Workload** | Prove and verify satisfiability of R1CS instances of increasing size |
| **Metric** | Prover and verifier time |
| **Measured** | 2020 |
| **Last commit** | 2026-09-14 |
| **Platforms** | Anywhere Rust builds; the README builds with nightly Rust |
| **Install** | cargo add spartan |
| **Links** | [repository](https://github.com/microsoft/Spartan) · [documentation](https://eprint.iacr.org/2019/550) · [benchmark](https://github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad467598d9/README.md) |

## Verdict

The README repeats the CRYPTO 2020 paper: among transparent SNARKs, prover speedups of 36-152x and verifier speedups of 3.6-1326x, and a prover 2x faster than the state-of-the-art trusted-setup zkSNARK (16x on data-parallel workloads). Those figures compare research implementations from 2019-2020; Groth16 provers and transparent systems have improved a lot since, and the comparative setup is only in the paper, not the repository.

**Why tier C:** First-party, peer-reviewed numbers summarised in the README; benches are in the repository, but the cross-system comparison (Section 9 of the paper) used other projects' code and is not reproducible from here.

## Use it when

- You need a transparent (no trusted setup) proof system for R1CS and want a readable reference implementation

## Skip it when

- You need production-hardened, audited proving infrastructure
- You compare against current Groth16 or Plonkish provers, which the 2020 figures do not cover

## How it is fast

Spartan proves R1CS with the sum-check protocol and a sparse polynomial commitment (computation commitments), so the prover does work linear in the number of constraints and uses ristretto255 group operations instead of FFTs over large fields; the verifier is sub-linear after a one-time preprocessing of the circuit.

## What it costs

- Larger proofs than Groth16 or Bulletproofs
- Research-grade library

## Problems with the evidence

- Comparison figures come from a 2020 paper against 2019-2020 implementations
- README profiler numbers are single-core on a Surface Laptop 3 under WSL2 and do not include the baselines

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> The details of the Spartan proof system are described in our [paper](https://eprint.iacr.org/2019/550) published at [CRYPTO 2020](https://crypto.iacr.org/2020/).
>
> — [github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad4…](https://github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad467598d9/README.md)

> Among transparent SNARKs, Spartan offers the fastest prover with speedups of 36–152× depending on the baseline, produces proofs that are shorter by 1.2–416×, and incurs the lowest verification times with speedups of 3.6–1326×.
>
> — [github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad4…](https://github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad467598d9/README.md)

> When compared to the state-of-the-art zkSNARK with trusted setup, Spartan’s prover is 2× faster for arbitrary R1CS instances and 16× faster for data-parallel workloads.
>
> — [github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad4…](https://github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad467598d9/README.md)

> performance is from running the profilers on a Microsoft Surface Laptop 3 on a single CPU core of Intel Core i7-1065G7 running Ubuntu 20.04 (atop WSL2 on Windows 10).
>
> — [github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad4…](https://github.com/microsoft/Spartan/blob/d62b961f9497e3c07a921b6da1457cad467598d9/README.md)

</details>
