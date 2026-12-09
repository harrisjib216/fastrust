# shrewd (shrewd-rs, compressed read-only i64/f64 vectors with random access)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Read-only packed i64/f64 vector with O(1) random access: up to 8x smaller than Vec<i64>, about 2x faster for lookups only when that moves the data into a faster cache level.

| | |
|---|---|
| **Beats** | A plain Vec<i64> (or Vec<f64>) holding the same values |
| **Claimed result** | Random lookups when shrewd fits in a faster cache level: about 2x faster (4.2-4.8 ns against 8.4 ns at 262,144 values); same cache level: 1.1-2x slower; in-cache full scans: 2.4-5.4x slower; bulk reads from main memory, native build: 4.5-5x faster for Size and Offset; memory: up to 8x less |
| **Workload** | Random get(i) lookups, full scans and chunked bulk decodes over synthetic i64 datasets shaped for each encoding (small numbers, narrow band, few distinct values), at equal element counts and equal memory |
| **Metric** | time per lookup or per value; bytes per value |
| **Hardware** | AMD Ryzen 9 9900X (also Apple M5 Max; Ryzen 7 7700 and M1 Max in a summary) |
| **OS** | Linux 7.0 (macOS 26.6.2 for the Apple runs) |
| **Toolchain** | rustc 1.98.0 (rustc 1.100.1 on Apple), cargo bench release profile; native runs with -C target-cpu=native |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any (pure Rust, no unsafe, no dependencies) |
| **Install** | cargo add shrewd-rs |
| **Links** | [repository](https://github.com/MrTankus/shrewd-rs) · [documentation](https://docs.rs/shrewd-rs) · [benchmark](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/BENCHMARKS.md) |

## Verdict

The README states both sides: shrewd stores i64 data in up to 8x less memory, and is about 2x faster than Vec<i64> for random lookups only when the smaller copy fits in a faster cache level (4.2-4.8 ns against 8.4 ns at 262,144 values), while lookups in the same cache level are 1.1-2x slower and in-cache scans 2.4-5.4x slower. Bulk reads from main memory are 4.5-5x faster only for the Size and Offset encodings in a target-cpu=native build. The claims hold as framed; the speed win is conditional on the memory saving moving the data.

**Why tier A:** First-party, but the Criterion benchmarks are in the repository and BENCHMARKS.md records the CPUs, OS, rustc versions, build flags, commit and date.

## Use it when

- Large read-only integer or decimal lookup tables whose Vec<i64> form spills out of a cache level (or out of RAM)
- Columnar partitions where a 64-bit column is narrow within each partition

## Skip it when

- The data fits in cache either way and is mostly scanned
- The values change after packing
- The range is known at compile time (use Vec<i16> and the like)
- Values are wide and mostly distinct, such as hashes (no saving)

## How it is fast

Picks the smallest of four fixed-width encodings (truncation to i8/i16/i32, offset from the midpoint, a dictionary with u8/u16/u32 indexes, or a constant), so each value stays at a fixed position; fewer bytes per value means more of the data fits in cache, and bulk decoding auto-vectorizes when built for the target CPU.

## What it costs

- Read-only once packed
- Each read costs extra decode work compared with Vec<i64>

## Problems with the evidence

- First-party numbers; the crate was first published on 2026-11-29 and is at version 0.2
- The bulk-read gain needs -C target-cpu=native; the default x86-64 build is about 5x slower at bulk decoding
- Dictionary-encoded data gains little on reads

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> `shrewd` stores a `Vec<i64>` in up to 8× less memory
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/README.md)

> | Random lookups, both fit in the same cache level | 1.1–2× slower (about 3 ns against 2.5 ns per lookup in L1) |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/README.md)

> | Random lookups, `shrewd` fits in a faster cache level than the `Vec<i64>` | about 2× faster (4.2–4.8 ns against 8.4 ns at 262,144 values) |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/README.md)

> | Full scans of data in the cache, default build | 2.4–5.4× slower (`iter().fold` is the fastest way to scan) |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/README.md)

> | Bulk reads from main memory, native build | 4.5–5× faster for `Size` and `Offset`, about the same for `Dictionary` |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/README.md)

> | Date | 2026-12-06 | 2026-12-06 |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/BENCHMARKS.md)

> | Compiler | rustc 1.98.0 | rustc 1.100.1 |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/BENCHMARKS.md)

> | | AMD Ryzen 9 9900X | Apple M5 Max |
>
> — [github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035…](https://github.com/MrTankus/shrewd-rs/blob/b41225fa2ac8979a5c2c600415bfa035af4541db/BENCHMARKS.md)

</details>
