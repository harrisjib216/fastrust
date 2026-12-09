# zipf (Zipf-distributed random numbers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Deprecated bounded Zipf sampler (rejection-inversion); its 2018 bench beat a NumPy RandomKit binding, but its author now recommends rand_distr::Zipf.

| | |
|---|---|
| **Beats** | The randomkit crate (bindings to NumPy's fork of RandomKit) in 2018; today the default is rand_distr::Zipf |
| **Claimed result** | cargo +nightly bench: randomkit 339 ns/iter vs zipf 68 ns/iter, with thread_rng alone at 11 ns/iter; the README text says approximately twice as fast. The table itself shows 5.0x (derived from page data). |
| **Workload** | Drawing one bounded Zipf-distributed sample per iteration |
| **Metric** | time per sample (ns/iter) |
| **Toolchain** | cargo +nightly bench (libtest bench harness), 2018 nightly |
| **Measured** | 2018-03 |
| **Last commit** | 2025-02-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add zipf (deprecated; use rand_distr::Zipf) |
| **Links** | [repository](https://github.com/jonhoo/rust-zipf) · [documentation](https://docs.rs/zipf) · [benchmark](https://github.com/jonhoo/rust-zipf/blob/d4531e648cba356037a524f9b73b403f4dc8da34/README.md) |

## Verdict

The author deprecated the crate in February 2025 and points users to rand_distr::Zipf, so it is no longer an alternative to the default. The only numbers are a 2018 nightly bench against a NumPy RandomKit binding, and the README's 'approximately twice as fast' doesn't match its own table (339 vs 68 ns/iter, about 5x).

**Why tier C:** First-party cargo +nightly bench output from 2018 with no hardware or toolchain version.

## Use it when

- Existing code depends on it and you cannot migrate yet

## Skip it when

- New code: use rand_distr::Zipf, as the crate's own README says

## How it is fast

A port of Apache Commons RNG's rejection-inversion sampler (Hörmann and Derflinger), which needs no table and few uniform draws per sample.

## What it costs

- No further fixes or rand version updates

## Problems with the evidence

- Deprecated by its author
- 2018 nightly bench against a C binding; the README text (twice as fast) contradicts its table (about 5x)
- No comparison with rand_distr::Zipf has been published

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-08</summary>

> > [!CAUTION] > This crate is deprecated. Prefer > [`rand_distr::Zipf`](https://docs.rs/rand_distr/latest/rand_distr/struct.Zipf.html).
>
> — [github.com/jonhoo/rust-zipf/blob/d4531e648cba356037a524f9b73b403f4d…](https://github.com/jonhoo/rust-zipf/blob/d4531e648cba356037a524f9b73b403f4dc8da34/README.md)

> Rust implementation of a fast, discrete, bounded, [Zipf-distributed](https://en.wikipedia.org/wiki/Zipf's_law) random number generator. Compared to the implementation provided by [`randomkit`](https://github.com/stygstra/rust-randomkit) (which binds to NumPy's fork of RandomKit), this crate is approximately twice as fast:  ```console $ cargo +nightly bench test tests::bench_randomkit ... bench:   …
>
> — [github.com/jonhoo/rust-zipf/blob/d4531e648cba356037a524f9b73b403f4d…](https://github.com/jonhoo/rust-zipf/blob/d4531e648cba356037a524f9b73b403f4dc8da34/README.md)

</details>
