# dandelion-random (non-cryptographic RNG, against rand SmallRng and thread_rng)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Artistic-2.0` · 🟢 active

> 128-bit-state RNG that beats rand's SmallRng by 1.1-2.1x per number on an Apple M5, with its own range and shuffle code.

| | |
|---|---|
| **Beats** | rand's SmallRng (xoshiro256++) and its ChaCha12 thread-local generator, plus rand_xoshiro's xoroshiro128++ and rand_pcg's PCG-DXSM, all driven through rand's range, float, fill and shuffle code |
| **Claimed result** | Apple M5, ns per number: uniform 0.530 vs rand-small-rng 0.660 vs rand-thread-local 3.777; between 0.941 vs 2.009; shuffle 0.598 vs 1.262; uniform-ni 1.794 vs 2.114 |
| **Workload** | Generating u64s, integers in a range, floats and bools, filling byte buffers and shuffling slices, inlined and with generation kept out of line |
| **Metric** | nanoseconds per generated number (Criterion) |
| **Hardware** | Apple M5 |
| **OS** | macOS |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target; output independent of endianness |
| **Install** | cargo add dandelion-random |
| **Links** | [repository](https://github.com/apribadi/dandelion) · [documentation](https://docs.rs/dandelion-random) · [benchmark](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md) |

## Verdict

On an Apple M5, dandelion took 0.530 ns per u64 against 0.660 ns for rand's SmallRng (1.25x) and 0.961 ns for xoroshiro128++, 0.941 ns vs 2.009 ns for an integer in a range (2.1x) and 0.598 vs 1.262 ns per element when shuffling (ratios derived from page data). Against rand's thread-local generator the gap is 4-11x (e.g. 0.530 vs 3.777 ns), but that generator is ChaCha12, a CSPRNG, so the comparable default is SmallRng. When generation is kept out of line ('-ni' columns) the lead over SmallRng narrows to 1.08-1.18x. Part of the range and shuffle gains come from dandelion's own sampling code rather than the generator core.

**Why tier C:** First-party; the Criterion bench and command are public and the CPU is named, but no rustc version or rand crate versions are stated in the README.

## Use it when

- Simulations, tests and randomized data structures that need a fast seeded non-cryptographic RNG

## Skip it when

- Anything security-sensitive: use a CSPRNG such as rand's thread_rng
- You need the rand trait ecosystem (Distribution, SeedableRng) without adapters

## How it is fast

A two-word xorshift-style state transition with a multiply-based output function that compiles to a handful of instructions, plus multiply-shift range reduction and small code size so it inlines well.

## What it costs

- Own API rather than rand traits; Artistic-2.0 licence

## Problems with the evidence

- Only Apple M5 results published
- Large multiples are against ChaCha12, a cryptographic generator
- Non-inlined gains over SmallRng are small

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Dandelion is a high performance non-cryptographic random number generator.
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

> THe `rand` crate's thread-local generator, which currently uses 12-round   chacha.
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

> Units are nanoseconds per generated number (lower is better).
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

> uniform  uniform-ni  between  between-ni  float  bool   fill   fill-sm  shuffle dandelion               0.530    1.794       0.941    2.250       0.530  0.572  0.517  2.052    0.598 xoroshiro128++          0.961    2.315       2.243    2.638       0.986  0.970  0.988  2.148    1.221 pcg-dxsm                1.138    2.751       1.688    3.161       1.150  1.168  1.135  2.417    1.309 rand-small-rng…
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

> The benchmarks were run on an Apple M5. The data was generated with the following command:
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

> cargo bench unified --all-features
>
> — [github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1…](https://github.com/apribadi/dandelion/blob/760f523037c86aa5b2eea8e4e5239cf1e3342c8d/README.md)

</details>
