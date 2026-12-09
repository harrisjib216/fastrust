# rand_xoshiro (Xoshiro256++, Xoshiro256+, SplitMix64)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> The xoshiro/xoroshiro PRNG family for rand: about 2.7x-3.6x faster than the default ChaCha12 StdRng, with portable, reproducible output (the same Xoshiro256++ backs rand's SmallRng).

| | |
|---|---|
| **Beats** | rand's StdRng and rand::rng() (ChaCha12) |
| **Claimed result** | Claimed: high performance and a small state; Xoshiro256Plus about 15% faster than Xoshiro256StarStar. rand book (u64 output, AMD Ryzen 9 9950X3D): Xoshiro256PlusPlus 11 GB/s, Xoshiro256Plus 13 GB/s, SplitMix64 13 GB/s vs ChaCha12Rng 4.1 GB/s. rapidrand's run (Apple M1 Max), one u64 / one u32 / fill 1 KiB: Xoshiro256PlusPlus 1.14 ns / 1.19 ns / 7.04 GB/s, Xoshiro256StarStar 1.30 ns / 1.37 ns / 5.84 GB/s vs StdRng (ChaCha12) 4.11 ns / 2.26 ns / 2.02 GB/s. 2.7x-3.2x (book) and 3.6x per u64, 3.5x on fill (rapidrand) faster than the default; Xoshiro256PlusPlus 14% faster than Xoshiro256StarStar per u64 (ratios derived from page data) |
| **Workload** | Generating u64 values in a loop (rand book); criterion single draws of u64 and u32 and filling a 1 KiB byte buffer, all generators seeded with seed_from_u64 (rapidrand-bench). |
| **Metric** | throughput (GB/s); time per draw (ns) |
| **Hardware** | AMD Ryzen 9 9950X3D (rand book); Apple M1 Max (rapidrand) |
| **Toolchain** | rapidrand-bench: bench profile with lto = "fat", codegen-units = 1, opt-level 3; rand 0.10, rand_xoshiro 0.8; rustc not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-11-18 |
| **Platforms** | portable; no_std |
| **Install** | cargo add rand_xoshiro |
| **Links** | [repository](https://github.com/rust-random/rngs) · [documentation](https://docs.rs/rand_xoshiro) · [benchmark](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md) |

## Verdict

The crate's "high performance" holds against rand's default ChaCha12 generator: the rand book lists 11-13 GB/s against 4.1 GB/s, and an independent criterion run measured Xoshiro256PlusPlus at 1.14 ns per u64 against 4.11 ns for StdRng. Xoshiro256PlusPlus is the same algorithm rand's own SmallRng already uses on 64-bit targets, and wyrand-style generators are about 2x faster again.

**Why tier B:** One independent criterion run with public bench code, the CPU and the bench profile stated (no rustc version), plus the rand project's own rough figures for the same generators.

## Use it when

- Simulations, games, tests and randomized algorithms that need a fast, statistically good generator and no unpredictability.
- You need reproducible output across platforms and rand versions with a seed: unlike SmallRng, rand_xoshiro's types are portable and documented, with jump-ahead for parallel streams.

## Skip it when

- Output must be unpredictable (tokens, keys, shuffles an adversary can exploit): the generators are not cryptographically secure; keep StdRng or OsRng.
- You just want a fast non-portable generator: rand's SmallRng is the same Xoshiro256++ (1.13 ns vs 1.14 ns in the same run) with no extra dependency.
- Raw speed matters most: fastrand, rapidrand and nanorand's WyRand drew a u64 in 0.51 ns in the same run, about 2.2x faster.

## How it is fast

Each xoshiro generator keeps 128 or 256 bits of state and produces an output with a few shifts, rotates, XORs and an add (or multiply for the ** scramblers), all in registers, with no buffering. ChaCha12 instead runs 12 rounds of a cipher block function to produce 64 bytes at a time, which is far more arithmetic per output even with SIMD.

## What it costs

- Not cryptographically secure: the state can be recovered from a few outputs.
- The + variants (Xoshiro256Plus, Xoroshiro128Plus) have low linear complexity in the lowest bits and are meant for floats.
- SplitMix64 and the 128-bit-state variants trade statistical quality or parallel stream count for speed and size.

## Problems with the evidence

- The rand book's GB/s figures are rough single-number ratings with no method or code, and the same page says it does not include performance numbers, only a qualitative rating.
- rapidrand's run was published by the author of a competing generator; one machine, no rustc version.
- The "15% faster" claim is for Xoshiro256Plus over Xoshiro256StarStar, which no published run measures directly; the 14% figure is Xoshiro256PlusPlus over Xoshiro256StarStar.
- PRNG speed inside a real program depends on inlining and register pressure; the book recommends benchmarking in the application.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> performance and a small state and supersede the previous xorshift-based
>
> — [github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b0…](https://github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b079bf81/rand_xoshiro/src/lib.rs)

> numbers. About 15% faster than `Xoshiro256StarStar`, but has a [low linear
>
> — [github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b0…](https://github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b079bf81/rand_xoshiro/src/lib.rs)

> | [`Xoshiro256PlusPlus`] | Xoshiro256++ | 11 GB/s | 32 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [`Xoshiro256Plus`] | Xoshiro256+ | 13 GB/s | 32 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [`SplitMix64`] | splitmix64 | 13 GB/s | 8 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> we do not include performance numbers here but merely a qualitative rating.
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [rand_xoshiro](https://crates.io/crates/rand_xoshiro) `Xoshiro256PlusPlus` |  1.14 ns | 1.19 ns |    7.04 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand_xoshiro](https://crates.io/crates/rand_xoshiro) `Xoshiro256StarStar` |  1.30 ns | 1.37 ns |    5.84 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `SmallRng`                           |  1.13 ns | 1.20 ns |    7.05 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [fastrand](https://crates.io/crates/fastrand) `Rng`                        |  0.51 ns | 0.52 ns |   21.49 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> rand_xoshiro = "0.8"
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/rapidrand-bench/Cargo.toml)

> | [`ChaCha12Rng`] | ChaCha12 | 4.1 GB/s |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> Here, performance is measured roughly for `u64` outputs on an AMD Ryzen 9 9950X3D
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> Single-threaded criterion benchmarks from `rapidrand-bench` on an M1 Max.
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `StdRng` (ChaCha12)                  |  4.11 ns | 2.26 ns |    2.02 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> [profile.bench] codegen-units = 1 lto = "fat"
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/Cargo.toml)

</details>
