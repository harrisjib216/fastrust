# memcmp (memcmp for integer slices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> 2015 workaround that compared integer slices with memcmp, 67x faster than the slice == of the time; std now does the same itself.

| | |
|---|---|
| **Beats** | == on byte slices in early-2015 Rust, an element-by-element loop (rust-lang/rust issue 16913) |
| **Claimed result** | Two equal byte vectors: 2201 ns/iter (454 MB/s) with == vs 33 ns/iter (30303 MB/s) through memcmp, about 67x (derived from page data) |
| **Workload** | Comparing two equal 10,000-byte Vec<u8> for equality |
| **Metric** | time per comparison (ns/iter) and MB/s |
| **Toolchain** | Nightly rustc of early 2015 (version not stated) |
| **Measured** | 2015 |
| **Last commit** | 2015-04-21 |
| **Platforms** | Targets with libc memcmp |
| **Install** | cargo add memcmp (0.0.6, April 2015); not needed on current Rust |
| **Links** | [repository](https://github.com/daramos/rust-memcmp) · [documentation](https://docs.rs/memcmp) · [benchmark](https://github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972aa2e7d1fb/README.md) |

## Verdict

The 67x win was a workaround for a 2015 std that compared byte slices element by element. std now compares slices of bytewise-comparable elements with a single compare_bytes (memcmp) call, so == on &[u8] gets the same code without the crate; the crate itself has not changed since April 2015.

**Why tier C:** First-party cargo bench output with the benchmark code shown in the README; no hardware or compiler version, and the std behaviour it worked around has been fixed.

## Skip it when

- On any current Rust: == on slices of integers already lowers to one memcmp-style comparison.

## How it is fast

libc's memcmp compares many bytes per instruction with SIMD; the 2015 slice == compared one element per iteration and was not vectorized.

## What it costs

- Only for integer slices; adds an unsafe FFI call.

## Problems with the evidence

- Single microbenchmark on 10,000 equal bytes, the best case for memcmp.
- Measured against an early-2015 std.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Workaround for [Rust issue 16913](https://github.com/rust-lang/rust/issues/16913).
>
> — [github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972…](https://github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972aa2e7d1fb/README.md)

> ####test test::u8_slice_cmp  ... bench:      2201 ns/iter (+/- 113) = 454 MB/s
>
> — [github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972…](https://github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972aa2e7d1fb/README.md)

> ###test test::u8_memcmp     ... bench:        33 ns/iter (+/- 2) = 30303 MB/s
>
> — [github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972…](https://github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972aa2e7d1fb/README.md)

> let vec1 = vec![b'c';10_000];
>
> — [github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972…](https://github.com/daramos/rust-memcmp/blob/7f8384d2ab07dc431b3f4c507652972aa2e7d1fb/README.md)

> // When each element can be compared byte-wise, we can compare all the bytes // from the whole size in one call to the intrinsics.
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/core/src/slice/cmp.rs)

> compare_bytes(lhs as _, rhs as _, size) == 0
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/core/src/slice/cmp.rs)

</details>
