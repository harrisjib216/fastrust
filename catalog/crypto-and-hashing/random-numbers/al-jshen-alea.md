# alea (thread-local wyrand)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Zero-dependency thread-local wyrand generator; faster than rand's thread_rng for 64-bit values, but its lead over fastrand comes from benchmarking fastrand with range draws, and rand_pcg beats it.

| | |
|---|---|
| **Beats** | rand 0.8's thread_rng, plus fastrand 1.x and rand_pcg's Lcg128Xsl64 |
| **Claimed result** | u64: alea 2.0062 ns vs fastrand 5.1602 ns, rand 4.6494 ns, rand_pcg 1.3561 ns; f64: 2.0002 vs 3.6868, 4.7417, 1.4531 ns; u64 in range: 4.5298 vs 5.1845, 9.8593, 5.4817 ns; u32: 1.9777 vs 4.5852, 1.6488, 1.3668 ns; f32: 2.0911 vs 2.6735, 1.8259, 1.4482 ns. alea vs thread_rng about 2.3x on u64; rand_pcg about 1.5x faster than alea (derived from page data). |
| **Workload** | One call per iteration for each type and range (thread-local generator for alea, fastrand and rand; a seeded Lcg128Xsl64 for rand_pcg) |
| **Metric** | ns per value (criterion mean) |
| **Measured** | 2021-07 |
| **Last commit** | 2021-11-27 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add alea |
| **Links** | [repository](https://github.com/al-jshen/alea) · [documentation](https://docs.rs/alea) · [benchmark](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md) |

## Verdict

alea beats rand's thread_rng on 64-bit values (2.0 ns vs 4.6 ns per u64), but that is a non-cryptographic wyrand against a ChaCha12 CSPRNG, and thread_rng is still faster for u32, i32 and f32 (1.65, 1.63 and 1.83 ns vs alea's 1.98, 1.98 and 2.09). Its apparent 2.6x win over fastrand, which uses the same wyrand algorithm, is a benchmark artefact: the 'plain' fastrand calls are fastrand::u64(u64::MIN..u64::MAX), a bounded-range draw, not fastrand::u64(..). And rand_pcg, a seeded non-crypto generator, is faster than alea for every plain type. The crate has been untouched since 2021.

**Why tier C:** Criterion code in the repository, but no hardware, OS or rustc version stated; first-party.

## Use it when

- Quick non-cryptographic randomness through free functions with no dependencies, if fastrand (the same generator, maintained) is not an option

## Skip it when

- Anything security-sensitive (wyrand is predictable)
- You want a maintained crate: use fastrand, or rand with a small non-crypto RNG

## How it is fast

wyrand: one 64-bit add and one 128-bit multiply per value, held in a thread-local Cell with no reseeding, against rand's thread_rng, a ChaCha12 block cipher with periodic reseeding.

## What it costs

- Not cryptographically secure
- Ranges in alea are inclusive while the baselines' are exclusive

## Problems with the evidence

- fastrand's 'plain' rows are range draws over u64::MIN..u64::MAX, which add rejection sampling
- Compared against fastrand 1.x and rand 0.8; both have major releases since
- No hardware or toolchain stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | u64          | 2.0062 ns +/- 13.639 ps | 5.1602 ns +/- 132.48 ps | 4.6494 ns +/- 68.218 ps | 1.3561 ns +/- 7.0908 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> | f64          | 2.0002 ns +/- 21.718 ps | 3.6868 ns +/- 40.030 ps | 4.7417 ns +/- 75.082 ps | 1.4531 ns +/- 73.249 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> | u64 in range | 4.5298 ns +/- 99.716 ps | 5.1845 ns +/- 240.30 ps | 9.8593 ns +/- 41.581 ps | 5.4817 ns +/- 21.622 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> | f32          | 2.0911 ns +/- 87.985 ps | 2.6735 ns +/- 35.334 ps | 1.8259 ns +/- 34.666 ps | 1.4482 ns +/- 29.133 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> | u32          | 1.9777 ns +/- 4.3646 ps | 4.5852 ns +/- 120.84 ps | 1.6488 ns +/- 55.921 ps | 1.3668 ns +/- 10.669 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> | i32          | 1.9826 ns +/- 10.443 ps | 2.6396 ns +/- 7.6008 ps | 1.6326 ns +/- 26.437 ps | 1.3668 ns +/- 7.4342 ps |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> |              | alea                    | fastrand                | rand                    | rand_pcg                |
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/README.md)

> c.bench_function("fastrand u64", |b| { b.iter(|| fastrand::u64(u64::MIN..u64::MAX)) }); c.bench_function("alea u64", |b| b.iter(|| alea::u64()));
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/benchmark_rand.rs)

> let mut rng = rand::thread_rng(); b.iter(|| rng.gen::<u64>());
>
> — [github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb…](https://github.com/al-jshen/alea/blob/9052c7530b7d9dbd3ee2f9baa956fad957eeb7b4/benches/benchmark_rand.rs)

</details>
