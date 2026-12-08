# fastbloom (single-hash Bloom filter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bloom filter that derives every bit index from one hash of the item; charted 2-20x faster than bloomfilter, but with a faster hasher than the crates it beats.

| | |
|---|---|
| **Beats** | The bloomfilter crate (1.0.13 in the current benchmark; two SipHash-1-3 hashes per item), also bloom and probabilistic-collections with SipHash-1-3 |
| **Claimed result** | README for 0.17: '2-20 times faster and magnitudes more accurate than existing Bloom filter implementations'; the per-crate timings and false-positive rates are only in chart images. First README (0.1.0), a 16Kb filter holding 1000 items with 364 hashes per item: non-member check 16.900 ns vs 68.912 ns for bloomfilter, 66.136 ns for bloom and 83.385 ns for probabilistic-collections; member check 139.62 ns vs 996.56 ns, 749.27 ns and 974.67 ns. That is about 4.1x (misses) and 7.1x (hits) faster than bloomfilter (derived from page data). |
| **Workload** | Current charts: check 1,000 u64 keys, all members or all non-members, against a 65,536-byte (524,288-bit) filter holding 45,000 random u64 items, about 8 hashes per item; false-positive rate of 4,096-bit filters at loads up to 0.2 items per bit. 0.1.0 table: a 16 KB filter with 1,000 items and 364 hashes per item. |
| **Metric** | time per batch of membership checks (criterion); false-positive rate |
| **Hardware** | AMD Ryzen 9 5900X 12-Core Processor (3.70 GHz) for the current charts; not stated for the 0.1.0 table |
| **OS** | 64-bit operating system, x64-based processor (Windows, judging by the plot script's paths) |
| **Toolchain** | cargo bench with criterion 0.5; rustc not stated |
| **Measured** | 2026-01-18 |
| **Last commit** | 2026-10-13 |
| **Platforms** | All Rust targets; no_std with alloc when the std feature is off; MSRV 1.70 |
| **Install** | cargo add fastbloom |
| **Links** | [repository](https://github.com/tomtomwombat/fastbloom) · [documentation](https://docs.rs/fastbloom) · [benchmark](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md) |

## Verdict

The current README's '2-20 times faster and magnitudes more accurate' rests on chart images only, and the charts give fastbloom a fast hasher (foldhash, rapidhash in today's code) while bloomfilter, bloom and probabilistic-collections hash with SipHash-1-3, so part of the gap is the hasher, not the filter. The only text numbers are from the pre-release 0.1.0 README, a different (blocked) algorithm measured at 364 hashes per item: 4.1x faster than bloomfilter on misses and 7.1x on hits. The mechanism behind the lead is real: bloomfilter computes two SipHash-1-3 hashes and two 64-bit modulo reductions per probed bit, fastbloom one hash and a multiply-shift.

**Why tier D:** First-party; the benchmark code is public (bench-bloom-filters) and the CPU is stated, but the 0.17 results exist only as chart images with no rustc version. The text table is from February 2024, gave no hardware, and was removed from the README four days after it was added.

## Use it when

- Bloom filter lookups are on a hot path and bloomfilter, bloom or probabilistic-collections shows up in profiles
- You want to choose the hasher (foldhash, rapidhash, ahash) or feed precomputed hashes with insert_hash and contains_hash
- Several threads update one filter: AtomicBloomFilter takes &self and needs no lock

## Skip it when

- Keys are attacker-controlled and you would switch to a fast non-keyed hasher to get the charted speed: with its default SipHash-1-3 the gap to bloomfilter is smaller than the charts show
- Filters are persisted or sent between services built with different fastbloom versions: the README says 0.17 cannot read filters serialized by earlier versions
- The set is known up front and never changes: static filters such as xor and binary fuse filters (the xorf crate) are built for that case

## How it is fast

Each insert or lookup hashes the item once, splits the 64-bit hash into two 32-bit halves and derives the remaining bit positions from them by cheap arithmetic (Kirsch-Mitzenmacher style double hashing), then maps each to a bit with a multiply-shift instead of a division. A lookup stops at the first unset bit, so most non-members cost one hash and one or two memory reads. bloomfilter, by contrast, runs SipHash-1-3 twice per item and reduces every derived index with two 64-bit modulo operations. fastbloom also accepts any BuildHasher, which is where much of the charted gap comes from.

## What it costs

- Serialized filters are not compatible across 0.x versions that change the algorithm
- The default hasher is SipHash-1-3 with random keys; the fast configurations in the charts give up HashDoS resistance
- No deletion or counting, as with any plain Bloom filter

## Problems with the evidence

- The current speed and accuracy figures are chart images only; no value is given in text, so the 2-20x range cannot be checked against a specific workload
- The hasher is not held constant: the README lists foldhash for fastbloom and SipHash-1-3 for bloom, bloomfilter and probabilistic-collections, and the benchmark code today runs fastbloom with rapidhash; only sbbf gets a comparably fast hash (xxhash)
- The benchmark pins bloomfilter 1.0.13; bloomfilter is now 3.0.2, though it still hashes with two SipHash-1-3 instances and a modulo per bit
- The only text numbers are from 0.1.0 (February 2024), a blocked-filter design since replaced, measured at 364 hashes per item, far more than an optimal filter of that size and load uses, which inflates the gap for any per-hash design
- The charts were added in January 2026; the benchmark code has changed since (hasher, filters) without new charts
- No independent benchmark was found

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> fastbloom is 2-20 times faster and magnitudes more accurate than existing Bloom filter implementations.
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> fastbloom = "0.17.0"
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> fastbloom's default hasher is SipHash-1-3 using randomized keys but can be seeded or configured to use any hasher.
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> AMD Ryzen 9 5900X 12-Core Processor (3.70 GHz)
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> > - Sip1-3: bloom, bloomfilter, probabilistic-collections > - foldhash: fastbloom
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> fastbloom employs "hash composition" on two 32-bit halves of an original 64-bit hash.
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> Due to a different (improved!) algorithm in 0.17.x, Bloomfilters have incompatible serialization/deserialization with prior versions.
>
> — [github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d665…](https://github.com/tomtomwombat/fastbloom/blob/379445e0575e8ff0587a19a1d66515930cd25d06/README.md)

> - Bloom memory size = 16Kb - 1000 contained items - 364 hashes per item
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> | fastbloom | 16.900 | 139.62 |
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> | bloom | 66.136 | 749.27 |
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> | bloomfilter | 68.912 | 996.56 |
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> | probabilistic-collections | 83.385 | 974.67 |
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> fastbloom = "0.1.0"
>
> — [github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e93…](https://github.com/tomtomwombat/fastbloom/blob/05978d988b8d8bef54ddc2599e931edbb48c42c0/README.md)

> const NUM_BYTES: usize = 1 << 16;
>
> — [github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069b…](https://github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069beeed851b1c8aa07eef86a9/benches/bench_bloom_filter.rs)

> const NUM_ITEMS: usize = 45_000;
>
> — [github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069b…](https://github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069beeed851b1c8aa07eef86a9/benches/bench_bloom_filter.rs)

> run::<fastbloom::BloomFilter<rapidhash::fast::RandomState>>(&mut group, NUM_ITEMS, seed);
>
> — [github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069b…](https://github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069beeed851b1c8aa07eef86a9/benches/bench_bloom_filter.rs)

> bloomfilter = "1.0.13"
>
> — [github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069b…](https://github.com/tomtomwombat/bench-bloom-filters/blob/7759f37beb6085069beeed851b1c8aa07eef86a9/Cargo.toml)

> sips: [SipHasher13; 2],
>
> — [github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937…](https://github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937fd4179791d24291c/src/lib.rs)

> let bit_offset = (self.bloom_hash(&mut hashes, item, k_i) % self.bitmap_bits) as usize;
>
> — [github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937…](https://github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937fd4179791d24291c/src/lib.rs)

> % 0xFFFF_FFFF_FFFF_FFC5u64 //largest u64 prime
>
> — [github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937…](https://github.com/jedisct1/rust-bloom-filter/blob/c038af4d7ee32f2d949cb937fd4179791d24291c/src/lib.rs)

</details>
