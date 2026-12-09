# scrypt-opt (SIMD scrypt, against John the Ripper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> AVX2/AVX-512 scrypt with pipelined BlockMix: 9-11% more throughput than John the Ripper on a Ryzen 7950X and 53-61% more on a 64-thread EPYC.

| | |
|---|---|
| **Beats** | A native John the Ripper build with AVX512VL (C), the scrypt implementation the author compares against; RustCrypto's scrypt crate is not benchmarked |
| **Claimed result** | N=16384 r=8: Ryzen 9 7950X scrypt-opt 1320 (+10.46%) vs john 1195 c/s; EPYC 9334 4501 (+60.69%) vs john --test 2801. N=131072 r=8: 7950X 150 (+8.70%) vs 138; EPYC 536 (+53.14%) vs 350 |
| **Workload** | scrypt hash throughput at N=2^10 to 2^17 and r=1/8/16 with all cores, against JtR's mask/test modes |
| **Metric** | hashes per second (c/s) |
| **Hardware** | AMD Ryzen 9 7950X; AMD EPYC 9334 (also i7-11370H, Azure Cobalt 100) |
| **OS** | Linux (glibc) |
| **Last commit** | 2025-10-17 |
| **Platforms** | x86-64 with AVX2 (AVX-512F with Rust 1.89+); portable-simd on nightly for others |
| **Install** | cargo add scrypt-opt |
| **Links** | [repository](https://github.com/eternal-flame-AD/scrypt-opt) · [documentation](https://docs.rs/scrypt-opt) · [benchmark](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md) |

## Verdict

At N=16384, r=8 the pipelined scrypt-opt computed 1320 hashes/s on a Ryzen 9 7950X with 16 threads against 1195 for John the Ripper with 32 (+10.46%), and 4501 against 2801 on a 64-thread EPYC 9334 (+60.69%); at N=131072 the gains are +8.7% and +53.14%. The author notes single-shot latency is comparable to JtR and the gain comes from pipelining on machines with high memory bandwidth. The more common Rust default, RustCrypto's scrypt, is not measured.

**Why tier C:** First-party throughput tables on named hardware (stock configuration, glibc builds) with memory-bandwidth utilisation; the bench commands are in the README but the rustc version and JtR version are not given.

## Use it when

- Bulk scrypt work: proof-of-work, mining-style workloads, password auditing

## Skip it when

- Password hashing in production: the author says it is not audited and does not recommend it for that

## How it is fast

Hand-tuned AVX2/AVX-512 Salsa20/8 cores, and RoMix split into a front half (filling the N-block table) and a back half (data-dependent reads) so one hash's front runs interleaved with another's back, keeping memory bandwidth busy.

## What it costs

- Not audited; AVX2 or better required for the fast paths

## Problems with the evidence

- Baseline is John the Ripper, not RustCrypto's scrypt
- Gains are small on the desktop CPU and large only on the many-core server

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Differences are computed against a native JtR build with AVX512VL enabled.
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> | Ryzen 9 7950X | 16      | scrypt-opt  | 16384 (14)  | 8   | 1320 (+10.46%) | 44.29/63.34 (69.93%)     | | Ryzen 9 7950X | 32      | john --mask | 16384 (14)  | 8   | 1195           |                          |
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> | Ryzen 9 7950X | 16      | scrypt-opt  | 131072 (17) | 8   | 150  (+8.70%)  | 40.27/63.34 (63.57%)     | | Ryzen 9 7950X | 32      | john --mask | 131072 (17) | 8   | 138            |                          |
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> | EPYC 9334     | 64      | scrypt-opt  | 16384 (14)  | 8   | 4501 (+60.69%) | 151.03/195.91 (77.09%)   | | EPYC 9334     | 64      | john --test | 16384 (14)  | 8   | 2801           |                          |
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> | EPYC 9334     | 64      | scrypt-opt  | 131072 (17) | 8   | 536  (+53.14%) | 143.88/195.91 (73.44%)   | | EPYC 9334     | 64      | john --mask | 131072 (17) | 8   | 350            |                          |
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> - Latency of scrypt-opt is comparable to a native JtR build, pipelined throughput is ~1.5-2x faster than single-shot version on machines with high memory bandwidth.
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

> this is _NOT_ audited cryptography and thus I can't recommend it for password hashing.
>
> — [github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130…](https://github.com/eternal-flame-AD/scrypt-opt/blob/db7f82a7d8a8d5b79b98130d0248cc9c6495c15b/README.md)

</details>
