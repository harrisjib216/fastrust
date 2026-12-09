# zipf-fixed (precomputed Zipf sampling, against rand_distr::Zipf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Table-based Zipf sampler about 5.9x faster per sample than rand_distr::Zipf for small N, not the 10x its README states.

| | |
|---|---|
| **Beats** | rand_distr 0.5's Zipf distribution with the same n = 100 and exponent 1.2 |
| **Claimed result** | bench_fixed 26.20 ns/iter, bench_fast 27.07 ns/iter vs bench_theirs (rand_distr::Zipf) 153.59 ns/iter; bench_rand (one f64) 9.43 ns/iter; README 'about 10x faster' |
| **Workload** | Drawing one Zipf sample (n = 100, s = 1.2) per iteration with rand::rng() |
| **Metric** | time per sample (ns/iter, libtest bench) |
| **Toolchain** | nightly (libtest bench) |
| **Measured** | 2025-02 |
| **Last commit** | 2025-02-07 |
| **Platforms** | Any Rust target |
| **Install** | cargo add zipf-fixed |
| **Links** | [documentation](https://docs.rs/zipf-fixed) · [benchmark](https://docs.rs/crate/zipf-fixed/0.2.1/source/README.md) |

## Verdict

The README says 'about 10x faster than rand_distr::Zipf', but its own nightly bench shows 26.20 ns per sample against 153.59 ns, about 5.9x (derived from page data). About 9.43 ns of each sample is drawing the uniform random float itself. The faster sampling comes from precomputing a table of N entries for small fixed N (the bench uses 100), which rand_distr::Zipf does not need; set-up cost is not measured, and ZipfFixed returns usize indices rather than rand_distr's floats.

**Why tier C:** First-party cargo +nightly bench output with the bench source published in the crate; no hardware or toolchain stated and no repository.

## Use it when

- Hot loops drawing many Zipf samples over a small, fixed support (e.g. benchmark key generators)

## Skip it when

- Large N, where the N x 8-byte table is costly
- You create many distributions and the set-up cost matters

## How it is fast

ZipfFixed precomputes the cumulative distribution for all N values (N x 8 bytes) at construction and samples with one uniform draw and a binary search; ZipfFast implements Hörmann's rejection-inversion method with its constants precomputed, without a table.

## What it costs

- Memory proportional to N and a slower constructor

## Problems with the evidence

- Measured ratio is about 5.9x, not 10x
- No hardware stated; no public repository

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> It is about 10x faster than rand\_distr::Zipf to compute the next number.
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/README.md](https://docs.rs/crate/zipf-fixed/0.2.1/source/README.md)

> test bench_fast   ... bench:          27.07 ns/iter (+/- 4.55)     test bench_fixed  ... bench:          26.20 ns/iter (+/- 0.34)     test bench_rand   ... bench:           9.43 ns/iter (+/- 0.12)     test bench_theirs ... bench:         153.59 ns/iter (+/- 8.91)
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/README.md](https://docs.rs/crate/zipf-fixed/0.2.1/source/README.md)

> Each possible value requires 64 bits of storage, so for N possible values, the storage requirement is N*8 bytes.
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/README.md](https://docs.rs/crate/zipf-fixed/0.2.1/source/README.md)

> let d = ZipfFixed::<100>::new(1.2);
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/benches/zipf_bench.rs](https://docs.rs/crate/zipf-fixed/0.2.1/source/benches/zipf_bench.rs)

> let d = Theirs::new(100., 1.2).unwrap();
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/benches/zipf_bench.rs](https://docs.rs/crate/zipf-fixed/0.2.1/source/benches/zipf_bench.rs)

> [dependencies.rand_distr] version = "0.5.0"
>
> — [docs.rs/crate/zipf-fixed/0.2.1/source/Cargo.toml](https://docs.rs/crate/zipf-fixed/0.2.1/source/Cargo.toml)

</details>
