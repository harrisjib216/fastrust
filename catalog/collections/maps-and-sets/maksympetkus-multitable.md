# MultiTable (multi-level hash table for very high load factors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Multi-level bucketed hash table; at equal memory 1.9-2.1x hashbrown's throughput on average (3x on misses, 1.3-1.6x on hits and inserts) on an Apple M2 Pro in its 2026 paper.

| | |
|---|---|
| **Beats** | hashbrown 0.16.1 HashMap (the SwissTable behind std's HashMap), both tables keyed with FxHasher and sized to the same bytes of memory |
| **Claimed result** | Arithmetic mean over 84 configurations at equal physical memory: 2.1x hashbrown's throughput (both hashing raw bytes), 1.9x vs integer-keyed hashbrown; negative lookups 3.2x and 2.9x; inserts and positive lookups 1.3 to 1.6x. At equal mixed-lookup throughput, up to 12% fewer bytes (filtered) and 18% fewer (plain); plain variant reaches load factor 0.9999 |
| **Workload** | Single-threaded insert, hit, miss and mixed lookups on maps and sets with 4- and 16-byte keys, seven sizes per shape from 3.5 thousand to 230 million keys, both tables sized to the same bytes; keys from seeded ChaCha8 streams. |
| **Metric** | throughput (Mops/s, Criterion center estimate) |
| **Hardware** | Apple M2 Pro |
| **OS** | macOS |
| **Toolchain** | Stable Rust (version not stated), criterion 0.5.1, hashbrown 0.16.1 with inline-more, rustc-hash 2.1.1 FxBuildHasher |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-06 |
| **Platforms** | Stable Rust with NEON and SSE2/AVX-512 paths; portable SIMD on nightly |
| **Install** | Git dependency (not published on crates.io); version 0.1.0 |
| **Links** | [repository](https://github.com/maksympetkus/multitable) · [benchmark](https://arxiv.org/html/2609.39233v1) |

## Verdict

The paper compares the tables at equal physical memory, which is the claim it makes, and the filtered MultiTable leads hashbrown in all 84 insert, hit and miss configurations on an Apple M2 Pro: 2.1x hashbrown's throughput on average when both hash raw bytes and 1.9x when hashbrown gets native integer keys, about 3x on negative lookups but 1.3-1.6x on inserts and positive lookups. Two framing choices favour it: hashbrown is held at 99% of its capacity (slot load 0.866, just under its resize threshold, its fullest and slowest state), though the author reports similar results at 75% except a smaller miss advantage; and everything was measured on one ARM machine. The library calls itself not production-grade and is not on crates.io.

**Why tier C:** Single-author first-party benchmark. The Criterion harness, hasher, hashbrown version and capture commands are in the repository and the machine is named, but only one machine (Apple M2 Pro) was measured and the rustc version is given only as 'stable'.

## Use it when

- Large in-memory maps where memory is the constraint and you would otherwise pay for hashbrown's post-resize headroom
- Workloads heavy in negative lookups (membership tests that usually miss)

## Skip it when

- Production code needing a mature, audited map: the author says it isn't production-grade
- Small maps or code that relies on std's HashMap API and ecosystem

## How it is fast

Keys hash to one small fixed-size bucket per level and settle in the first level with room, so the table runs near load factor one without doubling; buckets are scanned with SIMD equality checks over contiguous keys while the value block is fetched, a one-byte per-bucket filter rejects misses early, and level indexing uses multiply-shift instead of division.

## What it costs

- A lookup may probe several levels instead of one
- Insertion can fail within a configured failure budget and must then grow the table

## Problems with the evidence

- Single-author first-party benchmark on one Apple M2 Pro; x86 results are not in the paper
- hashbrown was measured at 99% of capacity, its fullest state before resizing
- Both sides used FxHasher on fixed-size keys; other hashers and key types are untested

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> As an arithmetic mean over 84 configurations it delivers 2.1 × \mathbf{2.1\times} hashbrown’s throughput when both hash the same raw bytes and 1.9 × \mathbf{1.9\times} when hashbrown is keyed on native integers, its best case; on negative lookups alone, 3.2 × 3.2\times and 2.9 × 2.9\times .
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> about three times on negative lookups and 1.3 1.3 to 1.6 × 1.6\times on inserts and positive lookups.
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> At equal physical memory on an Apple M2 Pro the filtered multitable leads hashbrown in all 84 84 insert, hit, and miss configurations.
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> at equal mixed-lookup throughput on the map of 4 4 -byte keys and values the filtered multitable needs up to 12 % 12\% fewer bytes than hashbrown, and the plain multitable is 18 % 18\% smaller
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> Multitable reaches any physical load factor up to and including one ( 0.9999 0.9999 demonstrated)
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> The reference load is hashbrown’s own (for fair comparison): every size anchor holds 99 % 99\% of its capacity at a power-of-two bucket count, leaving it just under its 7 / 8 7/8 resize threshold, at slot load 0.866 0.866 , as full as it gets (we also benchmarked at 75% of capacity with similar results, except the smaller multitable advantage on misses).
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> We use FxHasher for both, since it’s very fast and allows to minimize the role of hash function in evaluation; moreover we use the stable toolchain.
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> so a factor of two over the table behind Rust’s standard library is a large improvement, measured on one machine against one baseline.
>
> — [arxiv.org/html/2609.39233v1](https://arxiv.org/html/2609.39233v1)

> times single-threaded `insert`, `get_existing`, `get_nonexisting` and `get_mixed` for MultiTable and, with `MT_BENCH_HMAP=1`, for hashbrown 0.16.1 (`inline-more`).
>
> — [github.com/maksympetkus/multitable/blob/66f620f9c0d1ed21060f4a808e1…](https://github.com/maksympetkus/multitable/blob/66f620f9c0d1ed21060f4a808e1e68d144fbe53d/BENCH.md)

> ### Disclaimer: this library isn't production-grade, use at your own risk.
>
> — [github.com/maksympetkus/multitable/blob/66f620f9c0d1ed21060f4a808e1…](https://github.com/maksympetkus/multitable/blob/66f620f9c0d1ed21060f4a808e1e68d144fbe53d/README.md)

</details>
