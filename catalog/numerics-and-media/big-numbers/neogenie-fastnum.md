# fastnum (fixed-width decimals)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Copyable fixed-width decimals (64 to 512+ bits); 1.4x to 145x faster than heap-allocated bigdecimal, but slower than rust_decimal in independent tests.

| | |
|---|---|
| **Beats** | bigdecimal 0.4 (heap-allocated, arbitrary precision) in fastnum's own tables; rust_decimal 1.x (128-bit, 96-bit mantissa) only for to-f64 conversion there, and in independent 2026 benchmarks |
| **Claimed result** | fastnum's README, fastnum vs bigdecimal: addition at 24 digits 10.890 vs 51.743 ns and at 100 digits 83.700 vs 119.52 ns; multiplication at 30 digits 8.7431 vs 56.618 ns; division at 77 digits 1.8675 µs vs 270.37 µs; parsing 4 digits 11.810 vs 86.252 ns; to f64, 3 digits: fastnum 64 1.9915 ns vs rust_decimal 13.245 ns. Independent (i7-10750H), fastnum D256 vs rust_decimal: parse 21.6 vs 12.8 ns, parse-add-mul-div-round workflow 305.9 vs 115.4 ns. Ratios: 4.8x, 1.4x, 6.5x, 145x and 7.3x faster than bigdecimal, 6.7x faster than rust_decimal to f64, and 1.7x and 2.7x slower than rust_decimal (derived from page data) |
| **Workload** | fastnum README: criterion microbenchmarks of single operations (a + b, a - b, a x b, a / b, parse, vec allocation, to f64) on fixed operands of 1 to 154 decimal digits. Independent forum benchmark: 24 groups on identical inputs across eight decimal types, including an end-to-end parse, add, mul, div and round. Independent blog: addition, multiplication and division sweeps over growing mantissas on 128-bit types. |
| **Metric** | time |
| **Hardware** | Not stated for fastnum's tables; Intel Core i7-10750H @ 2.60GHz (forum benchmark); AMD EPYC 9754 (blog charts) |
| **OS** | Not stated for fastnum's tables or the forum benchmark; Ubuntu 22.04 for the blog charts |
| **Toolchain** | fastnum's benchmark profile: lto = true, opt-level = 3, rustc not stated; forum benchmark: Rust 1.87.0 nightly, release mode; blog charts: cargo 1.93.0, criterion 0.7 |
| **Measured** | 2024-12 |
| **Last commit** | 2026-06-11 |
| **Platforms** | Pure Rust, no_std; MSRV 1.94 |
| **Install** | cargo add fastnum |
| **Links** | [repository](https://github.com/neogenie/fastnum) · [documentation](https://docs.rs/fastnum) · [benchmark](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md) |

## Verdict

Against bigdecimal the claim holds in fastnum's own tables (4.8x on 24-digit addition, 6.5x on 30-digit multiplication, 145x on 77-digit division), but that pits a stack-allocated fixed-width type against a heap-allocating arbitrary-precision one. Against rust_decimal, the fixed-size default, fastnum publishes only a to-f64 conversion, and two independent 2026 benchmarks found fastnum slower: 21.6 vs 12.8 ns to parse, 305.9 vs 115.4 ns for a parse-add-mul-div-round workflow, and the slowest of the fixed-size crates on addition.

**Why tier B:** The numbers against rust_decimal come from an independent benchmark with CPU and rustc stated and public code (in the ancdec crate), run by the author of a competing decimal crate; a second independent comparison is chart-only. fastnum's own tables are first-party, with criterion code in the repository but no hardware, toolchain or date.

## Use it when

- You need more than rust_decimal's 28 digits (fastnum offers 256-bit and larger types) and would otherwise use bigdecimal
- You want no_std, compile-time constants, IEEE 754-style special values and signaling flags in a decimal type

## Skip it when

- rust_decimal's 28 digits are enough: it was faster in both independent comparisons
- Your multiplications can overflow the mantissa and need rescaling: the blog's 128-bit test shows fastnum slowing down extremely rapidly there
- You need truly unbounded precision; fastnum's precision is fixed at compile time

## How it is fast

Each value is an N-word unsigned integer plus a 64-bit control block (scale, sign, flags), stored inline and Copy, so arithmetic never allocates; bigdecimal keeps its mantissa in a heap-allocated BigInt and allocates on most operations. Against rust_decimal there is no such advantage: both are fixed-size floating-point decimals that align scales before adding.

## What it costs

- Each value carries a 64-bit control block, so a 128-bit fastnum decimal takes more space than rust_decimal's 128-bit Decimal
- MSRV 1.94
- Precision is fixed per type at compile time; overflowing it rounds or signals rather than growing

## Problems with the evidence

- The README's arithmetic, parse and allocation tables date from December 2024 (fastnum 0.1.x, according to the repository history) and the to-f64 table from July 2025 (0.3.1); the crate is now 0.7.5, and the page states no hardware or toolchain
- The repository's benchmark code also measures rust_decimal for addition, multiplication, division and parsing, but the README publishes no rust_decimal column except for the to-f64 conversion
- The bigdecimal comparison is between a fixed-width Copy type and a heap-allocated arbitrary-precision one, which is the README's own framing
- The forum benchmark compares fastnum's 256-bit D256 with rust_decimal's 128-bit type, was run by the author of the competing ancdec crate, and states Rust 1.87.0 nightly in a May 2026 post
- The blog comparison was written by the author of the competing decimax and primitive_fixed_point_decimal crates and gives its fastnum results (0.7.4) only as charts

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> `fastnum` is blazing fast. As much as possible given the overhead of arbitrary precision support.
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | Decimal digits | `f64` | `fastnum` | `bigdecimal` |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 24 | 536.08 ps | 10.890 ns | 51.743 ns |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 100 | 562.10 ps | 83.700 ns | 119.52 ns |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 30 | 529.00 ps | 8.7431 ns | 56.618 ns |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 77 | 592.75 ps | 1.8675 µs | 270.37 µs |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 4 | 12.782 ns | 11.810 ns | 86.252 ns |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | Decimal digits | `rust_decimal` | `fastnum 64` | `fastnum 128` | `bigdecimal`<sup>*</sup> |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> | 3 | 13.245 ns | 1.9915 ns | 3.1521 ns | 95.600 ns |
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/README.md)

