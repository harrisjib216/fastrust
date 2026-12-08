# fast-math (approximate f32 log2, exp, exp2, atan, atan2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Approximate f32 log2, exp and atan; its one timing (2015) shows log2 3.6x faster than std at up to 2.2% relative error.

| | |
|---|---|
| **Beats** | std's f32::log2 (the platform libm's log2f), as of 2015 |
| **Claimed result** | f32 log2: x.log2() 14.3 ns, fast_math::log2 4.0 ns, log2_raw 2.7 ns (3.6x and 5.3x) (ratios derived from page data) |
| **Workload** | Time per call of a single f32 log2; the input set and benchmark harness are not stated (the table dates from the crate's first commit in May 2015). |
| **Metric** | latency |
| **Measured** | 2015-05-10 |
| **Last commit** | 2019-01-13 |
| **Platforms** | portable; no_std |
| **Install** | cargo add fast-math |
| **Links** | [repository](https://github.com/huonw/fast-math) · [documentation](https://docs.rs/fast-math) · [benchmark](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/log.rs) |

## Verdict

The only published timing is a 2015 table for one function: log2 at 4.0 ns against 14.3 ns for x.log2() (3.6x), with no hardware or toolchain. glibc rewrote log2f, logf, expf and the rest in 2.27 (2018), and on a current glibc log2f takes about 7 cycles per call, so the 2015 baseline is gone. The approximations carry up to 2.2% relative error.

**Why tier C:** First-party numbers in a doc comment with no hardware, OS or rustc version; the criterion benches in the repository were added in 2019 and their results were never published.

## Use it when

- Graphics, audio or heuristics code where about 1% to 2% relative error is acceptable and you have measured log2 or exp as a bottleneck on your own target.

## Skip it when

- You need accuracy near std's: a relative error of 0.022 is on the order of 100,000 ULP in f32.
- You have not re-measured: the only published comparison is from 2015, and glibc's log2f, logf and expf were rewritten in 2018.
- You need a maintained crate: no commits since January 2019.

## How it is fast

log2 splits the float's bits into exponent and mantissa and approximates log2 of the mantissa with a short polynomial; exp and exp2 build the result's exponent bits directly and correct the fraction the same way; atan uses a quadratic approximation. The _raw variants skip the checks for zero, negative, subnormal, infinite and NaN inputs.

## What it costs

- Maximum relative error under 0.022 for log2 (absolute under 0.009), under 0.011 for exp and exp2 with normal results, absolute error under 0.0038 for atan.
- The _raw variants return unspecified results outside their valid input ranges.

## Problems with the evidence

- A single function and three numbers, written in the crate's first commit (10 May 2015, five days before Rust 1.0), with no hardware, OS, libm or rustc version.
- The exp and exp2 docs promise that the raw variants are "% faster" with the number missing; no timing was ever published for exp, exp2, atan or atan2.
- The current glibc figure (7.387 cycles per log2f call) comes from the CORE-MATH project's benchmark on an Intel Xeon Silver 4214, not a head-to-head with fast-math.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> |    `x.log2()` | 14.3           |
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/log.rs)

> |     `log2(x)` | 4.0            |
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/log.rs)

> | `log2_raw(x)` | 2.7            |
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/log.rs)

> 0.022. The maximum absolute error is less than 0.009.
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/log.rs)

> functions that are much faster, at the expense of some
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/lib.rs)

> but is % faster.
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/exp.rs)

> The maximum absolute error across all f32s is less than 0.0038.
>
> — [github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4…](https://github.com/huonw/fast-math/blob/704ae2eae0d0dab22e14e6a2e71dae669c4354d1/src/atan.rs)

> Optimized generic expf, exp2f, logf, log2f, powf, sinf, cosf and sincosf.
>
> — [sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS;hb=refs/tags/gl…](https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS;hb=refs/tags/glibc-2.27)

> log2f 10.001 7.387 7.418 9.301 9.029
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> opts.set('lib1', {title:'GNU libc 2.43', col:colGNU});
>
> — [core-math.gitlabpages.inria.fr/perfdraw.js](https://core-math.gitlabpages.inria.fr/perfdraw.js)

</details>
