# desse

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Derive-based binary encoding for fixed-size types that serialized a 6-byte struct in 1.6 ns against 20 ns for bincode.

| | |
|---|---|
| **Beats** | bincode 1.x through serde (serialize_into a Vec, deserialize from a byte slice) |
| **Claimed result** | Serialize: desse 1.6326 ns vs bincode 20.081 ns; deserialize: desse 1.6101 ns vs bincode 22.094 ns (12.3x and 13.7x, derived from page data) |
| **Workload** | Serialize and deserialize one struct {a: u8, b: u16, c: enum {Variant1, Variant2(u16)}} |
| **Metric** | time per operation (criterion median) |
| **Measured** | 2019-04 |
| **Last commit** | 2021-06-27 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add desse |
| **Links** | [repository](https://github.com/devashishdxt/desse) · [documentation](https://docs.rs/crate/desse) · [benchmark](https://github.com/devashishdxt/desse/blob/e698d736a17050c53af847e910b39f251f76f5ac/README.md) |

## Verdict

Criterion put desse at 1.6326 ns against 20.081 ns for bincode to serialize a struct of a u8, a u16 and a two-variant enum, and 1.6101 ns against 22.094 ns to deserialize it, about 12-14x (derived from page data). It is one 6-byte struct: desse returns a fixed-size array from compile-time-sized code, while bincode goes through serde's visitor machinery, writes into a growable Vec and returns a Result. The crate only handles types whose size is known at compile time and has been unmaintained since 2021; bytemuck/zerocopy-style casts and bincode 2's fixed-int config cover the same niche today.

**Why tier C:** First-party criterion output with the bench code in the repository; hardware and toolchain aren't stated.

## Use it when

- You encode small fixed-size structs in a hot loop and control both ends of the format

## Skip it when

- Your types contain String, Vec, maps or slices, which desse can't encode
- You need a maintained format with versioning; use bincode 2 or zerocopy

## How it is fast

The derive macros compute each type's encoded size at compile time and generate straight-line code that writes fields into a [u8; N] array and reads them back, with no serde visitor, no length checks and no heap buffer.

## What it costs

- Fixed-size types only
- Unmaintained since 2021

## Problems with the evidence

- One tiny struct measured
- bincode wrote into a Vec and returned a Result, desse returns a fixed array
- Hardware and toolchain not stated
- bincode 1.1 era; bincode 2 has a different, faster code path

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-09</summary>

> It is clear from above benchmarks that `bincode` takes `20.081 ns` on an average for serialization whereas `desse` takes `1.6326 ns`. The results are also similar for deserialization where `bincode` takes `22.094 ns` and `desse` takes `1.6101 ns`.
>
> — [github.com/devashishdxt/desse/blob/e698d736a17050c53af847e910b39f25…](https://github.com/devashishdxt/desse/blob/e698d736a17050c53af847e910b39f251f76f5ac/README.md)

</details>
