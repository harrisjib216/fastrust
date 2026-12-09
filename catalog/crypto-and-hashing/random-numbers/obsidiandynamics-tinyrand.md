# tinyrand (no_std PRNGs: Wyrand, SplitMix, Xorshift)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Small no_std PRNG crate whose Wyrand generator the README puts at 14.6 GB/s against 7.5 for fastrand and 2.4 for rand's ChaCha12 thread_rng.

| | |
|---|---|
| **Beats** | rand 0.8's thread_rng (ChaCha12) and fastrand 1.8's Wyrand Rng |
| **Claimed result** | README bandwidth (GB/s): rand ChaCha12 2.4, tinyrand SplitMix 6.5, tinyrand Xorshift 6.7, fastrand Wyrand 7.5, tinyrand Wyrand 14.6; "tinyrand is 2x faster than fastrand and 6x faster than rand". Wyrand vs fastrand is 1.95x and vs rand 6.08x (derived from page data) |
| **Workload** | Generating random u64 values in a tight Criterion loop (next_u64 for tinyrand and rand, u64(0..u64::MAX) for fastrand) |
| **Metric** | throughput (GB/s of random output) |
| **Toolchain** | cargo bench with Criterion 0.3.6 (rustc version not stated) |
| **Measured** | 2022-12 |
| **Last commit** | 2022-12-16 |
| **Platforms** | Any Rust target; no_std without an allocator (tinyrand-std adds clock and thread-local seeding) |
| **Install** | cargo add tinyrand |
| **Links** | [repository](https://github.com/obsidiandynamics/tinyrand) · [documentation](https://docs.rs/tinyrand) · [benchmark](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md) |

## Verdict

The 6x over rand compares a non-cryptographic generator with rand's reseeding ChaCha12 CSPRNG, not with rand's own fast SmallRng. The 2x over fastrand pits two implementations of the same Wyrand algorithm, where the fastrand side was benchmarked through a ranged call (u64(0..u64::MAX)) on fastrand 1.8's Cell-based Rng; fastrand 2.0 removed that interior mutability in 2023, and tinyrand has had no commit since December 2022.

**Why tier C:** First-party; the Criterion benchmark comparing tinyrand, rand and fastrand is in the repository, but the README gives only a GB/s table with no hardware, OS, rustc version or explanation of how bandwidth was derived.

## Use it when

- You need a tiny, dependency-free, no_std generator for simulations, tests or games and do not need cryptographic quality
- You want the Mock RNG it ships for deterministic tests of code that consumes randomness

## Skip it when

- You need unpredictable output (tokens, keys, nonces); use rand's ThreadRng/StdRng or getrandom
- You already depend on fastrand 2.x or rand's SmallRng, which give comparable non-cryptographic speed with active maintenance

## How it is fast

Wyrand is a single 64-bit add, a 128-bit multiply and an xor-fold per output, held in a plain struct called through &mut self; there is no reseeding, no thread-local lookup and no cryptographic block function.

## What it costs

- Non-cryptographic output that is predictable from a few samples
- Default() uses a constant seed; real entropy needs tinyrand-std or a seed you supply

## Problems with the evidence

- The rand baseline is thread_rng, a reseeding ChaCha12 CSPRNG, so the 6x compares different classes of generator; rand's non-cryptographic SmallRng was not measured
- The fastrand benchmark calls rand.u64(0..u64::MAX), a ranged draw with range reduction, while tinyrand's calls next_u64 directly, which flatters tinyrand on the headline row
- fastrand 2.0 (2023) removed interior mutability from Rng, the main structural difference between the two Wyrand implementations; the comparison predates it
- How GB/s was computed from Criterion timings is not documented, and no hardware or rustc version is given
- No commits since December 2022

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `rand`     | ChaCha12  |              2.4 |
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> | `tinyrand` | SplitMix  |              6.5 |
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> | `tinyrand` | Xorshift  |              6.7 |
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> | `fastrand` | Wyrand    |              7.5 |
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> | `tinyrand` | Wyrand    |             14.6 |
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> TL;DR: `tinyrand` is 2x faster than `fastrand` and 6x faster than `rand`.
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/README.md)

> let mut rand = thread_rng();
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/tinyrand/benches/cri_rand.rs)

> c.bench_function("fastrand/next_u64", |b| {         b.iter(|| rand.u64(0..u64::MAX));
>
> — [github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568…](https://github.com/obsidiandynamics/tinyrand/blob/3737b840ed9ec7eee79d84568a64e736f9b55b92/tinyrand/benches/cri_rand.rs)

> - **Breaking:** Remove interior mutability from `Rng`. (#47)
>
> — [github.com/smol-rs/fastrand/blob/c5d4dc152119058416ede96196cb136591…](https://github.com/smol-rs/fastrand/blob/c5d4dc152119058416ede96196cb1365915d1800/CHANGELOG.md)

</details>
