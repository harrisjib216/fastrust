# polynomial-simd (portable-SIMD polynomial evaluation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Nightly std::simd polynomial evaluator whose "~2x faster than a simple loop" comes from a single timing that the optimizer can reduce to one call.

| | |
|---|---|
| **Beats** | A scalar fold over the coefficients (Iterator::fold), left to LLVM |
| **Claimed result** | "SIMD is ~2x faster than a simple loop": at 135 ns vs at_simd 65 ns for 1000000 iterations each |
| **Workload** | Evaluating a 20-coefficient f32 polynomial at x = 2, timed around a loop of 1000000 calls |
| **Metric** | elapsed time of the timing loop |
| **Toolchain** | nightly Rust (portable_simd feature), cargo run --release |
| **Measured** | 2023-05 |
| **Last commit** | 2023-05-08 |
| **Platforms** | Nightly Rust only (std::simd) |
| **Install** | cargo add polynomial-simd (nightly) |
| **Links** | [repository](https://github.com/TiagoCavalcante/polynomial-simd) · [documentation](https://docs.rs/polynomial-simd) · [benchmark](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/README.md) |

## Verdict

The "~2x faster" rests on one printed run: 135 ns for the scalar loop and 65 ns for the SIMD one. Each timed loop calls a side-effect-free at(x) 1,000,000 times and discards the result without black_box, so the optimizer can delete the loop; 135 ns for a million 20-term evaluations would be about 0.1 ps each (derived from page data), so the numbers time roughly one call plus clock overhead, not throughput.

**Why tier D:** A single unrepeated run printed in the README, with no hardware, toolchain or statistics, from a timing loop that does not prevent dead-code elimination.

## Use it when

- As an example of std::simd usage, not as a measured speedup

## Skip it when

- You need a fast polynomial: Horner's method with mul_add is the usual baseline and was not compared

## How it is fast

Coefficients are packed into f32x16 vectors and multiplied by a vector of powers of x, then reduced with a horizontal sum.

## What it costs

- Requires nightly Rust
- Pads coefficients to a multiple of 16

## Problems with the evidence

- No black_box around the timed calls; results are discarded
- One run, no repetitions or statistics
- The scalar baseline is a fold that also carries a running power of x, not Horner's method

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> SIMD is ~2x faster than a simple loop:
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/README.md)

> at: -3378745 (135 ns)
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/README.md)

> at_simd: -3378745 (65 ns)
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/README.md)

> for _ in 0..1000000 {     polynomial.at(x);   }
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/src/main.rs)

> println!("at: {} ({} ns)", value, duration.as_nanos());
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/src/main.rs)

> .fold((0.0, 1.0), |(r, xs), e| (r + e * xs, xs * x))
>
> — [github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab…](https://github.com/TiagoCavalcante/polynomial-simd/blob/b54c329808ff764baab30edc492ce6e579c6f679/src/polynomial.rs)

</details>
