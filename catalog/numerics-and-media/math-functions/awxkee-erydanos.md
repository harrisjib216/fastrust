# erydanos (scalar and SIMD math routines)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 OR BSD-3-Clause` · 🟢 active

> Scalar, NEON, SSE and AVX math routines (sin, pow, asin and others) whose published speedups over libm come from a broken benchmark.

| | |
|---|---|
| **Beats** | The libm crate 0.2.8 (Rust port of musl libm), single-precision sinf, cbrtf, powf, asinf and atanf |
| **Claimed result** | Criterion, 7 calls per iteration: sine 17.884 ns vs 28.595 ns (libm); tan 27.607 ns vs 29.165 ns ('Tan libm' calls sinf); pow 67.465 ns vs 172.71 ns; asin 23.953 ns vs 350.39 ns; atan 21.115 ns vs 20.309 ns; cbrt has no libm figure (the libm line repeats Erydanos's 23.452 ns). |
| **Workload** | Criterion: per iteration draw one random f32 and call the function seven times on it, for erydanos and for the libm crate, discarding the results. |
| **Metric** | time per iteration (7 calls) |
| **Toolchain** | criterion 0.3, libm 0.2.8; rustc not stated |
| **Measured** | 2024-07 |
| **Last commit** | 2026-04-04 |
| **Platforms** | Scalar on all targets; NEON on aarch64, SSE4.1 and AVX2 on x86 |
| **Install** | cargo add erydanos |
| **Links** | [repository](https://github.com/awxkee/erydanos) · [documentation](https://docs.rs/erydanos) · [benchmark](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md) |

## Verdict

The README's table against libm (sine 17.884 ns vs 28.595 ns, pow 67.465 vs 172.71 ns, asin 23.953 vs 350.39 ns) comes from a harness that cannot support it: neither side's results are used or passed through black_box, each iteration calls the same function seven times on the same input, a thread_rng draw is inside the timed loop, the 'Tan libm' benchmark actually calls libm::sinf, and the 'Cbrt libm' line is a copy of the Erydanos line. The README itself describes performance as comparable to libm, sometimes faster and sometimes slower.

**Why tier D:** First-party Criterion output pasted without hardware, OS or compiler, from a harness whose results are unusable as a comparison.

## Skip it when

- You need accurate results: the routines target ULP under 1.5, which the README says may be too high for some applications
- You are choosing on speed: measure against std or libm yourself, because the published comparison is not valid

## How it is fast

Polynomial approximations with ULP error up to about 1.5, cheaper than libm's correctly rounded or near-correctly rounded algorithms, with explicit SIMD variants that evaluate four or eight lanes at once and runtime selection of an SSE4.1 or NEON path for the scalar entry points.

## What it costs

- Lower accuracy than libm (up to about 1.5 ULP)
- A partial set of functions: the README lists fmod as unimplemented

## Problems with the evidence

- Results are discarded without black_box, so the optimizer is free to fold the seven identical calls or remove pure calls altogether, differently for each library
- The 'Tan libm' benchmark calls libm::sinf, so the tan row compares tan with sine
- The 'Cbrt libm' result is missing; the README prints the Erydanos line twice
- The baseline is the pure-Rust libm crate, not std's f32 methods that call the platform libm
- No hardware, OS or compiler is stated, and the table dates from July 2024

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> All methods reasonable fast for general purpose use. Performance comparable to libm, sometimes faster, sometimes slower, but may be worse than CPU integrated solutions.
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Sine Erydanos time:   [17.785 ns 17.884 ns 18.095 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Sine libm time:   [27.928 ns 28.595 ns 29.398 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Tan Erydanos time:   [27.593 ns 27.607 ns 27.621 ns]\ Tan libm time:   [28.854 ns 29.165 ns 29.467 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Cbrt Erydanos time:   [23.260 ns 23.452 ns 23.650 ns]\ Cbrt Erydanos time:   [23.260 ns 23.452 ns 23.650 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Pow Erydanos time:   [66.930 ns 67.465 ns 68.025 ns]\ Pow libm time:   [170.74 ns 172.71 ns 174.67 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Asin Erydanos time:   [23.730 ns 23.953 ns 24.156 ns]\ Asin libm time:   [349.02 ns 350.39 ns 352.24 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Atan Erydanos time:   [20.882 ns 21.115 ns 21.347 ns]\ Atan libm time:   [20.128 ns 20.309 ns 20.494 ns]
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> Almost all routines have *ULP* under 1.5 that is absolutely enough for media processing application (for some media application it can be too high).
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/README.md)

> c.bench_function("Tan libm", |b| {         b.iter(|| {             let tan_value: f32 = rng.gen_range(0f32..1.0f32);             libm::sinf(tan_value);
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/app/benches/general/main.rs)

> let sine_value: f32 = rng.gen_range(0f32..1.0f32);             _ = sine_value.esin();             _ = sine_value.esin();
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/app/benches/general/main.rs)

> libm = "0.2.8"
>
> — [github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1c…](https://github.com/awxkee/erydanos/blob/c42f2eeb4dd4f25c544bc2de321161dae1cb93f6/app/Cargo.toml)

</details>
