# flowerbloom (Bloom filter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Small Bloom filter crate whose README claims a 250x win over bloomfilter; its own benchmark code shows the labels swapped, so the slow figure is flowerbloom.

| | |
|---|---|
| **Beats** | The bloomfilter crate (1.x), the usual Rust Bloom filter |
| **Claimed result** | README: 'flowerbloom crate' 71.620 ns vs 'bloomfilter crate' 17.887 µs per insert + check (100k capacity); the committed bench times bloomfilter under the label 'bloomy crate' and flowerbloom under 'bloomfilter crate' |
| **Workload** | Insert and check one string in a Bloom filter sized for 100,000 items |
| **Metric** | time per iteration (criterion) |
| **Toolchain** | criterion 0.3 |
| **Measured** | 2023-04-24 |
| **Last commit** | 2023-04-24 |
| **Platforms** | Any Rust target |
| **Install** | cargo add flowerbloom |
| **Links** | [repository](https://github.com/rauljordan/flowerbloom) · [documentation](https://docs.rs/flowerbloom) · [benchmark](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md) |

## Verdict

The README credits flowerbloom with 71.6 ns vs 17.887 µs for bloomfilter, but in the committed benchmark the group labelled 'bloomy crate' runs bloomfilter::Bloom and the one labelled 'bloomfilter crate' runs flowerbloom, so the labels appear swapped: flowerbloom computes a full SHA3-256 hash for every probe on both insert and check, which fits the 17.9 µs figure, not 71 ns.

**Why tier C:** First-party criterion output with the benchmark code public; no hardware stated.

## Skip it when

- Any performance-sensitive use: the bloomfilter crate or another maintained filter is faster
- Any use needing the advertised false-positive rate: the k bit positions are consecutive (hash + i) and taken modulo the item capacity rather than the bit count

## How it is fast

It is not: each of the k probes recomputes a SHA3-256 hash of the item and uses hash + i as the bit index, so an insert-and-check costs 2k cryptographic hashes.

## Problems with the evidence

- The README comment says fp rate 0.03 while the committed bench uses 0.01
- Single-commit repository, never updated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> crate comparisons/flowerbloom crate
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md)

> time:   [71.530 ns 71.620 ns 71.737 ns]
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md)

> crate comparisons/bloomfilter crate
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md)

> time:   [17.842 µs 17.887 µs 17.946 µs]
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md)

> # Inserting and checking into a capacity 100k bloom filter with fp rate of 0.03
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/README.md)

> group.bench_function("bloomy crate", |b| { b.iter(|| { bloom.set("nyancat"); bloom.check("nyancat"); }) });
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/benches/other_crate_compare_benchmark.rs)

> group.bench_function("bloomfilter crate", |b| { b.iter(|| { bf.insert("nyancat"); bf.has("nyancat"); }) });
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/benches/other_crate_compare_benchmark.rs)

> let mut bloom = Bloom::new_for_fp_rate(capacity, fp_rate);
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/benches/other_crate_compare_benchmark.rs)

> let fp_rate = 0.01;
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/benches/other_crate_compare_benchmark.rs)

> let mut hasher = Sha3_256::new();
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/src/lib.rs)

> for i in 0..self.num_hash_fns { let num = (self.hash_fn)(&elem); let num = num.checked_add(i as u64).unwrap(); let idx = num % (self.capacity as u64);
>
> — [github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9…](https://github.com/rauljordan/flowerbloom/blob/2a2473191c5b6e58da85670254e9dc14abf8b7be/src/lib.rs)

</details>
