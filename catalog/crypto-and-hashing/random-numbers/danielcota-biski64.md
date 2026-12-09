# biski64

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (also C and Java ports)` · `MIT` · 🟡 stale

> Small non-cryptographic PRNG with rand_core traits; about 1.5x faster per call than xoshiro256++ (rand's SmallRng), level with wyrand in C.

| | |
|---|---|
| **Beats** | Xoshiro256PlusPlus from rand_xoshiro, the same algorithm as rand 0.9's SmallRng on 64-bit targets; rand's StdRng/thread_rng is not measured |
| **Claimed result** | Rust: biski64 0.401 ns/call vs xoshiro256++ 0.610 ns/call and xoroshiro128++ 0.883 ns/call (about 1.5x over xoshiro256++, derived from page data). C: biski64, wyrand and sfc64 all 0.368 ns/call; xoshiro256++ 0.552 ns/call |
| **Workload** | next_u64 called in a criterion loop with black_box, one generator seeded once |
| **Metric** | time per call (ns) |
| **Hardware** | AMD Ryzen 9 7950X3D |
| **Toolchain** | criterion 0.5; rustc version and flags not stated |
| **Last commit** | 2025-06-12 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add biski64 |
| **Links** | [repository](https://github.com/danielcota/biski64) · [documentation](https://docs.rs/biski64) · [benchmark](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/README.md) |

## Verdict

In the Rust criterion run biski64 takes 0.401 ns per next_u64 against 0.610 ns for xoshiro256++, about 1.5x faster (derived from page data). The README's 'significantly faster than standard library generators' is not measured in Rust: StdRng (ChaCha12) is absent from the bench. In the author's C table biski64 ties wyrand and sfc64 at 0.368 ns, and wyrand is what the fastrand crate already uses, so the gain is over xoshiro, not over the fastest existing generators.

**Why tier C:** First-party criterion bench in the repository and the CPU stated; no rustc version, flags or OS.

## Use it when

- You want a seedable non-cryptographic generator with rand_core traits that beats SmallRng in a hot loop
- Simulation or Monte Carlo code where generator cost shows in profiles

## Skip it when

- You need unpredictability: it is not a CSPRNG, unlike StdRng
- fastrand (wyrand) already suits you: the author's C table has them tied

## How it is fast

Each step is a few adds, a rotate and an XOR on a small state, with a 64-bit Weyl counter for the guaranteed period; no multiplications, so the dependency chain per output is short.

## What it costs

- Young algorithm with less third-party analysis than xoshiro or PCG

## Problems with the evidence

- Per-call nanosecond timings from a tight loop; the difference shrinks when the caller does real work per number
- StdRng and fastrand are not in the Rust bench
- Same author wrote the statistical-quality claims (BigCrush, PractRand)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> biski64            0.401 ns/call   xoshiro256++       0.610 ns/call   xoroshiro128++     0.883 ns/call
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/README.md)

> biski64            0.368 ns/call   wyrand             0.368 ns/call   sfc64              0.368 ns/call   xoshiro256++       0.552 ns/call
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/README.md)

> *Tested on an AMD Ryzen 9 7950X3D*
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/README.md)

> Significantly faster than standard library generators and modern high-speed PRNGs like `xoroshiro128++` and `xoshiro256++`.
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/README.md)

> let mut rng = Xoshiro256PlusPlus::seed_from_u64(12345);
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/benches/prng_competitors.rs)

> black_box(rng.next_u64());
>
> — [github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c…](https://github.com/danielcota/biski64/blob/bef815c4f0903c743f955464ac90e92c5f356394/benches/prng_competitors.rs)

</details>
