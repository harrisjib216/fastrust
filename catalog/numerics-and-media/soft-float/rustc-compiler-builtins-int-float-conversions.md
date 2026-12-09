# compiler-builtins integer/float conversions (u128 as f64, May 2022)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Software floating point](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT AND Apache-2.0 WITH LLVM-exception AND (MIT OR Apache-2.0)` · 🟢 active

> Rewritten integer/float conversion intrinsics in compiler-builtins; u128 as f64 went from 7.7 ns to 4.8 ns in its author's benchmark and is now the default.

| | |
|---|---|
| **Beats** | compiler-builtins' previous int-to-float routines (ported from LLVM compiler-rt), which `x as f64` on a u128 calls |
| **Claimed result** | u128 to f64: built-in 'as f64' 7.7 nanoseconds per conversion vs 4.8 nanoseconds ('almost twice as fast'); an architecture-specific version 'another two times faster (2.3 nanoseconds)' |
| **Workload** | Converting u128 values to f64 in a criterion loop |
| **Metric** | Time per conversion (criterion) |
| **Measured** | 2022-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Targets that lower 128-bit (and other non-native) integer-float conversions to compiler-builtins calls |
| **Install** | Built in: merged into compiler-builtins in May 2022 (compiler_builtins 0.1.73) and used by `as` casts on later toolchains; the standalone floatconv crate has the architecture-specific variants |
| **Links** | [repository](https://github.com/rust-lang/compiler-builtins) · [documentation](https://blog.m-ou.se/floats/) · [benchmark](https://blog.m-ou.se/floats/) |

## Verdict

Mara Bos measured the built-in u128-to-f64 cast at 7.7 ns per conversion and her branch-free bit-manipulation version at 4.8 ns, with an architecture-specific variant at 2.3 ns, and her conversion functions for every integer and float pair were merged into compiler-builtins in May 2022. Because the merged code is now what `as` casts call, the improvement is the default on current toolchains; the measurement is one criterion run on an unstated machine.

**Why tier C:** First-party blog post with a criterion benchmark; the code is public (floatconv and compiler-builtins) but the CPU, OS and rustc version are not stated.

## Use it when

- Nothing to do: any `as` cast between integers and floats that the target lowers to compiler-builtins uses it
- The floatconv crate if you want its architecture-specific fast paths explicitly

## Skip it when

- Conversions the CPU supports natively (for example i64 to f64 on x86-64), which never call compiler-builtins

## How it is fast

Computes the f64 bit pattern directly: finds the leading one with leading_zeros, shifts the mantissa into place, and does round-to-nearest-even with branch-free bit tricks on 64-bit halves instead of full 128-bit arithmetic.

## What it costs

- None for users; it is a drop-in replacement for the old intrinsics

## Problems with the evidence

- Single benchmark on an unstated machine
- Only conversions without a native instruction (128-bit, or 64-bit on 32-bit targets) benefit

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> except that my final version is faster than the builtin conversion of every compiler I tested.
>
> — [blog.m-ou.se/floats/](https://blog.m-ou.se/floats/)

> An average of 7.7 nanoseconds per conversion. Not bad.
>
> — [blog.m-ou.se/floats/](https://blog.m-ou.se/floats/)

> Wow. 4.8 nanoseconds per iteration. That’s almost twice as fast!
>
> — [blog.m-ou.se/floats/](https://blog.m-ou.se/floats/)

> to perform u128-to-f64 conversion another two times faster (2.3 nanoseconds),
>
> — [blog.m-ou.se/floats/](https://blog.m-ou.se/floats/)

> Update (2022-05-31): My conversion functions have been merged into rust/compiler-builtins for all conversions between all integer and floating point types.
>
> — [blog.m-ou.se/floats/](https://blog.m-ou.se/floats/)

</details>
