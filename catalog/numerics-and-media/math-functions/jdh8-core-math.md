# core-math (Rust API for the correctly rounded CORE-MATH C library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust API over C (CORE-MATH sources compiled by core-math-sys's build script)` · `MIT` · 🟢 active

> Rust API for the correctly rounded CORE-MATH C library; faster than glibc on 39 of 54 float/double functions, but slower on exp, log and pow.

| | |
|---|---|
| **Beats** | std's f32/f64 methods calling the system libm; in the cited numbers, GNU libc 2.43's libm on x86_64 |
| **Claimed result** | Reciprocal throughput in cycles per call, CORE-MATH vs GNU libc 2.43: sin 25.952 vs 38.286, sinf 11.457 vs 21.631, cosf 11.168 vs 21.1, atan2 28.03 vs 64.007, erf 35.28 vs 87.876 (1.5x-2.5x faster); slower on exp 15.523 vs 11.115, log 15.774 vs 13.864, pow 54.548 vs 38.107, cos 56.757 vs 41.941, tan 78.719 vs 45.241, logf 11.953 vs 7.418, powf 34.159 vs 17.575 (1.1x-1.9x slower) (ratios derived from page data). Faster on 39 of 54 C99 float and double functions in throughput and 41 of 54 in latency (derived from page data) |
| **Workload** | CORE-MATH's benchmark of each C99 and C23 function in C: average clock cycles per call as reciprocal throughput (independent calls) and latency (dependent calls), against GNU libc 2.43, Intel's icx 2026.1.0 math library, LLVM libc and AMD LibM 5.3. |
| **Metric** | throughput (cycles per call) |
| **Hardware** | Intel Xeon Silver 4214 |
| **Toolchain** | GCC 15.2.0 (C, not rustc); GNU libc compiled with -O3 -march=native and linked statically |
| **Last commit** | 2026-09-27 |
| **Platforms** | Any target with a C compiler at build time (GCC or Clang); stable Rust 1.85+; the f16 and f128 functions need nightly |
| **Install** | cargo add core-math |
| **Links** | [repository](https://github.com/jdh8/core-math) · [documentation](https://docs.rs/core-math) · [benchmark](https://core-math.gitlabpages.inria.fr/) |

## Verdict

CORE-MATH's own benchmark puts it ahead of GNU libc 2.43 on 39 of 54 C99 float and double functions, by up to 2.5x (sin, sinf, cosf, atan2, erf), but 1.1x-1.9x behind on the functions most code calls (exp, log and pow in both precisions, cos and tan in double). It is mainly an accuracy upgrade, glibc 2.42 and 2.44 already ship many of its functions, and the numbers measure the C library, not the Rust crate.

**Why tier C:** First-party numbers from the CORE-MATH project, with CPU and compiler stated, but measured in C rather than through the Rust crate; the crate's own std-vs-core_math benches publish no results.

## Use it when

- You need correctly rounded results that are identical across platforms and libm versions, for example for reproducible simulations or reference checks.
- Your hot functions are ones it measured faster than glibc on: sin, sinf, cosf, atan2, erf, tgamma, lgamma.

## Skip it when

- Your hot loop is exp, log or pow (either precision), or cos or tan in double: glibc 2.43 measured 1.1x-1.9x faster.
- You use glibc 2.42 or later and the float functions it already took from CORE-MATH (acosf, cbrtf, tanf, erff, atan2f and others): std already calls the same algorithms.
- You ship portable binaries: core-math-sys builds the C with -march=native unless TARGET_CPU is set.
- Your build cannot use a C compiler.

## How it is fast

Each CORE-MATH function evaluates a fast polynomial path in double or double-double precision, checks whether the error bound already decides the correctly rounded result, and only falls back to a slower accurate path for rare hard-to-round inputs. It skips errno handling, and core-math-sys compiles the C with -march=native by default, so FMA is used where the CPU has it. The wins come where its range reduction and polynomials are newer than glibc's (sin, atan2, erf, gamma functions); glibc's table-driven exp, log and pow stay ahead.

## What it costs

- Needs a C compiler, and the default -march=native build can fail with illegal-instruction errors on older CPUs unless TARGET_CPU is set.
- No errno, and the CORE-MATH page says its routines do not necessarily handle NaN, infinities or zero, or set the underflow, overflow and inexact flags, correctly.
- Correct rounding (at most 0.5 ULP error) costs time on functions where glibc's not-quite-correctly-rounded code is already very fast.

## Problems with the evidence

- The numbers measure the CORE-MATH C library compiled by GCC 15.2.0, not the Rust crate; through the crate every call is an FFI call into a separately compiled object, with no inlining.
- First-party: the CORE-MATH team runs the benchmark and the page draws it as a chart from throughput.out and latency.out. The page gives no date; the library versions (GNU libc 2.43, icx 2026.1.0) place it in 2026.
- One Intel Xeon. GNU libc was built with -O3 -march=native and linked statically, which favors it over the usual dynamically linked libm, while glibc also pays for errno handling that CORE-MATH skips.
- The crate's own criterion benches (benches/all.rs) compare core_math, std and libm on every function but publish no results.
- The data files are regenerated as the libraries change, so the quoted rows can move.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> Meanwhile, its speed is competitive with the most popular C libraries, even faster most of the time.
>
> — [github.com/jdh8/core-math/blob/a074c66b8abae33ed4ce58ff22a99d43d760…](https://github.com/jdh8/core-math/blob/a074c66b8abae33ed4ce58ff22a99d43d760dec1/README.md)

> CORE-MATH is a correctly rounded mathematical library in C. Correct rounding is the theoretical accuracy and beats most old C libraries such as glibc.
>
> — [github.com/jdh8/core-math/blob/a074c66b8abae33ed4ce58ff22a99d43d760…](https://github.com/jdh8/core-math/blob/a074c66b8abae33ed4ce58ff22a99d43d760dec1/README.md)

> Average number of clock cycles needed by CORE-MATH functions on an Intel Xeon Silver 4214, with GCC 15.2.0, compared to GNU libc, the Intel Math Library and LLVM libc (GNU libc was compiled with -O3 -march=native and linked statically, and GNU libc supports errno by default, whereas CORE-MATH does not):
>
> — [core-math.gitlabpages.inria.fr/](https://core-math.gitlabpages.inria.fr/)

> opts.set('lib0', {title:'CORE-MATH 1bc1e388', col:colCM}); opts.set('lib1', {title:'GNU libc 2.43', col:colGNU});
>
> — [core-math.gitlabpages.inria.fr/perfdraw.js](https://core-math.gitlabpages.inria.fr/perfdraw.js)

> sinf 11.457 21.631 10.821 13.316 31.288
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> cosf 11.168 21.1 10.978 19.705 32.387
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> expf 9.743 8.519 6.78 10.009 15.928
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> logf 11.953 7.418 7.567 13.273 8.78
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> powf 34.159 17.575 18.34 35.849 19.737
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> atan2 28.03 64.007 19.691 52.324 52.486
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> cos 56.757 41.941 15.591 36.535 32.554
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> erf 35.28 87.876 23.622 -1 167.916
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> exp 15.523 11.115 9.506 21.67 11.095
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> log 15.774 13.864 13.282 15.549 14.953
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> pow 54.548 38.107 31.059 58.207 49.476
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> sin 25.952 38.286 15.475 36.393 32.302
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> tan 78.719 45.241 28.527 46.28 36.609
>
> — [core-math.gitlabpages.inria.fr/throughput.out](https://core-math.gitlabpages.inria.fr/throughput.out)

> nine binary64 functions are integrated into the GNU libc up from release 2.44 (acosh, asinh, atanh, cosh, erf, erfc, lgamma, tanh, tgamma), and the following binary32 functions are integrated into the GNU libc up from release 2.42:
>
> — [core-math.gitlabpages.inria.fr/](https://core-math.gitlabpages.inria.fr/)

> these implementations only care about correct rounding for regular numbers, they do not necessarily correctly deal with NaN, infinities or zero, set the underflow and overflow exceptions, nor the inexact flag.
>
> — [core-math.gitlabpages.inria.fr/](https://core-math.gitlabpages.inria.fr/)

> flag.push(std::env::var_os("TARGET_CPU").unwrap_or_else(|| "native".into()));
>
> — [github.com/jdh8/core-math-sys/blob/b63a9f2d50785683cd83caac4d847ecf…](https://github.com/jdh8/core-math-sys/blob/b63a9f2d50785683cd83caac4d847ecf049256d3/build.rs)

</details>
