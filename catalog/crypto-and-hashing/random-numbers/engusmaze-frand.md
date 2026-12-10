# frand (non-cryptographic PRNG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> Tiny non-cryptographic PRNG (a 64-bit counter plus a multiply-xorshift mix); its 6x-7x claim is against ThreadRng, while vs SmallRng it is 1.5x-3.4x faster.

| | |
|---|---|
| **Beats** | rand 0.8's ThreadRng (ChaCha12, reseeding), with rand's SmallRng and fastrand 2 as the like-for-like non-cryptographic generators |
| **Claimed result** | README, throughput relative to rand::ThreadRng (1.00x): u64, SmallRng 3.74x, fastrand 5.80x, frand 6.09x; f64, 3.79x, 2.34x, 5.57x; u128, 2.15x, 6.79x, 7.24x. frand vs SmallRng is 1.63x, 1.47x and 3.37x, and vs fastrand 1.05x, 2.38x and 1.07x (derived from page data) |
| **Workload** | Generating u64, f64 and u128 values in a tight loop of 100,000 calls per iteration with black_box, one generator per benchmark |
| **Metric** | throughput (relative) |
| **Toolchain** | Rust nightly (#![feature(test)] benchmarks); version not stated |
| **Measured** | 2023-08 |
| **Last commit** | 2024-09-21 |
| **Platforms** | Any Rust target; no_std supported (Rand::new needs std) |
| **Install** | cargo add frand |
| **Links** | [repository](https://github.com/engusmaze/frand) · [documentation](https://docs.rs/frand) · [benchmark](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md) |

## Verdict

The headline 5.6x-7.2x is against ThreadRng, a cryptographically secure generator that does far more work per number, and the repository has no ThreadRng benchmark behind that column. Against rand's SmallRng frand is 1.5x-3.4x faster and against fastrand 1.05x-2.4x, from relative numbers only, with no absolute timings, hardware or date beyond the 2023 commit.

**Why tier C:** First-party; nightly #[bench] benchmarks for frand, SmallRng and fastrand are in the repository, but the README gives only relative throughput, no hardware or toolchain version, and the ThreadRng baseline has no benchmark in the repository.

## Use it when

- Simulations, games, shuffles and procedural content where statistical quality matters more than unpredictability and generation is a hot loop
- You need a no_std generator with a one-u64 state

## Skip it when

- Anything security-relevant (tokens, keys, nonces): it is not a CSPRNG, unlike ThreadRng
- You need a generator vetted by published statistical test suites: the README cites only the author's avalanche-based constant search
- You already use fastrand, which was within 5% to 7% on u64 and u128

## How it is fast

The state is a single u64 that is advanced by adding a constant (a Weyl sequence) and then mixed with one multiply and an xor-shift, so each u64 costs an add, a multiply and a shift with no state array or reseeding. u128 comes from two mixes of the same step, and floats from the integer output.

## What it costs

- A 2^64-period counter-based generator with a short mix: fast, but weaker than xoshiro or PCG-family generators on paper
- A small single-author crate with no commits since 2024

## Problems with the evidence

- The ThreadRng column has no benchmark in the repository (benches cover frand, SmallRng and fastrand only), so the 1.00x reference cannot be reproduced from it
- ThreadRng is a reseeding ChaCha12 CSPRNG, so the headline ratios compare different classes of generator
- Relative numbers only, from the 2023-08 commit, with rand 0.8 and fastrand 2.0; rand 0.9 changed SmallRng and ThreadRng
- Rand::new seeds by transmuting std::time::Instant into two u64s, which relies on Instant's private layout
- Martin Othamar, author of the simd_rand crate (which ships its own vectorized port of frand's generator), benchmarked frand 0.10 with criterion on an AMD Ryzen 9 9950X3D (README as of March 2026): filling eight u64 values per iteration took 3.18 ns with frand against 33.10 ns with rand_xoshiro's scalar Xoshiro256Plus, about 10x (derived from page data), a gap he attributes to frand's simple round letting the compiler autovectorize the loop; SmallRng, fastrand and ThreadRng were not in that run.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> | rand::ThreadRng | rand::SmallRng | fastrand::Rng | frand::Rand |
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md)

> ### u64  | rand::ThreadRng | rand::SmallRng | fastrand::Rng | frand::Rand | | :-------------: | :------------: | :-----------: | :---------: | |      1.00x      |     3.74x      |     5.80x     |    6.09x    |
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md)

> ### f64  | rand::ThreadRng | rand::SmallRng | fastrand::Rng | frand::Rand | | :-------------: | :------------: | :-----------: | :---------: | |      1.00x      |     3.79x      |     2.34x     |    5.57x    |
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md)

> ### u128  | rand::ThreadRng | rand::SmallRng | fastrand::Rng | frand::Rand | | :-------------: | :------------: | :-----------: | :---------: | |      1.00x      |     2.15x      |     6.79x     |    7.24x    |
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md)

> It also produces high-quality random numbers using a fast **non-cryptographic** hashing algorithm.
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/README.md)

> const ITERATIONS: usize = 100_000;
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/src/bench_util.rs)

> rand: SmallRng::from_entropy(),
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/benches/rand_small_rng.rs)

> let mut value = rng.seed.wrapping_add(12964901029718341801);         rng.seed = value;         value = value.wrapping_mul(149988720821803190 ^ value);         value ^ value >> 32
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/src/gen/int.rs)

> rand = { version = "0.8", features = ["small_rng"] }
>
> — [github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9…](https://github.com/engusmaze/frand/blob/7afaef596090aa899bc4831641322554dc9ab567/Cargo.toml)

> Benchmark results below is from desktop with an AMD Ryzen 9 9950X3D 16-Core CPU.
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/README.md)

> Top/rand/Xoshiro256+                         time:   [33.102 ns 33.103 ns 33.105 ns]
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/README.md)

> Top/frand                         time:   [3.1798 ns 3.1800 ns 3.1802 ns]
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/README.md)

> This simplicity allows the compiler to autovectorize, which it wont do for Xoshiro256+.
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/README.md)

> $m!(bench_scalar_rngcore, "rand/Xoshiro256+", |seed| {             rand_xoshiro::Xoshiro256Plus::seed_from_u64(seed)         });         $m!(bench_scalar_frand, "frand", frand::Rand::with_seed);
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/benches/top/mod.rs)

> frand = "0.10"
>
> — [github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc86496…](https://github.com/martinothamar/simd-rand/blob/0cd2419a98af22cacfa7fc864968fe4e4f61c9d2/Cargo.toml)

</details>
