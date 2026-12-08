# hyperloglockless (HyperLogLog with O(1) count and atomic registers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> HyperLogLog with a cached O(1) count and a lock-free atomic variant; claims 5x faster and ~100x more accurate sparse mode than hyperloglogplus, in charts only.

| | |
|---|---|
| **Beats** | The hyperloglogplus crate 0.4.1 (HyperLogLogPlus and HyperLogLogPF), with the same ahash hasher; also cardinality-estimator, probabilistic-collections, amadeus-streaming and datasketches |
| **Claimed result** | README: the sparse HyperLogLogPlus is '5x faster, 100x more accurate, and uses less memory than other crates implementing sparse representations', and the sparse HLL is '~100x more accurate'; count calls are O(1). The timings, error curves and memory figures for each crate are only in chart images. |
| **Workload** | Fill: insert N sequential u64 keys (N growing by powers of the square root of 2) into a new precision-14 HLL and count once; insert: 1,000 inserts into an HLL already holding about 309,000 items; count: one count call; plus error rate against true cardinality and memory of the sparse representation as items grow. All crates use ahash. |
| **Metric** | time (criterion), relative estimation error, memory |
| **Toolchain** | cargo bench with criterion 0.6; rustc not stated |
| **Measured** | 2026-03-31 |
| **Last commit** | 2026-10-12 |
| **Platforms** | All Rust targets; no_std with alloc when the std feature is off; MSRV 1.70 |
| **Install** | cargo add hyperloglockless |
| **Links** | [repository](https://github.com/tomtomwombat/hyperloglockless) · [documentation](https://docs.rs/hyperloglockless) · [benchmark](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md) |

## Verdict

The README's figures, 5x faster and about 100x more accurate than other sparse HyperLogLog++ implementations, with constant-time counts, are stated in words and backed only by chart images, with no CPU or rustc version. The benchmark is fairer than most first-party ones (every crate gets the same ahash hasher and precision 14), and the O(1) count follows from the design: it keeps the register sum up to date on each insert, where hyperloglogplus's count takes &mut self. The size of the insert-speed and accuracy gaps cannot be checked from the published material.

**Why tier D:** First-party; the benchmark code (bench-hyperloglogs) is public, but every result is a chart image, and no hardware, OS or toolchain is stated.

## Use it when

- You count distinct items in a stream and read the estimate often, for example after every batch
- Several threads insert into one sketch: AtomicHyperLogLog replaces an RwLock around hyperloglogplus, whose count needs &mut self
- Many small cardinalities share memory: the sparse HyperLogLogPlus starts small and switches to dense registers automatically

## Skip it when

- You need to merge or exchange sketches with another HLL implementation, such as Apache DataSketches or Redis: the register encoding and estimator differ
- One thread loads the sketch in bulk and counts once: the O(1) count and lock-free updates, the design's clear advantages, do not apply, and the insert-speed gap is only charted

## How it is fast

Each insert updates the register and, when the register grows, adjusts a running sum and zero count, so count() is a few arithmetic operations instead of a scan of all 2^p registers. The LogLog-Beta estimator replaces HyperLogLog++'s bias-correction tables. AtomicHyperLogLog stores registers as atomics and takes &self for every method, so threads update it without a lock. The sparse HyperLogLogPlus packs more hash bits into each entry and avoids rehashing, which the author credits for its speed and accuracy.

## What it costs

- Keeping the count current adds work to inserts that raise a register; insert_lazy trades that back for an O(2^p) count
- Sketches are not interchangeable with HyperLogLog++ or DataSketches sketches from other libraries
- 0.x crate with a small user base compared with hyperloglogplus

## Problems with the evidence

- No numbers in text: the 5x speed, ~100x accuracy and memory claims are in prose, with the measurements only in chart images
- No CPU, OS or rustc version is given for any chart, and the bench repository calls its own code 'a bit messy'
- The fill benchmark inserts N items and counts once, which favours designs that scan on count; the README says hyperloglockless 'excels' below about 65K inserts. Since the chart was drawn (March 2026), the October 2026 insert_lazy change made insert_all, which the benchmark now uses for hyperloglockless, skip the cached count on large inputs, so a rerun would not measure the same path
- The 5x and 100x figures compare sparse representations only; the dense HLLs are compared in the charts, not in text
- The baseline hyperloglogplus 0.4.1 was last released in June 2022; the README's default hasher (twox_hash) postdates the latest crates.io release, 0.5.0
- No independent benchmark was found

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> It's 5x faster, 100x more accurate, and uses less memory than other crates implementing sparse representations.
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> hyperloglockless's sparse HLL is ~100x more accurate than other sparse implementations.
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> `count` calls for hyperloglockless's cardinality estimators are O(1):
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> It excels when there are many cardinality queries and/or when the inserts are <65K.
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> `AtomicHyperLogLog` is a drop-in replacement for `RwLock<OtherHyperLogLog>`: all methods take `&self`.
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> The default hasher is `twox_hash` because of its portability, MSRV, and reasonable speed.
>
> — [github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372…](https://github.com/tomtomwombat/hyperloglockless/blob/f9c072247c5b1a6ef3372cc1c7f696eb29986606/README.md)

> hyperloglogplus = {version = "0.4.1", features = ["const-loop"]}
>
> — [github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834…](https://github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834e10dc73359433751825f8/Cargo.toml)

> const P: u8 = 14;
>
> — [github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834…](https://github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834e10dc73359433751825f8/benches/bench.rs)

> group.bench_function(name, |b| b.iter(|| black_box(T::one_shot(P, data.iter()))));
>
> — [github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834…](https://github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834e10dc73359433751825f8/benches/bench.rs)

> hyperloglogplus::HyperLogLogPlus::new(precision, ahash::RandomState::default()).unwrap()
>
> — [github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834…](https://github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834e10dc73359433751825f8/src/container.rs)

> The code is a bit messy!
>
> — [github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834…](https://github.com/tomtomwombat/bench-hyperloglogs/blob/3f129424d088aa9f834e10dc73359433751825f8/README.md)

> fn count(&mut self) -> f64;
>
> — [docs.rs/hyperloglogplus/0.4.1/hyperloglogplus/trait.HyperLogLog.html](https://docs.rs/hyperloglogplus/0.4.1/hyperloglogplus/trait.HyperLogLog.html)

</details>
