# nanorand (WyRand PRNG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Zlib` · 🟡 stale

> Zero-dependency wyrand RNG: 0.51 ns per u64 vs 4.11 ns for rand's StdRng, but its byte fill is half the speed of rand's SmallRng.

| | |
|---|---|
| **Beats** | rand 0.10's StdRng (ChaCha12, the algorithm behind ThreadRng and rand::rng()) and rand's SmallRng |
| **Claimed result** | One u64: 0.51 ns vs 4.11 ns for StdRng (ChaCha12) and 1.13 ns for SmallRng; one u32: 0.51 ns vs 2.26 ns and 1.20 ns; fill 1 KiB: 3.57 GB/s vs 2.02 GB/s for StdRng and 7.05 GB/s for SmallRng (Apple M1 Max, rand 0.10). nanorand's own README: WyRand at 14 GB/s on an M1 MacBook Air, with no rand comparison. |
| **Workload** | Single-threaded criterion: one u64 draw, one u32 draw, and filling a 1 KiB buffer with fill_bytes. |
| **Metric** | latency; throughput for fill |
| **Hardware** | Apple M1 Max (rapidrand run); M1 MacBook Air (nanorand README) |
| **Measured** | 2026-07 |
| **Last commit** | 2025-06-08 |
| **Platforms** | All Rust targets; no_std without the std and tls features; MSRV 1.56 |
| **Install** | cargo add nanorand |
| **Links** | [repository](https://github.com/Absolucy/nanorand-rs) · [documentation](https://docs.rs/nanorand) · [benchmark](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md) |

## Verdict

An independent criterion run against rand 0.10 on an M1 Max measured nanorand's WyRand at 0.51 ns per u64 against 4.11 ns for StdRng and 1.13 ns for SmallRng. Filling a 1 KiB buffer it reached only 3.57 GB/s: ahead of StdRng's 2.02 GB/s, but half of SmallRng's 7.05 GB/s and a sixth of fastrand's. nanorand itself publishes no numbers against rand.

**Why tier B:** Independent of nanorand (a benchmark by the author of the competing rapidrand crate) with public criterion code and the CPU stated; rustc version not stated.

## Use it when

- Single draws in simulations, games or tests where a non-cryptographic generator is acceptable and you want no dependencies
- You want WyRand, PCG64 and a ChaCha CSPRNG behind one small API

## Skip it when

- Filling byte buffers: 3.57 GB/s against 7.05 GB/s for SmallRng and 21.49 GB/s for fastrand
- Code built on rand's traits and distributions, which nanorand does not implement
- Anything security-relevant with WyRand

## How it is fast

WyRand keeps 8 bytes of state; each draw adds a constant and folds a 64x64-to-128-bit multiply, with no buffering, reseeding or cipher rounds, against the ChaCha12 block function behind StdRng. Byte fills go through a generic loop that produces one 8-byte output per step and copies it, which is why bulk fill lags generators with a dedicated fill path.

## What it costs

- WyRand is not cryptographically secure
- Own Rng trait, not compatible with rand's traits and distributions

## Problems with the evidence

- The only comparison with rand is by the author of rapidrand, a competing wyrand crate
- nanorand's own speed column (M1 MacBook Air) covers only its own generators; its benchmark crate pins rand_chacha 0.3 and rand_core 0.6 (the rand 0.8 era) and publishes no results
- The README's claim that fastrand is a PCG generator much slower than wyrand is out of date: fastrand now uses wyrand and measured the same 0.51 ns per u64
- No commit since June 2025

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-05</summary>

> Single-threaded criterion benchmarks from `rapidrand-bench` on an M1 Max. Comparing one `u64` draw, one `u32` draw, and filling a 1 KiB byte buffer
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [nanorand](https://crates.io/crates/nanorand) `WyRand`                     |  0.51 ns | 0.51 ns |    3.57 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `SmallRng`                           |  1.13 ns | 1.20 ns |    7.05 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `StdRng` (ChaCha12)                  |  4.11 ns | 2.26 ns |    2.02 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [fastrand](https://crates.io/crates/fastrand) `Rng`                        |  0.51 ns | 0.52 ns |   21.49 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> nanorand = "0.8"
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/rapidrand-bench/Cargo.toml)

> rand = { version = "0.10", features = ["std_rng"] }
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/rapidrand-bench/Cargo.toml)

> `nanorand::tls::TlsWyRand` | 64 bits (`u64`) | 🚫 | 14 GB/s |
>
> — [github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb6013…](https://github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb601314f1816c0a/README.md)

> Speed benchmarked on an M1 Macbook Air
>
> — [github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb6013…](https://github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb601314f1816c0a/README.md)

> These are all minimal, zero-dep implementations of the PCG family of RNGs (Pcg32 and Pcg64). While these are decent, they are _much_ slower than wyrand
>
> — [github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb6013…](https://github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb601314f1816c0a/README.md)

> rand_chacha = "0.3"
>
> — [github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb6013…](https://github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb601314f1816c0a/nanorand-bench/Cargo.toml)

> rand_core = "0.6"
>
> — [github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb6013…](https://github.com/Absolucy/nanorand-rs/blob/ef6e74980074b78002b9eb5fbb601314f1816c0a/nanorand-bench/Cargo.toml)

> The currently selected algorithm is ChaCha (12-rounds).
>
> — [docs.rs/rand/latest/rand/rngs/struct.ThreadRng.html](https://docs.rs/rand/latest/rand/rngs/struct.ThreadRng.html)

</details>