> lto = true # enable link-time optimisation for faster runtime, but slower compile time
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/benchmark/Cargo.toml)

> BenchmarkId::new("rust_decimal", $case),
>
> — [github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128…](https://github.com/neogenie/fastnum/blob/abb12de4c78432984812d104226d043128f6e008/benchmark/benches/decimal/_macro.rs)

> fastnum (D256)
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> Operation ancdec8 ancdec32 rust_decimal fastnum fixed_num bigdecimal
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> parse 9.4 ns 14.3 ns 12.8 ns 21.6 ns 407 ns 202 ns
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> Workflow ancdec32 ancdec8 rust_decimal fastnum fixed_num bigdecimal
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> time 21.1 ns 30.0 ns 115.4 ns 305.9 ns 1,503 ns 1,048 ns
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> Benchmarked on Intel Core i7-10750H @ 2.60GHz, Rust 1.87.0 nightly, release mode.
>
> — [users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-c…](https://users.rust-lang.org/t/the-decimal-benchmark-that-exposes-a-hidden-cost-parse/140248)

> The documentation claims the crate is blazing fast, but its benchmark comparisons are mostly against the already slow bigdecimal.
>
> — [wubingzheng.github.io/en/Decimal-Crates-Comparison.html](https://wubingzheng.github.io/en/Decimal-Crates-Comparison.html)

> In the benchmarks below, compared to the other selected crates, fastnum turns out to be the slowest.
>
> — [wubingzheng.github.io/en/Decimal-Crates-Comparison.html](https://wubingzheng.github.io/en/Decimal-Crates-Comparison.html)

> fastnum:128 is the slowest
>
> — [wubingzheng.github.io/en/Decimal-Crates-Comparison.html](https://wubingzheng.github.io/en/Decimal-Crates-Comparison.html)

> fastnum:128 slows down extremely rapidly after the jump.
>
> — [wubingzheng.github.io/en/Decimal-Crates-Comparison.html](https://wubingzheng.github.io/en/Decimal-Crates-Comparison.html)

> Ubuntu 22.04 @ AMD EPYC 9754
>
> — [wubingzheng.github.io/en/Decimal-Crates-Comparison.html](https://wubingzheng.github.io/en/Decimal-Crates-Comparison.html)

> - Rust: `cargo 1.93.0 (083ac5135 2025-12-15)`
>
> — [github.com/WuBingzheng/decimal-crates-comparison/blob/85a0dbeb84ba2…](https://github.com/WuBingzheng/decimal-crates-comparison/blob/85a0dbeb84ba2ec490ef3a28c86fadac2a3a2842/README.md)

> fastnum = "0.7.4"
>
> — [github.com/WuBingzheng/decimal-crates-comparison/blob/85a0dbeb84ba2…](https://github.com/WuBingzheng/decimal-crates-comparison/blob/85a0dbeb84ba2ec490ef3a28c86fadac2a3a2842/Cargo.toml)

</details>
