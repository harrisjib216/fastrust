# sha1dc

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Collision-detecting SHA-1 that runs 3.2x to 4.0x faster than RustCrypto's sha1-checked by pairing SHA hardware instructions with a SIMD disturbance-vector filter.

| | |
|---|---|
| **Beats** | sha1-checked 0.11.0-rc.0 (RustCrypto's collision-detecting SHA-1, a direct translation of the C sha1collisiondetection code) |
| **Claimed result** | Throughput in MiB/s, sha1dc vs sha1-checked: Apple M4 2337 vs 721, Graviton4 1335 vs 412, Sapphire Rapids 1511 vs 466, Ice Lake 1275 vs 322, Zen 4 1543 vs 448, Zen 3 1559 vs 418, Cascade Lake (no SHA-NI) 555 vs 330. That is 3.2x to 4.0x with SHA instructions and 1.7x without (derived from page data). Against plain sha1 0.11.0, which does no detection, sha1dc keeps 78% to 89% of the throughput |
| **Workload** | Hashing with SHA-1 collision detection (counter-cryptanalysis for SHAttered-style attacks), as Git needs for object IDs |
| **Metric** | throughput (MiB/s) |
| **Hardware** | Apple M4 laptop; EC2 c8g.metal-24xl (Graviton4), c7i.metal-24xl (Sapphire Rapids), c6i.metal (Ice Lake), c7a.metal-48xl (Zen 4), c6a.metal (Zen 3), c5.metal (Cascade Lake) |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-01 |
| **Platforms** | x86_64 (SHA-NI, AVX2, SSE2) and aarch64 (ARMv8 SHA, NEON) with runtime detection; scalar elsewhere; no_std |
| **Install** | cargo add sha1dc |
| **Links** | [repository](https://github.com/srijs/sha1dc) · [documentation](https://docs.rs/sha1dc) · [benchmark](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md) |

## Verdict

On six machines with SHA instructions sha1dc hashed 3.2x to 4.0x faster than sha1-checked while detecting the same collisions, and 1.7x faster on a CPU without SHA-NI. Detection costs it 16-22% of plain SHA-1 throughput.

**Why tier C:** First-party table over seven named CPUs (EC2 metal instances and an M4 laptop) with crate versions and a benchmark crate in the repository, but no toolchain, flags or date next to the numbers.

## Use it when

- You compute Git-style SHA-1 object IDs and must detect SHAttered-style collisions
- You currently use sha1-checked or the C sha1collisiondetection library

## Skip it when

- You do not need collision detection: plain sha1 has 12% to 28% more throughput
- You can move to a modern hash such as SHA-256 or BLAKE3

## How it is fast

It uses the CPU's SHA-1 instructions for compression, and checks the known disturbance vectors with filter code generated per instruction set (NEON, SSE2, AVX2) by a solver that turns each attack condition into linear equations over message bits.

## What it costs

- The standard hasher reports a detected attack as an error; the mitigate mode returns an alternative digest instead

## Problems with the evidence

- First-party numbers; no compiler version or date beside the table (it was last updated in September 2026)
- sha1-checked was measured at a release candidate, 0.11.0-rc.0

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> These figures compare the crate against two others: [`sha1`], which does no detection at all, and [`sha1-checked`], which detects the same collisions and is a direct translation of the original C code to Rust. Each is at the best it can do on the machine. Throughput is in MiB/s, and as a fraction of the [`sha1`] column.
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Apple M4                  | 2969 (100%) |   2337 (79%) |        721 (24%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Graviton4                 | 1618 (100%) |   1335 (82%) |        412 (25%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Sapphire Rapids           | 1926 (100%) |   1511 (78%) |        466 (24%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Ice Lake                  | 1583 (100%) |   1275 (81%) |        322 (20%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Zen 4                     | 1845 (100%) |   1543 (84%) |        448 (24%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Zen 3                     | 1864 (100%) |   1559 (84%) |        418 (22%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> | Cascade Lake              |  623 (100%) |    555 (89%) |        330 (53%) |
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> [`sha1`] and `sha1dc` both take the SHA-1 instructions of the machine, SHA-NI on x86 and the ARMv8 ones on the M4 and the Graviton4, and differ in whether they detect. The `sha1dc` shortfall from 100% is therefore what detection costs: 16% to 22%, depending on the machine. Cascade Lake predates SHA-NI, so both compute SHA-1 in software there, and detection costs 11%.
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> *The Apple M4 is a laptop; the rest are EC2 metal instances: c8g.metal-24xl (Graviton4), c7i.metal-24xl (Sapphire Rapids), c6i.metal (Ice Lake), c7a.metal-48xl (Zen 4), c6a.metal (Zen 3) and c5.metal (Cascade Lake).*
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

> Two modes are provided, as two separate `Hasher` structs. `Hasher` keeps the standard digest, with output equivalent to a non-detecting SHA-1 implementation. `mitigate::Hasher` computes an alternative digest instead. Both report a detected attack as an error.
>
> — [github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb…](https://github.com/srijs/sha1dc/blob/60595053c59aa293718b1992faf09b729a4ccb6e/README.md)

</details>
