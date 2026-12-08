# fastapprox (port of Paul Mineiro's fastapprox: fast and faster f32 approximations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust port of fastapprox's f32 approximations; the 15%-error "faster" set beats std 1.2x-5.6x, the 1%-error "fast" set wins on log and pow only.

| | |
|---|---|
| **Beats** | std's f32 methods (log2, ln, exp, powf, sin, tan, tanh and others), calling the platform libm on a 2013 MacBook Pro |
| **Claimed result** | ns per 1,000 calls, std vs fast vs faster: log2 5,087 vs 1,998 vs 1,206; ln 5,175 vs 2,087 vs 1,214; pow 13,147 vs 6,769 vs 2,365; exp 2,760 vs 3,774 vs 1,400; tanh 4,056 vs 5,598 vs 1,921; sin (full range) 7,215 vs 6,483 vs 3,973; tan (full range) 7,695 vs 10,299 vs 6,214. fast: 2.5x on log2 and ln, 1.9x on pow, 1.1x on sin, 0.73x (slower) on exp, 0.72x on tanh, 0.75x on tan; faster: 1.2x-5.6x (ratios derived from page data) |
| **Workload** | cargo bench with the bencher crate: each iteration sums f(x) for x = 0, 1, ..., 999 as f32, comparing std's f32 methods with fastapprox::fast and fastapprox::faster; ns per iteration of 1,000 calls. |
| **Metric** | time |
| **Hardware** | MacBook Pro (Late 2013), 2.6 GHz Intel Core i7 |
| **Toolchain** | cargo bench (bench profile); rustc version not stated |
| **Measured** | 2018-01-12 |
| **Last commit** | 2023-09-11 |
| **Platforms** | portable (scalar f32 only, bit manipulation through transmute) |
| **Install** | cargo add fastapprox |
| **Links** | [repository](https://github.com/loony-bean/fastapprox-rs) · [documentation](https://docs.rs/fastapprox) · [benchmark](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs) |

## Verdict

Only the "faster" variants, which the crate's tests hold to 15% relative error, are clearly faster than std (1.2x-5.6x). The "fast" variants, held to 1%, are 2.5x faster for log2 and ln and 1.9x for pow, but only 1.1x for full-range sin and slower than std for exp, tanh, sinh, cosh and sigmoid. The numbers are from January 2018 on a 2013 laptop, and the crate has had no functional change since.

**Why tier C:** First-party cargo bench output with public benchmark code and the CPU stated, but no rustc version or OS, and the numbers are from 2018.

## Use it when

- Machine learning or DSP code where a few percent of error is tolerable and log, ln or pow is the bottleneck: the fast set is 1.9x-2.5x faster there at about 1% error.
- You can live with 15% error in exchange for the faster set's 1.2x-5.6x.

## Skip it when

- You need exp, tanh, sinh, cosh, sigmoid, or 2^x at 1% accuracy: the fast versions measured slower than std.
- You need results close to the correctly rounded value: the 1% and 15% test tolerances allow errors of roughly 100,000 and over a million ULP in f32, where std's libm stays within a few ULP.
- Inputs can be large, negative where the function expects positive, NaN or infinite: sin and cos are only valid on [-pi, pi], the full-range versions are "hopelessly inaccurate" for |x| >> 1000, and special values are not handled.
- You want SIMD: the crate is scalar only.

## How it is fast

Reads the float's bits as an integer to get the exponent and a linear estimate of log2 for free, then refines it with a small rational correction (fast) or none (faster); exp and pow run the same trick in reverse, building the result's bit pattern directly. Trig functions use a low-degree polynomial on [-pi, pi] with a cheap range reduction. Nothing handles special cases, denormals or large arguments.

## What it costs

- Large errors: the faster set is tested only to within 15% of std, the fast set to within 1%.
- Undefined results outside each function's documented range; no NaN or infinity handling.

## Problems with the evidence

- One 2013 laptop, January 2018, no rustc version; std's f32 functions called the platform libm (Apple's, on a MacBook) and have not been re-measured against current libm versions.
- The bench sums results over the inputs 0 to 999, so exp overflows to infinity for most of them and the plain sin and cos benchmarks run on inputs outside their valid [-pi, pi] range; only the full-range sinfull, cosfull and tanfull rows are like-for-like with std.
- Accuracy is checked on 6 to 13 sample points per function (1% relative tolerance for fast, 15% for faster), not exhaustively.
- Only a dependency update and edition bump since 2019.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Running `cargo bench` on MacBook Pro (Late 2013), 2.6 GHz Intel Core i7, gives the following output:
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test log2_fast ... bench: 1,998 ns/iter (+/- 335) //! test log2_faster ... bench: 1,206 ns/iter (+/- 188) //! test log2_std ... bench: 5,087 ns/iter (+/- 1,736)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test ln_fast ... bench: 2,087 ns/iter (+/- 528) //! test ln_faster ... bench: 1,214 ns/iter (+/- 447)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test ln_std ... bench: 5,175 ns/iter (+/- 321)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test pow_fast ... bench: 6,769 ns/iter (+/- 1,460) //! test pow_faster ... bench: 2,365 ns/iter (+/- 293) //! test pow_std ... bench: 13,147 ns/iter (+/- 1,000)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test exp_fast ... bench: 3,774 ns/iter (+/- 235) //! test exp_faster ... bench: 1,400 ns/iter (+/- 260) //! test exp_std ... bench: 2,760 ns/iter (+/- 202)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test tanh_fast ... bench: 5,598 ns/iter (+/- 709) //! test tanh_faster ... bench: 1,921 ns/iter (+/- 445) //! test tanh_std ... bench: 4,056 ns/iter (+/- 306)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test sin_std ... bench: 7,215 ns/iter (+/- 39) //! test sinfull_fast ... bench: 6,483 ns/iter (+/- 405) //! test sinfull_faster ... bench: 3,973 ns/iter (+/- 874)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> test tan_std ... bench: 7,695 ns/iter (+/- 453) //! test tanfull_fast ... bench: 10,299 ns/iter (+/- 1,761) //! test tanfull_faster ... bench: 6,214 ns/iter (+/- 524)
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> Fast approximations with small error.
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> Faster approximations with considerable error.
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/lib.rs)

> const ITERATIONS: u32 = 1000;
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox_tests/benches/tests.rs)

> bench.iter(|| (0..ITERATIONS).fold(0.0, |a, b| a + cb(b as f32)))
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox_tests/benches/tests.rs)

> compare(func, base, values, 0.01);
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox_tests/tests/compare.rs)

> compare(func, base, values, 0.15);
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox_tests/tests/compare.rs)

> The range reduction technique used here will be hopelessly inaccurate for |x| >> 1000.
>
> — [github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d…](https://github.com/loony-bean/fastapprox-rs/blob/6849480c00e941e28d36b6262d89ba234638babe/fastapprox/src/fast/mod.rs)

</details>
