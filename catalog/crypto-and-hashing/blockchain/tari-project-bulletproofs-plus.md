# tari_bulletproofs_plus (Bulletproofs+ range proofs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Audited Bulletproofs+ range proofs that are 96 bytes smaller and roughly 10 to 15% faster than dalek Bulletproofs for single proofs, but slower to verify aggregated ones.

| | |
|---|---|
| **Beats** | Tari's updated fork of the dalek-cryptography Bulletproofs crate (64-bit range proofs) |
| **Claimed result** | vs the dalek-based Bulletproofs fork: 64-bit range proof generation about 10% faster; single-proof verification about 15% faster; aggregated-proof verification slower; proofs 96 bytes shorter |
| **Workload** | Generating and verifying 64-bit range proofs, single and aggregated |
| **Metric** | proving and verification time (relative) |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; no_std without default features |
| **Install** | cargo add tari_bulletproofs_plus |
| **Links** | [repository](https://github.com/tari-project/bulletproofs-plus) · [documentation](https://docs.rs/tari_bulletproofs_plus) · [benchmark](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md) |

## Verdict

The README gives only rounded, mixed results: proving about 10% faster and single-proof verification about 15% faster, but aggregated proofs verify more slowly; no timings, hardware or harness output are published with them.

**Why tier D:** Directional first-party percentages with no published measurements, although criterion benches exist in the repository.

## Use it when

- Confidential-transaction systems verifying many single range proofs, ideally in batches
- Proof size matters

## Skip it when

- Your workload is dominated by verifying aggregated proofs, which the README says are slower

## How it is fast

Bulletproofs+ replaces the inner-product argument with a weighted inner-product argument that needs fewer group elements, and the implementation supports batch verification, which cuts the marginal cost of each extra proof.

## What it costs

- Slower verification of aggregated proofs

## Problems with the evidence

- Only rounded percentages, with no hardware, timings or date
- The baseline is Tari's own fork of dalek Bulletproofs

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Compared to an [updated fork](https://github.com/tari-project/bulletproofs) of the `dalek-cryptography` [Bulletproofs](https://github.com/dalek-cryptography/bulletproofs) implementation, this Bulletproofs+ implementation is:
>
> — [github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44…](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md)

> **Smaller**. Regardless of the aggregation factor, a Bulletproofs+ proof is 96 bytes shorter.
>
> — [github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44…](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md)

> This implementation generates a non-aggregated 64-bit range proof about 10% faster, with similar speedups for aggregated proofs.
>
> — [github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44…](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md)

> This implementation verifies a single 64-bit range proof about 15% faster.
>
> — [github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44…](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md)

> **Slower to verify aggregated proofs**. This implementation verifies aggregated proofs more slowly.
>
> — [github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44…](https://github.com/tari-project/bulletproofs-plus/blob/58d6c19cbda636b53e44165a3f2cf5574efa080c/README.md)

</details>
