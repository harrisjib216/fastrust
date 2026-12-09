# rust_decimal (128-bit Decimal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Copy-type 128-bit decimal (28 significant digits): 4x-16x faster than bigdecimal per operation, but no longer among the fastest fixed-size decimals.

| | |
|---|---|
| **Beats** | bigdecimal 0.4 (heap-allocated arbitrary-precision decimal), the alternative rust_decimal's README points to for more than 28 digits |
| **Claimed result** | Claimed: one of the fastest implementations available, with no numbers. ancdec's run, rust_decimal vs bigdecimal (ns): add 12.5 vs 166, mul 13.4 vs 58, div 27.6 vs 287, parse 12.8 vs 202, round 35.8 vs 241, display 120 vs 220, sqrt 761 vs 3,600, workflow 115.4 vs 1,048, cmp 9.7 vs 8.6. Against the fastest fixed-size types in the same run: add 12.5 vs 1.9 (fixed_num), mul 13.4 vs 8.9 and div 27.6 vs 12.0 (ancdec32). Ratios 13x add, 4.3x mul, 10x div, 16x parse, 9.1x workflow faster than bigdecimal, 1.1x slower on cmp (ratios derived from page data) |
| **Workload** | ancdec's criterion suite: single operations on small values (12.345 + 1.2 and similar), parse from string, Display, sqrt, compare, and a workflow of parse, add, mul, div and round in one call; every crate gets the same inputs. |
| **Metric** | time per operation (ns) |
| **Hardware** | Intel Core i7-10750H @ 2.60GHz |
| **Toolchain** | Rust 1.87.0 nightly, release mode; rust_decimal 1.33+ with the maths feature, bigdecimal 0.4 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-03 |
| **Platforms** | portable; no_std supported |
| **Install** | cargo add rust_decimal |
| **Links** | [repository](https://github.com/paupino/rust-decimal) · [documentation](https://docs.rs/rust_decimal) · [benchmark](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md) |

## Verdict

Against bigdecimal the speed holds: in ancdec's 2026 criterion run rust_decimal was 4.3x-16x faster on add, mul, div and parse and 9.1x faster on a parse-add-mul-div-round workflow. But "one of the fastest implementations available" no longer holds among fixed-size decimals: it won none of the 24 benchmark groups there, and ancdec32 and fixed-num beat it on most operations.

**Why tier A:** Public criterion code comparing both crates on the same inputs, with the CPU and rustc stated; run by a competing crate's author, independent of rust_decimal.

## Use it when

- You need exact base-10 money or accounting arithmetic within 28 significant digits and want a widely used, well-integrated crate (serde, database drivers).
- You are replacing bigdecimal for values that fit in 28 digits: the 9.1x workflow gap is mostly bigdecimal's allocation.

## Skip it when

- Raw decimal throughput is the bottleneck: newer fixed-size decimals beat it in the same run (fixed-num add 1.9 ns vs 12.5 ns, ancdec32 div 12.0 ns vs 27.6 ns), and decimax reports 2x-6x faster add and mul.
- You need more than 28-29 significant digits or arbitrary precision: use bigdecimal or fastnum.
- A fixed number of decimal places is enough: a scaled i64/i128 integer is faster still.

## How it is fast

A Decimal is a 16-byte Copy value: a 96-bit mantissa in three u32 words plus a 32-bit word holding the scale and sign, the same layout as C# and .NET decimal. Arithmetic runs on those fixed limbs on the stack, so an add or multiply never allocates; bigdecimal stores a heap-backed BigInt and allocates on most operations, which is where the 4x-16x gap comes from.

## What it costs

- At most about 28 significant digits; values outside the 96-bit mantissa overflow or round.
- Operations with very different scales need rescaling, which costs more than same-scale arithmetic.

## Problems with the evidence

- The benchmark author maintains ancdec, a competing crate; the inputs are small values that favour fixed-size types.
- The README table states Rust 1.87.0 nightly, a toolchain from early 2025, and the bench depends on rust_decimal 1.33 while 1.43.0 is current.
- Single machine, no OS stated; bigdecimal's comparison (cmp) was slightly faster than rust_decimal's.
- rust_decimal's own README gives no numbers for its claim.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> to squeeze out performance and make it one of the fastest implementations available
>
> — [github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd01…](https://github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd0136499d8959/README.md)

> This library uses a mantissa of 96 bits made up of three 32-bit unsigned integers with a fourth 32-bit unsigned integer
>
> — [github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd01…](https://github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd0136499d8959/README.md)

> * [bigdecimal](https://crates.io/crates/bigdecimal)
>
> — [github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd01…](https://github.com/paupino/rust-decimal/blob/70c2b273274ad512a6aa869be4bd0136499d8959/README.md)

> | Operation | ancdec8 | ancdec32 | ancdec | ancdec128 | rust_decimal | fastnum_d256 | fixed_num | bigdecimal |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **add** | 9.0 ns | 7.9 ns | 10.0 ns | 16.0 ns | 12.5 ns | 37.0 ns | **1.9 ns** 🥇 | 166 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **mul** | 14.6 ns | **8.9 ns** 🥇 | 12.8 ns | 18.1 ns | 13.4 ns | 22.8 ns | 22.1 ns | 58 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **div** | 14.0 ns | **12.0 ns** 🥇 | 19.4 ns | 33.9 ns | 27.6 ns | 171 ns | 40.0 ns | 287 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **cmp** | 3.8 ns | 6.8 ns | 8.5 ns | 12.3 ns | 9.7 ns | 14.8 ns | **0.97 ns** 🥇 | 8.6 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **parse** | **9.4 ns** 🥇 | 14.3 ns | 14.2 ns | 19.7 ns | 12.8 ns | 21.6 ns | 407 ns | 202 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **round** | 17.3 ns | **12.6 ns** 🥇 | 19.3 ns | 36.2 ns | 35.8 ns | 69.0 ns | 21.4 ns | 241 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **sqrt** | **21.7 ns** 🥇 | 79.0 ns | 98.0 ns | 402 ns | 761 ns | 131.7 ns | 126.9 ns | 3,600 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **display** | 99 ns | **93 ns** 🥇 | 108 ns | 114.6 ns | 120 ns | 219 ns | 313 ns | 220 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **workflow**¹ | 30.0 ns | **21.1 ns** 🥇 | 39.5 ns | 100.6 ns | 115.4 ns | 305.9 ns | 1,503 ns | 1,048 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> ¹ workflow = parse → add → mul → div → round, all in one call.
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | rust\_decimal | 0 |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> *Benchmarked on Intel Core i7-10750H @ 2.60GHz, Rust 1.87.0 nightly, release mode*
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> rust_decimal = { version = "1.33", features = ["maths"] }
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/Cargo.toml)

> bigdecimal = "0.4"
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/Cargo.toml)

> let a_rd = RustDecimal::new(12345, 3);
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/benches/ancdec_bench.rs)

</details>
