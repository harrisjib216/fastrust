# seahash (SeaHash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Portable 64-bit hash claimed at 13x SipHash and ahead of xxHash; measured in 2026 at 1.4x std's SipHash on long inputs, slower on short strings, and far behind XXH3.

| | |
|---|---|
| **Beats** | std's DefaultHasher (SipHash-1-3, through RandomState) for hashing in maps; xxHash in the crate's own comparison |
| **Claimed result** | Docs: 0.24 cycles per byte vs 3.21 for SipHash and 0.31 for xxHash; around 3-20% improvement over xxHash; 5.9-6.7 GB/S on a 2.5 GHz CPU. Independent (aHash comparison, seahash 4.1.0 vs std's SipHash-1-3 through hash_one, Zen 5, 2026-11): u64 3.78 vs 7.15 ns; 1-byte string 13.6 vs 6.19 ns; 15 bytes 11.3 vs 8.67 ns; 31 bytes 12.0 vs 10.8 ns; 63 bytes 12.6 vs 15.4 ns; 1023 bytes 87.6 vs 137 ns; 64K 10.8 vs 7.78 GB/s, against 72.3 GB/s for XXH3. About 1.9x faster on u64, 2.2x slower on 1-byte strings, 1.4x faster on long inputs and 6.7x slower than XXH3 there (derived from page data) |
| **Workload** | Hashing one value repeatedly with BuildHasher::hash_one, as a HashMap would: a u64, strings of 1 to 1023 bytes, and long strings from 1023 bytes to 64 KiB. |
| **Metric** | time per hash; throughput for long inputs |
| **Hardware** | AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz), one core |
| **OS** | Linux |
| **Toolchain** | rustc 1.102.0-nightly (2026-11-22), RUSTFLAGS="-C target-cpu=native", Criterion 0.8.2 |
| **Measured** | 2026-11 |
| **Last commit** | 2023-10-25 |
| **Platforms** | All Rust targets; no_std unless the use_std feature is enabled |
| **Install** | cargo add seahash |
| **Links** | [repository](https://gitlab.redox-os.org/redox-os/seahash) · [documentation](https://docs.rs/seahash) · [benchmark](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md) |

## Verdict

The docs claim 0.24 cycles per byte against 3.21 for SipHash and a 3-20% lead over xxHash, with no machine, date or code. In the November 2026 aHash comparison, seahash 4.1.0 reaches 10.8 GB/s on long inputs against 7.78 GB/s for std's SipHash-1-3 (1.4x, not the 13x the cycle counts imply) and 72.3 GB/s for XXH3, and it is slower than SipHash-1-3 for strings of 31 bytes or less. It beats std only on u64 keys and strings of about 63 bytes or more.

**Why tier A:** Independent criterion comparison in the aHash repository with public code, the CPU, OS, rustc version, flags and crate versions stated; the crate's own figures have no source.

## Use it when

- Reading or writing data whose format already stores SeaHash values, since its output is stable across architectures and within a major version

## Skip it when

- As a HashMap hasher: foldhash, rapidhash, aHash and rustc-hash were 2.3x to 18x faster than seahash at every size in the same comparison, and seahash is slower than std for short strings
- As a fast checksum for large buffers: XXH3 ran at 72.3 GB/s against 10.8 GB/s
- Untrusted keys: the default hasher uses fixed seeds and no DoS resistance is claimed

## How it is fast

It reads 8 bytes at a time into four independent 64-bit lanes, each mixed with a multiply and xor-shift permutation, so the CPU can work on the lanes in parallel, and adds the lanes together at the end. The four-lane setup and final mixing are a fixed cost per hash, which is why it is slower than SipHash-1-3 on short strings, and it has no SIMD path, which is why XXH3 is several times faster on long ones.

## What it costs

- No HashDoS resistance; fixed default seeds
- Does not pass SMHasher3, according to the aHash comparison
- Unmaintained since its 2021 release

## Problems with the evidence

- The crate's cycles-per-byte table has no stated machine, date, input size or code, and its xxHash comparison predates XXH3
- The independent benchmark repeatedly hashes the same value, which is the best case for every hasher, and was run by the author of a competing hasher (aHash)
- The 2026 run used -C target-cpu=native on a Zen 5 CPU

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> SeaHash is a hash function with performance better than (around 3-20% improvement) xxHash and
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> On normal hardware, it is expected to run with a rate around 5.9-6.7 GB/S on a 2.5 GHz CPU.
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> | **SeaHash** | **Excellent** | **0.24**                          | **Ticki**
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> | xxHash      | Excellent     | 0.31                              | Collet
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> | SipHash     | Pseudorandom  | 3.21                              | Aumasson, Bernstein
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> it fetches 4 integers in every round and independently diffuses them
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> It is not secure, nor does it aim to be.
>
> — [gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6…](https://gitlab.redox-os.org/redox-os/seahash/-/raw/74c02182146d1edd7c91a9e6eddefc7390682a70/src/lib.rs)

> | SipHash-1-3 (std) | 7.15 | 8.67 | 137 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | seahash | 3.78 | 11.3 | 87.6 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 6.19 | 6.87 | 7.82 | 8.67 | 10.8 | 15.4 | 23.4 | 39.5 | 72.5 | 137 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | seahash | 13.6 | 13.3 | 13.3 | 11.3 | 12.0 | 12.6 | 14.0 | 21.8 | 39.9 | 87.6 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | Hasher | 1 | 3 | 7 | 15 | 31 | 63 | 127 | 255 | 511 | 1023 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | Hasher | 1023 | 2K | 4K | 8K | 16K | 32K | 64K |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 7.46 | 7.56 | 7.71 | 7.80 | 7.80 | 7.80 | 7.78 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | seahash | 11.7 | 11.2 | 11.0 | 10.8 | 10.8 | 10.8 | 10.8 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | xxh3 (xxhash-rust) | 30.7 | 43.4 | 55.0 | **63.0** | **67.5** | **70.7** | **72.3** |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | foldhash (fast) | 0.41 | **0.63** | **18.9** |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> On one core of an AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz) under Linux, with rustc 1.102.0-nightly (2026-11-22) and `RUSTFLAGS="-C target-cpu=native"`.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> rustc-hash 2.1.3, fxhash 0.2.1, fnv 1.0.7, xxhash-rust 0.8.21, siphasher 1.0.4 and seahash 4.1.0, with hashbrown 0.17.2 and Criterion 0.8.2.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> Each time is for hashing the same value over and over, which is the best case
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> Neither claims DOS resistance, and the Rust crates for them do not use random keys by default. Neither passes SMHasher3.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

</details>
