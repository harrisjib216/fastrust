# fxhash (the original FxHash crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> The original Firefox/rustc FxHasher as a crate: about 25x faster than SipHash on a u64 and 3.7x at 15 bytes, even on long strings, and superseded by rustc-hash 2.

| | |
|---|---|
| **Beats** | std HashMap's RandomState (SipHash-1-3); the README itself compares only with fnv and seahash |
| **Claimed result** | README: faster than fnv for any byte sequence with length >= 5, e.g. 19 vs 145 ns/iter at 132 bytes and 10 vs 57 ns/iter at 68 bytes, but 4 vs 3 ns/iter at 3 bytes. Independent (aHash comparison, fxhash 0.2.1 vs std's SipHash-1-3 RandomState): u64 0.28 vs 7.15 ns, 15-byte string 2.34 vs 8.67 ns, 1023-byte string 111 vs 137 ns, 64K strings 8.06 vs 7.78 GB per second (about 25x, 3.7x, 1.2x and even, ratios derived from page data). rustc-hash (FxHash 2) in the same run: 0.32 ns on a u64, 0.78 ns at 15 bytes, 30.4 ns at 1023 bytes. |
| **Workload** | Independent: hashing one value repeatedly through BuildHasher::hash_one, as a HashMap does: a u64, strings of 1 to 1,023 bytes, and throughput on strings of 1 KB to 64 KB. README: libtest benchmarks hashing byte strings of 3 to 132 bytes with fnv, fxhash and seahash. |
| **Metric** | time (ns per hash); throughput (GB per second) for long strings |
| **Hardware** | AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz), one core (independent run); not stated in the README |
| **OS** | Linux |
| **Toolchain** | rustc 1.102.0-nightly (2026-11-22), RUSTFLAGS="-C target-cpu=native", Criterion 0.8.2 |
| **Measured** | 2026-11 |
| **Last commit** | 2019-09-29 |
| **Platforms** | All Rust targets |
| **Install** | cargo add fxhash |
| **Links** | [repository](https://github.com/cbreeden/fxhash) · [documentation](https://docs.rs/fxhash) · [benchmark](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md) |

## Verdict

The README's claim, faster than fnv on integers and on byte strings of 5 bytes or more, holds in an independent 2026 run, and against std's SipHash-1-3 fxhash is about 25x faster on a u64 and 3.7x at 15 bytes. But the lead shrinks with length (111 vs 137 ns at 1,023 bytes, about even on long strings), integer keys reduce to one multiply whose low bits ignore the high bits, and the crate's successor, rustc-hash 2, was faster on every string length from 3 bytes up in the same run.

**Why tier A:** Independent of fxhash: public benchmark code (aHash's compare/tests/compare.rs) with the CPU, rustc nightly and target-cpu=native stated, run by the aHash author. The README's own 2017 numbers are first-party libtest output with no hardware stated.

## Use it when

- Existing code already depends on FxHashMap from this crate and keys are trusted, mixed-length identifiers
- You need the exact pre-2024 FxHash output for compatibility with older rustc-hash 1.x or Firefox-derived data

## Skip it when

- Choosing a fast hasher for new code: rustc-hash 2 (the same idea, redesigned) was within 0.04 ns on a u64 and 2.3x to 3.7x faster on strings of 15 to 1,023 bytes in the same run, and foldhash or ahash pass SMHasher3
- Integer keys share low-bit patterns (multiples of a power of two, pointers, aligned offsets): the aHash write-up notes that for u32 and u64 input the hash is a single multiply, so low output bits never depend on high input bits
- Keys can be chosen by an outside party: the README says it was not designed to prevent collision attacks
- Keys are long strings or buffers: at 1,023 bytes it was only about 1.2x faster than SipHash and even on throughput

## How it is fast

FxHash consumes 8 bytes at a time on 64-bit targets with one rotate, one XOR and one multiply by a fixed constant per word, with no key, no per-map state and no finalization. A u64 key therefore costs a single multiply, where SipHash-1-3 runs keyed compression and finalization rounds; FNV, by contrast, works one byte at a time.

## What it costs

- No HashDoS resistance and fails SMHasher3
- Weak mixing of integer keys: collisions are possible with structured keys

## Problems with the evidence

- The independent run is by the aHash author, who builds a competing hasher; the code and setup are public
- The README's numbers are from 2017 on unstated hardware, in whole nanoseconds
- Hash-only microbenchmark: hashing the same value repeatedly is the best case, and lookups add about 1 ns that the tables leave out
- fxhash 0.2.1 has had no release since 2017; the rustc team moved to the rustc-hash crate and changed the algorithm in rustc-hash 2
- RustSec marks fxhash as no longer maintained (RUSTSEC-2025-0057, informational)

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Generally `fxhash` is faster than `fnv` on `u32`, `u64`, or any byte sequence with length >= 5.
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fnv_003     ... bench:      3 ns/iter (+/- 0)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fnv_068     ... bench:     57 ns/iter (+/- 11)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fnv_132     ... bench:    145 ns/iter (+/- 30)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fx_003      ... bench:      4 ns/iter (+/- 0)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fx_068      ... bench:     10 ns/iter (+/- 3)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> bench_fx_132      ... bench:     19 ns/iter (+/- 5)
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> this hashing algorithm was not designed to prevent any attacks for determining collisions which could be used to potentially cause quadratic behavior in `HashMap`s.
>
> — [github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197…](https://github.com/cbreeden/fxhash/blob/a03cbf42dde010250adef75908f109be197d982b/README.md)

> | SipHash-1-3 (std) | 7.15 | 8.67 | 137 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | rustc-hash (FxHash 2) | 0.32 | 0.78 | 30.4 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fxhash (original FxHash) | **0.28** | 2.34 | 111 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | Hasher | 1023 | 2K | 4K | 8K | 16K | 32K | 64K |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 7.46 | 7.56 | 7.71 | 7.80 | 7.80 | 7.80 | 7.78 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fxhash (original FxHash) | 9.19 | 8.57 | 8.28 | 8.15 | 8.09 | 8.07 | 8.06 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> On one core of an AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz) under Linux, with rustc 1.102.0-nightly (2026-11-22) and `RUSTFLAGS="-C target-cpu=native"`.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> rustc-hash 2.1.3, fxhash 0.2.1, fnv 1.0.7, xxhash-rust 0.8.21, siphasher 1.0.4 and seahash 4.1.0
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> When the original FxHash is operating on a 4 or 8 byte input such as a u32 or a u64, it reduces to multiplying the input by a fixed constant.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

</details>
