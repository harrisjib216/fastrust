# fast_inv_sqrt

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `WTFPL OR MIT OR Apache-2.0` · 🔴 abandoned

> The Quake III fast inverse square root as a Rust trait; its 2016 README times it 2.2x to 3.3x faster than an exact 1/sqrt, at the cost of about 0.2% error.

| | |
|---|---|
| **Beats** | Exact f1 / f2.sqrt() with std's f32/f64 sqrt and a floating-point divide |
| **Claimed result** | README (cargo bench on nightly): f32 inv_sqrt32 6 ns/iter vs 13 ns/iter for f1 / f2.sqrt(); f64 inv_sqrt64 6 ns/iter vs 20 ns/iter. With the omit-checking feature, which skips input validation: 2 ns/iter (plain) and 3 ns/iter (real) vs 13 and 20 ns/iter. About 2.2x (f32) and 3.3x (f64) faster with checks and 4.3x to 10x without (derived from page data). |
| **Workload** | libtest microbenchmarks computing one inverse square root of a black_boxed constant (plain) or multiplying a second value by it (real) |
| **Metric** | time per operation (ns/iter) |
| **Toolchain** | Rust nightly with the nightly feature (version not stated) |
| **Measured** | 2016-06 |
| **Last commit** | 2016-08-07 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fast_inv_sqrt |
| **Links** | [repository](https://github.com/emkw/rust-fast_inv_sqrt) · [documentation](https://docs.rs/fast_inv_sqrt) · [benchmark](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md) |

## Verdict

The 2016 README shows the Quake-style approximation at 6 ns/iter against 13 ns/iter (f32) and 20 ns/iter (f64) for an exact divide by sqrt, so it was faster on the author's machine, but it is an approximation (one Newton step; the crate's own tests accept up to 0.2% relative error), the omit-checking numbers give wrong answers for negative and denormal inputs, and the README leaves out the hardware rsqrtss estimate that the crate's own benches include.

**Why tier C:** First-party README with libtest output; the benchmark code is in the repository, but the CPU, OS and nightly compiler version are not stated.

## Use it when

- An approximate 1/sqrt(x) with roughly 0.2% relative error is acceptable, for example normalising vectors in a game or a toy renderer, and you have measured it beating the exact version on your target

## Skip it when

- You need correctly rounded results; use 1.0 / x.sqrt()
- You target x86 with SSE, where the rsqrtss/rsqrtps estimate instructions (optionally with a Newton step) are usually the faster approximation
- Inputs can be negative, zero or denormal and you want the omit-checking speed

## How it is fast

It reinterprets the float's bits as an integer, subtracts half of them from a magic constant (Lomont's 0x5f375a86 for f32, 0x5fe6ec85e7de30da for f64) to get a first guess, and refines it with a single Newton-Raphson step, avoiding the hardware square root and divide.

## What it costs

- Accuracy: one Newton iteration, with tests that allow 0.2% relative error
- Unmaintained since 2016

## Problems with the evidence

- Numbers are from June 2016 on an unstated CPU and nightly compiler; floating-point divide and sqrt latency has dropped on later CPUs, so the gap may be smaller today
- The baseline is an exact divide plus sqrt, not the hardware reciprocal-square-root estimate; the crate's source benchmarks rsqrtss and LLVM intrinsics but the README does not report those results
- The omit-checking figures come from skipping the sign and normality checks, which the README says produces invalid results for denormalized and negative values
- Single-value microbenchmarks; no throughput over arrays where the compiler could vectorise the exact version

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> "_ref_" benchmarks use f1 / f2.sqrt() "_impl_" benchmarks use f1 * f2.inv_sqrtXX()
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> test test32::bench_plain_impl ... bench:           6 ns/iter (+/- 0) test test32::bench_plain_ref  ... bench:          13 ns/iter (+/- 0)
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> test test64::bench_plain_impl ... bench:           6 ns/iter (+/- 0) test test64::bench_plain_ref  ... bench:          20 ns/iter (+/- 0)
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> Feature 'omit-checking' disables checks of if value passed is_sign_positive() and  is_normal(), and will produce invalid results for denormalized and negative values, but this is fast:
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> test test32::bench_plain_impl ... bench:           2 ns/iter (+/- 0)
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> test test32::bench_real_impl  ... bench:           3 ns/iter (+/- 0)
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> This was made purely for fun and testing crates.io publishing, but may actually be usable.
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/README.md)

> assert_le!(relative_diff, 0.002);
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/src/lib.rs)

> asm!("rsqrtss $1, $0" : "=x"(ret) : "x"(f) );
>
> — [github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1e…](https://github.com/emkw/rust-fast_inv_sqrt/blob/b9b59161343b7d72131ff9e8d1ee3221d6cf1ef1/src/lib.rs)

</details>
