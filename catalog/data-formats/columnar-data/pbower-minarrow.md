# Minarrow (lightweight Arrow-compatible columnar arrays, against arrow-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Arrow-compatible columnar arrays with enum dispatch; its edge over arrow-rs in summing 1,000 ints compares a slice loop with arrow's indexed value(i).

| | |
|---|---|
| **Beats** | arrow-rs Int64Array (arrow 59), summed element by element with value(i) |
| **Claimed result** | Sum of 1,000 integers averaged over 1,000 runs: raw Vec<i64> 85 ns; Minarrow IntegerArray direct 88 ns, via enum 124 ns; arrow-rs Int64Array struct 147 ns, dyn 181 ns |
| **Workload** | Build a 1,000-element i64 array from a fresh Vec, then sum it, 1,000 times, timing each iteration with Instant |
| **Metric** | mean ns per build-and-sum |
| **Hardware** | Intel Core Ultra 7 155H, 32 GB |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Rust 1.97 nightly, release build |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target (nightly for SIMD features) |
| **Install** | cargo add minarrow |
| **Links** | [repository](https://github.com/pbower/minarrow) · [documentation](https://docs.rs/minarrow) · [benchmark](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/README.md) |

## Verdict

The 88 ns vs 147 ns table compares different loops, not different libraries: the arrow-rs cases index with value(i), a bounds-checked accessor, while the Minarrow cases iterate a slice, the same loop as the raw Vec case. arrow-rs exposes its buffer as a slice through values(), which was not measured. Each timed region also includes building the array, and the timer is read around a ~100 ns body, so the differences are close to Instant's own overhead.

**Why tier C:** First-party; the bench source, CPU, OS and nightly toolchain are given, but the comparison measures access style rather than the library.

## Skip it when

- You want faster loops over arrow-rs arrays: iterate values() or use arrow's compute kernels
- You depend on the arrow-rs ecosystem (Parquet, DataFusion, Flight)

## How it is fast

Arrays are enums over concrete typed arrays backed by 64-byte-aligned Vec64 buffers, so typed access compiles to a plain slice loop without trait objects.

## What it costs

- A separate type system from arrow-rs; interop goes through conversion or the C Data Interface

## Problems with the evidence

- Arrow measured with indexed value(i), Minarrow with slice iteration
- Array construction inside the timed region
- Sub-200 ns bodies timed with Instant per iteration

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Sum of 1,000 integers, averaged over 1,000 runs¹:
>
> — [github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2…](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/README.md)

> | Raw `Vec<i64>` | 85 ns | | Minarrow `IntegerArray` (direct) | 88 ns | | Minarrow `IntegerArray` (via enum) | 124 ns | | Arrow-rs `Int64Array` (struct) | 147 ns | | Arrow-rs `Int64Array` (dyn) | 181 ns |
>
> — [github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2…](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/README.md)

> Intel Core Ultra 7 155H · 32 GB · Ubuntu 24.04 · 1.97-nightly release build.
>
> — [github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2…](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/README.md)

> let start = Instant::now();             let arr = ArrowI64Array::from(data);             let mut acc = 0i64;             for i in 0..arr.len() {                 acc += arr.value(i);             }
>
> — [github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2…](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/benches/hotloop_benchmark_avg_std.rs)

> let slice = int_arr.data.as_slice();             for &v in slice {                 acc += v;             }
>
> — [github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2…](https://github.com/pbower/minarrow/blob/56b9c3145ca6d3c8e325829f1c1300e23e2076ee/benches/hotloop_benchmark_avg_std.rs)

> Returns the values of this array
>
> — [docs.rs/arrow-array/59.0.0/arrow_array/array/struct.PrimitiveArray.…](https://docs.rs/arrow-array/59.0.0/arrow_array/array/struct.PrimitiveArray.html)

> Panics if index i is out of bounds
>
> — [docs.rs/arrow-array/59.0.0/arrow_array/array/struct.PrimitiveArray.…](https://docs.rs/arrow-array/59.0.0/arrow_array/array/struct.PrimitiveArray.html)

</details>
