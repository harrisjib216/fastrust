# unsafe_unwrap (unchecked unwrap for Option and Result)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Error handling and error context](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> An unsafe unwrap without the None/Err check, measured 3x faster than unwrap() in a 2017 microbenchmark and since replaced by std's unwrap_unchecked.

| | |
|---|---|
| **Beats** | std Option::unwrap() |
| **Claimed result** | 1,000 unwraps of a black_box'd Some per iteration: unwrap() 929 ns/iter vs unsafe_unwrap() 302 ns/iter; about 3.1x, or roughly 0.6 ns saved per call (derived from page data) |
| **Workload** | A loop of 1,000 unwraps of a static Option<&u32> passed through black_box |
| **Metric** | time per iteration (libtest #[bench], ns/iter) |
| **Measured** | 2017-07 |
| **Last commit** | 2017-07-12 |
| **Platforms** | Any target Rust supports, including no_std |
| **Install** | cargo add unsafe_unwrap (or use Option::unwrap_unchecked from std 1.58+) |
| **Links** | [repository](https://github.com/nvzqz/unsafe-unwrap-rs) · [documentation](https://docs.rs/unsafe_unwrap) · [benchmark](https://github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86482b9483934c/README.md) |

## Verdict

The README's benchmark shows 1,000 unwraps taking 302 ns instead of 929 ns, about 3x, but that is roughly 0.6 ns per call in a loop where black_box forces the check every time; in real code the branch is predicted or optimized away. std has offered the same thing as Option::unwrap_unchecked since Rust 1.58, and this crate hasn't changed since 2017.

**Why tier C:** First-party libtest numbers with the benchmark in the source, but no hardware, compiler or date.

## Use it when

- A profile shows an unwrap check in a hot loop that the optimizer can't remove, and you can prove the value is always present

## Skip it when

- You are on Rust 1.58 or newer: use Option::unwrap_unchecked or Result::unwrap_unchecked
- You can't prove the invariant; a wrong call is undefined behaviour

## How it is fast

In release builds it tells the compiler the None or Err case is unreachable, so the comparison and panic path disappear; in debug builds it behaves like unwrap.

## What it costs

- Undefined behaviour if the value is None or Err in a release build

## Problems with the evidence

- Microbenchmark of a single predictable branch
- std absorbed the feature in Rust 1.58 (January 2022)
- No hardware or compiler stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | `bench_normal_unwrap_1000` | `bench_unsafe_unwrap_1000` |
>
> — [github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86…](https://github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86482b9483934c/README.md)

> | 929 ns/iter (+/- 176)      | 302 ns/iter (+/- 28)       |
>
> — [github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86…](https://github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86482b9483934c/README.md)

> It behaves similar to `unwrap()` in unoptimized builds and will remove checks in optimized builds.
>
> — [github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86…](https://github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86482b9483934c/README.md)

> black_box(black_box(r).unsafe_unwrap());
>
> — [github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86…](https://github.com/nvzqz/unsafe-unwrap-rs/blob/645ba313dfbf7658ee32c2ae2d86482b9483934c/src/lib.rs)

> Option::unwrap_unchecked
>
> — [blog.rust-lang.org/2022/01/13/Rust-1.58.0/](https://blog.rust-lang.org/2022/01/13/Rust-1.58.0/)

</details>
