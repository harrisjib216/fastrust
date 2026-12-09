# black_scholes_pricer (SIMD Black-Scholes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (wide crate for SIMD)` · `MIT (Cargo.toml and crates.io); the README says AGPL-3.0-or-later` · 🔴 abandoned

> Black-Scholes pricer with an 8-wide f32 SIMD path that priced 10 million options about 7.5x faster than its own scalar code built with the same CPU features.

| | |
|---|---|
| **Beats** | The crate's own scalar f32 Black-Scholes call pricer (bs_single::call) built in release mode with default target features |
| **Claimed result** | 10,000,000 calls to call() on an i5 6th gen laptop: scalar release ~1900ms; scalar with +avx,+fma ~750ms; SIMD with wide math functions ~100ms. The README rounds this to 18x (19x from page data); against the scalar code with the same target features it is 7.5x (derived from page data) |
| **Workload** | Price 10 million European call options with the Black-Scholes formula (f32) |
| **Metric** | Total time (rounded wall-clock) |
| **Hardware** | Intel Core i5 6th generation laptop (model not stated) |
| **Toolchain** | release build; RUSTFLAGS target features +avx,+fma for the fast variants (rustc version not stated) |
| **Measured** | 2020-09 |
| **Last commit** | 2021-10-23 |
| **Platforms** | Any target supported by the wide crate; the measured gains need AVX and FMA |
| **Install** | cargo add black_scholes_pricer |
| **Links** | [repository](https://github.com/ronniec95/black_scholes) · [documentation](https://docs.rs/black_scholes_pricer) · [benchmark](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md) |

## Verdict

The README's 18x compares the 8-lane SIMD path with AVX and FMA enabled (~100ms for 10 million calls) against the scalar code built without those target features (~1900ms). Enabling +avx,+fma alone took the scalar code to ~750ms, so the SIMD rewrite itself is worth about 7.5x (derived from page data). These are rounded single runs on an unnamed 6th-gen i5 laptop, the crate has not been released since September 2020, and the README's AGPL notice contradicts the MIT license in Cargo.toml.

**Why tier C:** First-party, approximate timings from a "thought experiment" with no benchmark harness in the repository and only "i5 6th gen laptop" as hardware.

## Use it when

- You price large batches of vanilla European options and f32 precision is acceptable

## Skip it when

- You need f64 accuracy or a maintained library
- You price a handful of options at a time

## How it is fast

Options are priced eight at a time in f32x8 vectors using the wide crate's vectorised exp/ln/erf, so the transcendental functions that dominate Black-Scholes run in AVX lanes instead of one call at a time; FMA shortens the polynomial approximations.

## What it costs

- Single precision only
- Needs RUSTFLAGS target features for the full gain

## Problems with the evidence

- Part of the 18x (about 2.5x) comes from enabling AVX and FMA, not from the SIMD rewrite
- Rounded numbers from one laptop; no benchmark code in the repository
- Scalar and SIMD paths are both f32 with a polynomial erf approximation
- License mismatch: README says AGPL-3.0-or-later, Cargo.toml and crates.io say MIT

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> As a thought experiment I used this to see what performance I could eeek out of a i5 6th gen laptop compared to the the naive calculation
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> For 10,000,000 calls to `bs_single::call()`
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> * Release: ~1900ms
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> with `RUST_FLAGS=-C -target_feature=+avx,+fma` * Release: ~750ms
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> with `RUST_FLAGS=-C -target_feature=+avx,+fma`, with Wide math functions * Release: ~100ms
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> So around 18x speed up when written with careful CPU consideration
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> GNU AGPL-3.0-or-later
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/README.md)

> license = "MIT"
>
> — [github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d…](https://github.com/ronniec95/black_scholes/blob/fde69876aa4f5a8db90f364390d89749e76a9917/Cargo.toml)

</details>
