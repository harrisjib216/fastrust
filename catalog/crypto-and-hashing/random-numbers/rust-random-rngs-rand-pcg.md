# rand_pcg (Pcg32, Pcg64, Pcg64Mcg)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Portable PCG generators for rand: about 2x-2.5x faster than the default ChaCha12 StdRng, but slower than rand's own SmallRng.

| | |
|---|---|
| **Beats** | rand's StdRng and rand::rng() (ChaCha12) |
| **Claimed result** | Claimed: fairly fast; Pcg64Mcg (pcg64_fast) faster than the standard pcg64. rand book (u64 output, AMD Ryzen 9 9950X3D): Pcg32 5 GB/s, Pcg64 7 GB/s, Pcg64Mcg 8 GB/s vs ChaCha12Rng 4.1 GB/s. rapidrand's run (Apple M1 Max), one u64 / one u32 / fill 1 KiB: Pcg64 1.64 ns / 1.65 ns / 4.81 GB/s, Pcg32 2.06 ns / 1.02 ns / 3.93 GB/s vs StdRng (ChaCha12) 4.11 ns / 2.26 ns / 2.02 GB/s. 1.2x-2.0x (book), 2.5x per u64 and 2.4x on fill for Pcg64, 2.2x per u32 for Pcg32 (rapidrand) faster than the default (ratios derived from page data) |
| **Workload** | Generating u64 values in a loop (rand book); criterion single draws of u64 and u32 and filling a 1 KiB byte buffer, all generators seeded with seed_from_u64 (rapidrand-bench). |
| **Metric** | throughput (GB/s); time per draw (ns) |
| **Hardware** | AMD Ryzen 9 9950X3D (rand book); Apple M1 Max (rapidrand) |
| **Toolchain** | rapidrand-bench: bench profile with lto = "fat", codegen-units = 1, opt-level 3; rand 0.10, rand_pcg 0.10; rustc not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-11-18 |
| **Platforms** | portable; no_std; Pcg64 and Pcg64Mcg use 128-bit multiplication and are slow on 32-bit CPUs |
| **Install** | cargo add rand_pcg |
| **Links** | [repository](https://github.com/rust-random/rngs) · [documentation](https://docs.rs/rand_pcg) · [benchmark](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md) |

## Verdict

"Fairly fast" holds against rand's default ChaCha12 generator: the rand book rates Pcg64Mcg at 8 GB/s and Pcg64 at 7 GB/s against 4.1 GB/s, and an independent criterion run measured Pcg64 at 1.64 ns per u64 against 4.11 ns for StdRng. It is not the fastest non-cryptographic option: rand's SmallRng (Xoshiro256++) was 1.45x faster per u64 in the same run.

**Why tier B:** One independent criterion run with public bench code, the CPU and the bench profile stated (no rustc version), plus the rand project's own rough figures for the same generators.

## Use it when

- You need a small, seedable, reproducible generator with portable output and jump-ahead (advance) for independent streams, for example in simulations whose results must replay exactly.
- Pcg32 on 32-bit or embedded targets, where it avoids 128-bit multiplication.

## Skip it when

- Output must be unpredictable: PCG is not cryptographically secure; keep StdRng or OsRng.
- Speed is the goal on 64-bit hosts: rand's SmallRng and rand_xoshiro's Xoshiro256PlusPlus drew a u64 in 1.13-1.14 ns against Pcg64's 1.64 ns, and fastrand or rapidrand in 0.51 ns.

## How it is fast

A PCG generator advances a 64- or 128-bit linear (or multiplicative) congruential state with one multiply and add, then permutes it into the output with a xorshift and a data-dependent rotation. That is a handful of register operations per value, against ChaCha12's 12 cipher rounds per 64-byte block; the MCG variant (Pcg64Mcg) drops the add and half the state.

## What it costs

- Not cryptographically secure.
- The 128-bit-state generators rely on 128-bit multiplication, which the crate docs warn performs poorly on 32-bit CPUs.

## Problems with the evidence

- The rand book's GB/s figures are rough single-number ratings with no method or code, and the same page says it does not include performance numbers, only a qualitative rating.
- rapidrand's run was published by the author of a competing generator, on one machine with no rustc version; it does not include Pcg64Mcg.
- PRNG speed inside a real program depends on inlining and register pressure; the book recommends benchmarking in the application.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> use little memory and are fairly fast.
>
> — [github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b0…](https://github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b079bf81/rand_pcg/README.md)

> output function), this RNG is faster, also has a long cycle, and still has
>
> — [github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b0…](https://github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b079bf81/rand_pcg/src/pcg128.rs)

> performance on 32-bit CPUs but is a good choice on 64-bit CPUs for
>
> — [github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b0…](https://github.com/rust-random/rngs/blob/aeaa3f312f915fdf72f0d43af6a84197b079bf81/rand_pcg/src/lib.rs)

> | [`Pcg32`] | PCG XSH RR 64/32 (LCG) | 5 GB/s | 16 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [`Pcg64`] | PCG XSL 128/64 (LCG) | 7 GB/s | 32 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [`Pcg64Mcg`] | PCG XSL 128/64 (MCG) | 8 GB/s | 16 bytes |
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> we do not include performance numbers here but merely a qualitative rating.
>
> — [github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af…](https://github.com/rust-random/book/blob/866e9231b16bca866099a6e43e542844af4e591b/src/guide-rngs.md)

> | [rand_pcg](https://crates.io/crates/rand_pcg) `Pcg32`                      |  2.06 ns | 1.02 ns |    3.93 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand_pcg](https://crates.io/crates/rand_pcg) `Pcg64`                      |  1.64 ns | 1.65 ns |    4.81 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `SmallRng`                           |  1.13 ns | 1.20 ns |    7.05 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> rand_pcg = "0.10"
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
