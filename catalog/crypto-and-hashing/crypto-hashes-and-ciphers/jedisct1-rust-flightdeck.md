# flightdeck (FlightDeck deck cipher and Deck-BO AEAD on TurboSHAKE)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> TurboSHAKE-based deck cipher and AEAD that out-runs single-threaded BLAKE3 on Apple silicon but not on AVX-512 x86.

| | |
|---|---|
| **Beats** | BLAKE3 (single-threaded) as a hash and XOF; XKCP, the Keccak team's C code package, for the same FlightDeck and Deck-BO constructions |
| **Claimed result** | Apple M5 Max, largest input: FlightDeck hash 4950 vs BLAKE3 2536 MiB/s, XOF 5224 vs 1492 MiB/s. Zen 4 Ryzen with the widest vectors, largest input: hash 6243 vs BLAKE3 6305 MiB/s, XOF 6173 vs 6720 MiB/s. Against XKCP: 1.5 to 2.8 times as fast on the M5 Max; 6 to 22% faster from 1 MiB on Zen 4 |
| **Workload** | Single-threaded one-shot hashing (32-byte digest of 64 B to 16 MiB) and XOF output (up to 16 MiB from a 32-byte input), plus Deck-BO encryption against XKCP |
| **Metric** | throughput (MiB/s) |
| **Hardware** | Apple M5 Max; AMD Ryzen 7 7700 (Zen 4, AVX-512 and AVX2-only runs) |
| **Last commit** | 2026-11-20 |
| **Platforms** | x86-64 (SSE2/AVX2/AVX-512 runtime dispatch), AArch64 NEON, WebAssembly simd128; no_std |
| **Install** | cargo add flightdeck |
| **Links** | [repository](https://github.com/jedisct1/rust-flightdeck) · [documentation](https://docs.rs/flightdeck) · [benchmark](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md) |

## Verdict

On an Apple M5 Max, keyless FlightDeck hashes long inputs at about 4,950 MiB/s against BLAKE3's 2,536 (the README's 'up to twice as fast') and makes output up to 3.5 times as fast. On a Ryzen 7 7700 with AVX-512, BLAKE3 is as fast or faster at every size (6,305 against 6,243 MiB/s at 16 MiB, 4,976 against 2,308 at 8 KiB), and its XOF is faster too. Against XKCP the crate is 1.5 to 2.8 times as fast on the M5 Max but only 6 to 22% faster from 1 MiB on Zen 4. The keyless hash is not a standard hash function.

**Why tier C:** First-party; the benchmarks are in the repository and the CPUs are named, but there is no toolchain, flags or date.

## Use it when

- You want a Keccak-based deck cipher or AEAD (FlightDeck/Deck-BO) in Rust, especially on AArch64

## Skip it when

- You need a standard hash whose digests other software computes (use TurboSHAKE, KangarooTwelve or BLAKE3)
- Hashing throughput on AVX-512 x86, where BLAKE3 is as fast or faster

## How it is fast

FlightDeck runs several Keccak-p[1600] states in parallel (12-round TurboSHAKE), with runtime-selected SIMD (NEON two- and four-state code, AVX2, AVX-512) and no allocation.

## What it costs

- Non-standard construction compared with SHA-3/TurboSHAKE or BLAKE3 for interoperability

## Problems with the evidence

- The BLAKE3 comparison is single-threaded; BLAKE3 can also use multiple threads
- No toolchain, flags or date
- The keyless hash mode is not standardized and the paper lists it as future work

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Here's `TurboShake128FlightDeck` with an empty key next to [BLAKE3](https://github.com/BLAKE3-team/BLAKE3), each on a single thread
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | FlightDeck, hash |  725 |  1942 |  3614 |   4571 |  4943 |   4950 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | BLAKE3, hash     | 1321 |  1383 |  2502 |   2539 |  2540 |   2536 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | FlightDeck, XOF  |  734 |  3353 |  4851 |   5174 |  5218 |   5224 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | BLAKE3, XOF      | 1178 |  1466 |  1490 |   1494 |  1492 |   1492 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> Past a few hundred bytes, FlightDeck hashes up to twice as fast as BLAKE3, and makes output up to 3.5 times as fast.
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | FlightDeck, hash |  504 |  1431 |  2308 |   5855 |  6274 |   6243 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | BLAKE3, hash     | 1051 |   936 |  4976 |   6325 |  6358 |   6305 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | FlightDeck, XOF  |  494 |  2257 |  4986 |   6084 |  6187 |   6173 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> | BLAKE3, XOF      |  796 |  5606 |  6675 |   6745 |  6726 |   6720 |
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> This crate is 1.5 to 2.8 times as fast, except for hashing 1 KiB, where it's 13% ahead.
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

> From 1 MiB on, this crate is 6 to 22% faster.
>
> — [github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778f…](https://github.com/jedisct1/rust-flightdeck/blob/2639b59d6e87d1826f38fa778fcd003f521ca323/README.md)

</details>
