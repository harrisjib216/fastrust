# STHash

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (safe, portable)` · `ISC` · 🟢 active

> Keyed hash for large data built from NH, Poly1305 and KMAC that hashes 1 MB 2.4-5.8x faster than keyed BLAKE3.

| | |
|---|---|
| **Beats** | Keyed BLAKE3 (blake3 crate), BLAKE2bp (blake2b_simd) and HMAC-SHA512 (RustCrypto) |
| **Claimed result** | 1 MB input, BLAKE3 vs STHash: Apple M1 646 vs 119 µs (5.4x), Zen4 Ryzen 7700 148 vs 61 µs (2.4x), Zen2 212 vs 71 µs (3.0x); BLAKE2bp vs STHash 2.5-5.4x on 11 machines; HMAC-SHA512 vs STHash 5-24x |
| **Workload** | Hash a 1,000,000-byte buffer with a keyed hash |
| **Metric** | time per 1 MB (µs) |
| **Hardware** | Apple M1, AMD Zen2, AMD Ryzen 7700 (Zen4), Core i9 2.9GHz, Xeon E5-1650 v4, ARMv8 and ARMv7 boards, and others |
| **OS** | macOS, Ubuntu, Debian, Raspbian, OpenBSD and CentOS |
| **Toolchain** | Cargo release profile with LTO, codegen-units=1 and opt-level=3 |
| **Measured** | 2023-05 |
| **Last commit** | 2026-09-25 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add sthash |
| **Links** | [repository](https://github.com/jedisct1/rust-sthash) · [documentation](https://docs.rs/crate/sthash) · [benchmark](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md) |

## Verdict

Hashing 1 MB, STHash took 61 µs against 148 µs for keyed BLAKE3 on a Ryzen 7700 (2.4x) and 119 µs against 646 µs on an Apple M1 (5.4x), and beat BLAKE2bp by 2.5-5.4x and HMAC-SHA512 by 5-24x across a dozen machines. The bench is sound (input built outside the timed closure, single-threaded BLAKE3). STHash is a different kind of function: an NH/Poly1305 universal hash finalised with KMAC, secure only with a secret seed, so it replaces keyed BLAKE3 or HMAC for large-input MACs and cache keys, not unkeyed hashing.

**Why tier C:** First-party tables over many machines with the criterion bench in the repository; rows were added from 2019 to 2023 against different library versions, and no rustc version is given.

## Use it when

- You need a keyed tag or cache key for large, possibly attacker-supplied data and can keep the seed secret

## Skip it when

- You need an unkeyed, collision-resistant hash or content address; use BLAKE3
- You need multi-threaded hashing of huge inputs, where BLAKE3 with rayon scales across cores

## How it is fast

Most of the work is NH, an almost-universal hash that needs one 32x32-to-64-bit multiply per 8 bytes of input, over 1 KB chunks; Poly1305 compresses the NH outputs every 16 KB and KMAC finalises the tag. BLAKE3 and BLAKE2bp run full compression rounds over every 64 or 128 bytes.

## What it costs

- Mandatory secret seed; not a general-purpose hash
- Newer construction with less analysis than BLAKE3 or HMAC

## Problems with the evidence

- Rows were measured at different times against different blake3, blake2b_simd and rust-crypto versions
- Single-threaded BLAKE3 only
- Different security model: requires a secret seed

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measurements from the built-in benchmark, hashing 1 Mb data.
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | Apple M1, MacOS                        | 646         | 119         | 5.4   | | AMD Zen2, Ubuntu                       | 212         | 71          | 3.0   | | AMD Zen4 (Ryzen 7700), Ubuntu          | 148         | 61          | 2.4   |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | AMD FX-6300, CentOS Linux                      | 1812          | 737         | 2.5   | | AMD Zen4 (Ryzen 7700), Ubuntu                  | 278           | 61          | 4.5   |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | Xeon CPU E3-1245 V2 3.40GHz, OpenBSD VM        | 2681          | 493         | 5.4   |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | Machine                                        | HMAC-SHA512 (μs) | STHash (μs) | Ratio |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | Core i9 2.9Ghz, MacOS                          | 2280             | 95          | 24    |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | AMD FX-6300, CentOS Linux                      | 3700             | 737         | 5     |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> | ARMv8 (Freebox Delta), Debian Linux VM | 3729        | 646         | 5.8   |
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/README.md)

> fn hash_blake3(msg: &[u8]) -> blake3::Hash {     blake3::keyed_hash(&[0x42u8; 32], msg) }
>
> — [github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e…](https://github.com/jedisct1/rust-sthash/blob/99017fc739d3aace4a688377676b1e63ff68fee1/benches/benchmark.rs)

</details>
