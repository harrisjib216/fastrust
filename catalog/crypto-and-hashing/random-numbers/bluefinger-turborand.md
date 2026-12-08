# turborand (wyrand PRNG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> wyrand PRNG with its own trait API: 3.3x faster than rand's StdRng per u64 and 10x on byte fills, but no faster than SmallRng per u64 on an M1 Max.

| | |
|---|---|
| **Beats** | rand's StdRng (ChaCha12, the algorithm behind ThreadRng) and SmallRng (Xoshiro256++ on 64-bit); the README compares against SmallRng and rand_pcg's Pcg64Mcg |
| **Claimed result** | README (Ryzen 1700, Windows 10): around 820-830ps per u64 vs around 1.16ns for SmallRng and 1.35ns for Pcg64Mcg, and 2048-byte fill_bytes in around 170-180ns vs 260-268ns for SmallRng and 305-312ns for Pcg64Mcg. Third-party M1 Max run: one u64 1.25 ns vs 4.11 ns for StdRng (ChaCha12) and 1.13 ns for SmallRng, one u32 0.51 ns vs 2.26 ns and 1.20 ns, fill 1 KiB 21.56 GB/s vs 2.02 GB/s and 7.05 GB/s. |
| **Workload** | Single-threaded criterion: one unbounded u64 draw, one u32 draw, and filling a 1 KiB buffer (rapidrand-bench); 2048-byte fill_bytes and unbounded u64 generation (turborand's own benches). |
| **Metric** | latency |
| **Hardware** | Apple M1 Max; AMD Ryzen 1700 at 3.7 GHz with 32 GB RAM for the README |
| **OS** | Windows 10 x64 for the README run; not stated for the M1 Max run |
| **Measured** | 2026-07 |
| **Last commit** | 2024-03-22 |
| **Platforms** | All targets; no_std; AtomicRng, a ChaCha8-based ChaChaRng and rand_core compatibility wrappers behind features |
| **Install** | cargo add turborand |
| **Links** | [repository](https://github.com/Bluefinger/turborand) · [documentation](https://docs.rs/turborand) · [benchmark](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md) |

## Verdict

Against StdRng the lead holds in a third-party M1 Max run: 1.25 ns against 4.11 ns per u64 and 21.56 GB/s against 2.02 GB/s for 1 KiB fills. The README's u64 lead over SmallRng (820-830 ps against 1.16 ns on a Ryzen 1700) did not reproduce there: turborand's Rng took 1.25 ns per u64 against 1.13 ns for SmallRng and 0.51 ns for fastrand, which runs the same algorithm. It stayed ahead of SmallRng on u32 draws and byte fills.

**Why tier B:** The M1 Max numbers are from rapidrand's public criterion suite, independent of turborand and rand, with the CPU stated but not the rustc version. The README's own numbers are first-party, from a Ryzen 1700 on Windows 10, also without the rustc version.

## Use it when

- Simulations, games, tests, shuffling and sampling where predictability does not matter
- Filling byte buffers with non-cryptographic random data
- You want &self methods (Cell or atomic state) instead of &mut self

## Skip it when

- Keys, tokens, nonces or anything security-relevant: wyrand is not cryptographic (use its chacha feature or rand's StdRng)
- Code that mainly draws u64 values and already uses SmallRng, where the M1 Max run showed no gain
- You need rand's distributions directly: turborand has its own traits and only wraps rand_core behind a feature

## How it is fast

Wyrand keeps 8 bytes of state. Each draw adds a constant and folds a 64x64-to-128-bit multiply, with no buffering, reseeding or cipher rounds, against the ChaCha12 block function behind StdRng and ThreadRng. turborand's Rng holds that state in a Cell so it can be used through &self. Its fill_bytes copies one 8-byte output per step straight into the buffer.

## What it costs

- Not cryptographically secure; state is recoverable from a few outputs
- Own API, not rand-compatible without the rand feature's wrappers

## Problems with the evidence

- The README's numbers date from November 2022, when turborand used rand_core 0.6 (the rand 0.8 era), and compare against SmallRng and Pcg64Mcg, not StdRng; the benchmark code for those comparisons is not in the repository
- rapidrand's author wrote a competing wyrand crate
- The M1 Max run does not explain why turborand's u64 draw (1.25 ns) is slower than its u32 draw (0.51 ns) and than fastrand's u64
- No commit since March 2024

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> tested on Windows 10 x64 on an AMD Ryzen 1700 clocked at 3.7Ghz with 32GB RAM at 3066Mhz.
>
> — [github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181da…](https://github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181daa882617c6c/README.md)

> For filling 2048 byte array buffers, `turborand`'s `Rng` is able to do so in around 170-180ns, whereas `SmallRng` does it between 260-268ns, and `Pcg64Mcg` (the fastest PCG impl on 64bit systems) does it in 305-312ns.
>
> — [github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181da…](https://github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181daa882617c6c/README.md)

> consistently performing around 820-830ps for generating a `u64` value. `SmallRng` performs around 1.16ns, while `Pcg64Mcg` is at 1.35ns.
>
> — [github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181da…](https://github.com/Bluefinger/turborand/blob/4ebadd44ee494acb6e3c1e5c5181daa882617c6c/README.md)

> Single-threaded criterion benchmarks from `rapidrand-bench` on an M1 Max. Comparing one `u64` draw, one `u32` draw, and filling a 1 KiB byte buffer
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [turborand](https://crates.io/crates/turborand) `Rng`                      |  1.25 ns | 0.51 ns |   21.56 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [fastrand](https://crates.io/crates/fastrand) `Rng`                        |  0.51 ns | 0.52 ns |   21.49 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `SmallRng`                           |  1.13 ns | 1.20 ns |    7.05 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> | [rand](https://crates.io/crates/rand) `StdRng` (ChaCha12)                  |  4.11 ns | 2.26 ns |    2.02 GB/s |
>
> — [github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d7291…](https://github.com/hoxxep/rapidrand/blob/6c422980eacccabe97a9bee61f845d72915a9ce9/README.md)

> The currently selected algorithm is ChaCha (12-rounds).
>
> — [docs.rs/rand/latest/rand/rngs/struct.ThreadRng.html](https://docs.rs/rand/latest/rand/rngs/struct.ThreadRng.html)

</details>
