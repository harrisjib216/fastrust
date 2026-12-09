# Random numbers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** rand's thread_rng and StdRng.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rip_shuffle (in-place sequential and parallel shuffling)**](manpen-rip-shuffle.md) | In-place shuffles; sequential 1.5-4x faster than rand's shuffle on large slices, parallel up to 142x Fisher-Yates on 64 cores in its 2023 paper. | A | ✅ Holds up |
| [**fastrand (wyrand PRNG)**](smol-rs-fastrand.md) | Small wyrand-based RNG: 0.51 ns per u64 against 4.11 ns for rand's StdRng and 1.13 ns for SmallRng on an M1 Max. | B | ✅ Holds up |
| [**rand SmallRng (Xoshiro256++ on 64-bit)**](rust-random-rand-smallrng.md) | rand's non-cryptographic SmallRng: about 2.7x to 3.6x faster than the ChaCha12 generator behind StdRng and rand::rng(). | B | ✅ Holds up |
| [**rand_pcg (Pcg32, Pcg64, Pcg64Mcg)**](rust-random-rngs-rand-pcg.md) | Portable PCG generators for rand: about 2x-2.5x faster than the default ChaCha12 StdRng, but slower than rand's own SmallRng. | B | ✅ Holds up |
| [**rand_xoshiro (Xoshiro256++, Xoshiro256+, SplitMix64)**](rust-random-rngs-rand-xoshiro.md) | The xoshiro/xoroshiro PRNG family for rand: about 2.7x-3.6x faster than the default ChaCha12 StdRng, with portable, reproducible output (the same Xoshiro256++ backs rand's SmallRng). | B | ✅ Holds up |
| [**dandelion-random (non-cryptographic RNG, against rand SmallRng and thread_rng)**](apribadi-dandelion.md) | 128-bit-state RNG that beats rand's SmallRng by 1.1-2.1x per number on an Apple M5, with its own range and shuffle code. | C | ✅ Holds up |
| [**sqlite-fastrand (SQLite random-number extension)**](asg017-sqlite-fastrand.md) | SQLite extension with fastrand-backed random functions, about 2.6x faster than SQLite's random() and 1.6x faster than randomblob(). | C | ✅ Holds up |
| [**urandom (rand alternative)**](casualx-urandom.md) | Single-crate rand alternative; against rand 0.10.2 it is tied on raw u64 and bytes and 1.06x to 1.31x faster on xoshiro u32/f64 and uniform integer sampling. | C | ✅ Holds up |
| [**nanorand (WyRand PRNG)**](absolucy-nanorand-rs.md) | Zero-dependency wyrand RNG: 0.51 ns per u64 vs 4.11 ns for rand's StdRng, but its byte fill is half the speed of rand's SmallRng. | B | 🟡 Holds up in part |
| [**turborand (wyrand PRNG)**](bluefinger-turborand.md) | wyrand PRNG with its own trait API: 3.3x faster than rand's StdRng per u64 and 10x on byte fills, but no faster than SmallRng per u64 on an M1 Max. | B | 🟡 Holds up in part |
| [**alea (thread-local wyrand)**](al-jshen-alea.md) | Zero-dependency thread-local wyrand generator; faster than rand's thread_rng for 64-bit values, but its lead over fastrand comes from benchmarking fastrand with range draws, and rand_pcg beats it. | C | 🟡 Holds up in part |
| [**biski64**](danielcota-biski64.md) | Small non-cryptographic PRNG with rand_core traits; about 1.5x faster per call than xoshiro256++ (rand's SmallRng), level with wyrand in C. | C | 🟡 Holds up in part |
| [**fast-uuid-v7 (UUID v7 generation)**](marcomq-fast-uuid-v7.md) | UUID v7 from a thread-local SmallRng: 180x faster than uuid's default OS-RNG now_v7, 8x with uuid's fast-rng, and without its ordering guarantee. | C | 🟡 Holds up in part |
| [**frand (non-cryptographic PRNG)**](engusmaze-frand.md) | Tiny non-cryptographic PRNG (a 64-bit counter plus a multiply-xorshift mix); its 6x-7x claim is against ThreadRng, while vs SmallRng it is 1.5x-3.4x faster. | C | 🟡 Holds up in part |
| [**polya-gamma (Polya-Gamma random variate sampler)**](danlyng-polya-gamma.md) | A Rust Polya-Gamma sampler that beats R's BayesLogit in all 16 measured settings, from 1.13x at b = 1 to 69x at b = 5, with an optional Rayon path for bulk draws. | C | 🟡 Holds up in part |
| [**tinyrand (no_std PRNGs: Wyrand, SplitMix, Xorshift)**](obsidiandynamics-tinyrand.md) | Small no_std PRNG crate whose Wyrand generator the README puts at 14.6 GB/s against 7.5 for fastrand and 2.4 for rand's ChaCha12 thread_rng. | C | 🟡 Holds up in part |
| [**zipf-fixed (precomputed Zipf sampling, against rand_distr::Zipf)**](crates-io-crates-zipf-fixed.md) | Table-based Zipf sampler about 5.9x faster per sample than rand_distr::Zipf for small N, not the 10x its README states. | C | 🟡 Holds up in part |
| [**hyperid (counter-based id generator)**](allevo-hyperid-rs.md) | Port of the JavaScript hyperid: a random UUID base plus a u8 counter; its 180x win over Uuid::new_v4 comes from calling the RNG once per 256 ids. | C | ❌ Doesn't hold up |
| [**zipf (Zipf-distributed random numbers)**](jonhoo-rust-zipf.md) | Deprecated bounded Zipf sampler (rejection-inversion); its 2018 bench beat a NumPy RandomKit binding, but its author now recommends rand_distr::Zipf. | C | ❌ Doesn't hold up |
