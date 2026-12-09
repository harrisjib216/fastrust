# unchecked_unwrap

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Error handling and error context](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Unsafe unwrap without the None/Err check; about 0.4 ns saved per call in a microbenchmark, and in std as unwrap_unchecked since Rust 1.58.

| | |
|---|---|
| **Beats** | std Option/Result unwrap() and expect() |
| **Claimed result** | per 1,000 calls, checked vs unchecked: expect_option 798 vs 407 ns, expect_result 724 vs 374 ns, unwrap_option 802 vs 345 ns, unwrap_result 743 vs 407 ns |
| **Workload** | 1,000 unwrap/expect calls on a black_box'd Some/Ok value per iteration |
| **Metric** | time (ns/iter, libtest bench) |
| **Hardware** | GitHub Actions runner (unspecified) |
| **Toolchain** | nightly (version not stated) |
| **Measured** | 2020-06 |
| **Last commit** | 2022-03-22 |
| **Platforms** | Any; no_std |
| **Install** | cargo add unchecked_unwrap |
| **Links** | [repository](https://github.com/daxpedda/unchecked_unwrap) · [documentation](https://docs.rs/unchecked_unwrap) · [benchmark](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md) |

## Verdict

The CI sample shows about 2x (e.g. unwrap_option 802 vs 345 ns per 1,000 calls), but that is roughly 0.4 ns per call in a loop where black_box forces the check every time; in real code the branch is usually predicted or removed by the optimizer. std has offered the same thing as Option::unwrap_unchecked and Result::unwrap_unchecked since Rust 1.58 (January 2022), and the crate has not changed since March 2022.

**Why tier C:** First-party nightly #[bench] code is public; the sample is from an unspecified GitHub Actions runner with no toolchain version.

## Use it when

- Never for new code: use std's unwrap_unchecked, which does the same

## Skip it when

- Any toolchain at or above Rust 1.58
- You have not proven the value is always Some/Ok: a wrong call is undefined behavior

## How it is fast

Replaces the panic branch with core::hint::unreachable_unchecked (checked only under debug_assertions), letting the compiler drop the discriminant test.

## What it costs

- Undefined behavior instead of a panic when the invariant is wrong

## Problems with the evidence

- Microbenchmark of a single predictable branch
- std absorbed the feature in Rust 1.58
- Hardware is an unspecified CI runner

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> test checked::expect_option   ... bench:         798 ns/iter (+/- 90)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test checked::expect_result   ... bench:         724 ns/iter (+/- 109)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test checked::unwrap_option   ... bench:         802 ns/iter (+/- 52)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test checked::unwrap_result   ... bench:         743 ns/iter (+/- 176)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test unchecked::expect_option ... bench:         407 ns/iter (+/- 93)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test unchecked::expect_result ... bench:         374 ns/iter (+/- 48)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test unchecked::unwrap_option ... bench:         345 ns/iter (+/- 53)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> test unchecked::unwrap_result ... bench:         407 ns/iter (+/- 22)
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> A sample result from the CI running on Github Actions:
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/README.md)

> for _ in 0..1000 {                 black_box(black_box(option).unwrap());
>
> — [github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43…](https://github.com/daxpedda/unchecked_unwrap/blob/267c09229fa146114b4d98e43a4fe55c2a98c0b8/benches/benches.rs)

</details>
