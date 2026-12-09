# BWSPI (Bit-Width Sparse Pointer Index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> An integer set that routes u64 values to 65 buckets by bit-width; its own benchmark shows inserts ~1.3x faster than HashSet but lookups ~450x slower.

| | |
|---|---|
| **Beats** | std HashMap/HashSet (SipHash-1-3), with hashbrown, FxHashMap and AHashMap also in the README's lookup table |
| **Claimed result** | README: '5× faster insertion' than HashMap at 1M elements (6.71 ms vs 31.91 ms, 6 ns vs 31 ns per element) with 15.94 MB vs 34.00 MB of heap; lookup hit at 1k elements 2.66 ns vs 10.28 ns for std HashMap but 1.64 ns for hashbrown. Repository bench.md at 150000 elements: insert 1.95 ms vs HashSet 2.60 ms; contains 98.32 ms vs 218.70 us (high entropy) and 1.214 s vs 458.70 us (uniform 32-bit); about 1.3x faster inserts and 450x to 2600x slower lookups (derived from page data) |
| **Workload** | Insertion of 1M high-entropy u64 values and lookup hits at 1k values (README, Criterion); bench.md: 150,000 values per distribution with 20,000 lookup targets, insert/contains/sort/CRUD against Vec, HashSet and BTreeSet, median of seven warm runs. |
| **Metric** | time |
| **Hardware** | 12th Gen Intel Core i5-12500H laptop (Dell G15 5520) for bench.md; README hardware not stated |
| **OS** | Windows 11 (bench.md) |
| **Toolchain** | rustc 1.91.1, --release (bench.md); README runs use RUSTFLAGS="-C target-cpu=native" |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-22 |
| **Platforms** | Any; the SIMD scan path needs x86-64 AVX2, routing uses LZCNT/CLZ |
| **Install** | Not on crates.io: a git dependency on the GitHub repository |
| **Links** | [repository](https://github.com/AriajSarkar/bwspi) · [benchmark](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md) |

## Verdict

The README headline is 5x faster insertion than HashMap at 1M elements, but the repository's own hardware benchmark at 150k elements shows insertion only about 1.3x faster than HashSet, while contains is about 450x slower (98.32 ms vs 218.70 us for 20,000 lookups), because a lookup scans a whole bit-width bucket. At 1k elements its README lookup time is already behind hashbrown, FxHashMap and AHashMap. As a HashMap/HashSet replacement it does not hold up.

**Why tier A:** Public benchmark code with the CPU, OS and rustc version stated in the repository's bench.md (median of seven runs); the README headline itself lists only Criterion settings and target-cpu=native. First-party.

## Skip it when

- Any lookup-heavy use: contains is a bucket scan, hundreds of times slower than HashSet at 150k values
- Uniform-width data (for example all 32-bit IDs), where everything lands in one bucket
- When you need a map or deduplicated set; it stores u64 values with duplicates

## How it is fast

Insertion appends the value to one contiguous Vec and records its index in one of 65 buckets chosen by leading_zeros (one LZCNT/CLZ instruction), so there is no hashing and never a rehash. The same design makes lookup a linear (optionally AVX2) scan of the value's whole bucket, which grows with N.

## What it costs

- O(k) lookups and deletes, where k is the bucket size
- Integer (u64) values only

## Problems with the evidence

- README and posts are AI-written by the author's own account; the README's 1M insertion headline is not reproduced by the repository's later bench.md
- The README's 4.5x heap figure for HashMap and its 60+ instruction cost for SipHash are not measured against a pre-sized HashSet or a fast hasher
- HashSet deduplicates while BWSPI keeps duplicates, so the comparison is not semantically equal, as bench.md notes
- Single laptop under Windows, seven runs

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - **5× faster insertion** than HashMap at 1M elements (6 ns vs 31 ns per element)
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> | **BWSPI** | **6.71 ms** | **6 ns** | **15.94 MB (2.1x)** |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> | HashMap (std) | 31.91 ms | 31 ns | 34.00 MB (4.5x) |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> | SwissTable (hashbrown 0.17) | 1.64 ns | Google SwissTable + foldhash |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> | **BWSPI (scalar)** | **2.66 ns** | Compiler auto-vectorized scan |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> | HashMap (std) | 10.28 ns | SipHash-1-3 (DoS-resistant) |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> > **Trade-off**: Lookup is O(k) where k = bucket size, not O(1) amortized like HashMap.
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/README.md)

> CPU=12th Gen Intel(R) Core(TM) i5-12500H
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> - Rust: rustc 1.91.1 (ed61e7d7e 2025-11-07)
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> - Elements per distribution: 150000; lookup targets: 20000; measured runs: 7.
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, high entropy | BWSPI insert | 1.95 ms |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, high entropy | HashSet insert | 2.60 ms |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, high entropy | BWSPI contains | 98.32 ms |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, high entropy | HashSet contains | 218.70 us |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, uniform 32-bit | BWSPI contains | 1.214 s |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> | stream, uniform 32-bit | HashSet contains | 458.70 us |
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

> `HashSet`/`BTreeSet` deduplicate values, whereas BWSPI and `Vec` retain duplicates.
>
> — [github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b…](https://github.com/AriajSarkar/bwspi/blob/968f78fefd3550754dac9827ce68d0e4b490ca10/bench.md)

</details>
