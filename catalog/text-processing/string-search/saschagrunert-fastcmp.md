# fastcmp (byte slice equality)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Compare trait whose feq replaces == on byte slices with a build-script-generated, length-specialised word compare; claims 2.5x over std at 256 bytes in one 2017 microbenchmark.

| | |
|---|---|
| **Beats** | std's == on &[u8] (which calls memcmp), on a 2017 nightly |
| **Claimed result** | Two 256-byte &[u8]: fast_compare 14 ns/iter (18285 MB/s) vs slice == 35 ns/iter (7314 MB/s) when equal and 37 ns/iter (6918 MB/s) when unequal in the last byte; about 2.5x (derived from page data) |
| **Workload** | Equality of two 256-byte Vec<u8> (equal, and differing only in the last byte), compared with == versus fastcmp's feq |
| **Metric** | Time per comparison (ns/iter) and throughput (MB/s) |
| **Toolchain** | Nightly Rust with #![feature(test)] (version not stated) |
| **Measured** | 2017-02 |
| **Last commit** | 2017-02-07 |
| **Platforms** | Any in principle; relies on unaligned loads that only x86-style targets tolerate |
| **Install** | cargo add fastcmp |
| **Links** | [repository](https://github.com/saschagrunert/fastcmp) · [documentation](https://docs.rs/fastcmp) · [benchmark](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md) |

## Verdict

The README's one benchmark shows 14 ns against 35-37 ns for std's slice == at exactly 256 bytes, a plausible gain for short slices from an inlined, length-specialised word compare instead of a memcmp call. It is a single size on an unstated 2017 nightly and machine, longer slices fall back to the same memcmp std uses, and the generated code reads u64/u32/u16 through pointer casts of arbitrary &[u8] addresses, which are unaligned reads and undefined behaviour in Rust.

**Why tier C:** First-party libtest benchmark with the bench code in the repository, but no hardware, OS or rustc version and only one input size.

## Use it when

- Studying how length-specialised comparisons avoid memcmp call overhead for short fixed-size keys

## Skip it when

- Any production code: the casts read unaligned u64/u32/u16 values from &[u8], which is undefined behaviour
- Slices longer than 256 bytes, where it calls the same memcmp that std's == does
- Targets that fault on unaligned access

## How it is fast

build.rs generates a match on the slice length (1 to 256) where each arm compares the bytes as a fixed chain of u64/u32/u16/u8 loads, so short comparisons are inlined with no call into memcmp; lengths above 256 call memcmp.

## What it costs

- A 256-arm generated match increases code size at every call site (inline(always))
- unsafe raw-pointer reads with no alignment handling

## Problems with the evidence

- One benchmark size (256 bytes) and no machine or rustc version
- The README mentions a simd_support feature that the published Cargo.toml does not define
- 2017 numbers; modern rustc and libc memcmp implementations have changed since, and the crate has not been updated
- Unaligned *const u64 / u32 / u16 dereferences are undefined behaviour in Rust regardless of the target

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The library is intended to provide a faster byte slice comparison than the standard library.
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> The benchmarking results for comparison of two `&[u8]` with a size of 256:
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> test fast_compare_equal    ... bench:          14 ns/iter (+/- 9) = 18285 MB/s
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> test fast_compare_unequal  ... bench:          14 ns/iter (+/- 0) = 18285 MB/s
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> test slice_compare_equal   ... bench:          35 ns/iter (+/- 29) = 7314 MB/s
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> test slice_compare_unequal ... bench:          37 ns/iter (+/- 3) = 6918 MB/s
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/README.md)

> assert!(&vec2 == &vec1);
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/benches/main.rs)

> unsafe {*($left.offset($offset) as *const $var) == *($right.offset($offset) as *const $var)}
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/src/lib.rs)

> static OPT_LEN: usize = 256;
>
> — [github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4…](https://github.com/saschagrunert/fastcmp/blob/82d9d5c960b9d57065ad3cc73ded4105909a45f9/build.rs)

</details>
