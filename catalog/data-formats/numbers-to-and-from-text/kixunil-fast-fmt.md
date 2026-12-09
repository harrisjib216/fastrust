# fast_fmt (statically dispatched formatting, against core::fmt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MITNFA` · 🔴 abandoned

> A generic, statically dispatched alternative to core::fmt that wrote two strings into a String 4.7x faster than write! in its only benchmark.

| | |
|---|---|
| **Beats** | core::fmt / std::fmt via write! into a String |
| **Claimed result** | Writing a short &str twice into a new String: core::fmt write! 122 ns/iter vs fast_fmt fwrite! 26 ns/iter, which the README calls more than four times faster; about 4.7x (derived from page data) |
| **Workload** | write!(string, "{}{}", TEST_STR, TEST_STR) against fwrite!(string, TEST_STR, TEST_STR) with TEST_STR = "Hello world1" |
| **Metric** | time per iteration (libtest #[bench], ns/iter) |
| **Measured** | 2017-05-29 |
| **Last commit** | 2020-08-04 |
| **Platforms** | no_std targets and std |
| **Install** | cargo add fast_fmt |
| **Links** | [repository](https://github.com/kixunil/fast_fmt) · [documentation](https://docs.rs/fast_fmt) · [benchmark](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/README.md) |

## Verdict

The single benchmark, writing the same short &str twice into a fresh String, shows fast_fmt 4.7x faster than write!, but it only exercises string pieces, where fast_fmt's size hint pre-allocates the buffer. The README itself warns that its benchmarks may be misleading, and the work-in-progress crate stopped in 2020.

**Why tier C:** First-party libtest numbers with the benchmark in the crate's source, but no hardware, compiler or date beyond the commit.

## Use it when

- You are experimenting with formatting in a hot path and can live with a non-standard macro and trait

## Skip it when

- You need format strings, padding, Debug or anything beyond the few implemented types
- You want a maintained crate; for numbers use itoa or ryu, and for strings push_str with a reserved capacity

## How it is fast

Formatting goes through a generic Fmt trait instead of core::fmt's trait objects and Arguments struct, so the compiler can inline everything, writers get a size hint to pre-allocate, and infallible writers use an uninhabited error type so error checks compile away.

## What it costs

- Not compatible with format strings or the Display/Debug ecosystem
- Few implementations for primitive types

## Problems with the evidence

- One micro-benchmark of two string pieces, where pre-allocation does most of the work
- The README warns that its benchmarks may be misleading
- No hardware or compiler stated; 2017
- Abandoned work in progress

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> test bench::bench_core_fmt ... bench:         122 ns/iter (+/- 24) test bench::bench_fast_fmt ... bench:          26 ns/iter (+/- 1)
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/README.md)

> It's consistently more than four times faster!
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/README.md)

> Information in this README (especially benchmarks) may be misleading.
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/README.md)

> Use of `size_hint` allows writers to e.g. pre-allocate large enough buffer.
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/README.md)

> write!(&mut string, "{}{}", TEST_STR, TEST_STR).unwrap();
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/src/lib.rs)

> const TEST_STR: &str = "Hello world1";
>
> — [github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8…](https://github.com/kixunil/fast_fmt/blob/150963c89dda8f40f530a9eb7e7a2e5ce8ea79ba/src/lib.rs)

</details>
