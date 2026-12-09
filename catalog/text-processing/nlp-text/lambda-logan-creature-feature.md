# creature_feature (n-gram featurization, against unnamed n-gram crates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Composable n-gram featurizers generic over output type; its 4-60x is mostly borrowed or stack outputs vs others' heap Vecs.

| | |
|---|---|
| **Beats** | Three unnamed n-gram crates ('OTHER CRATE A/B/C') producing Vec<Vec<char>>, Vec<Vec<u8>> or HashMap<String, usize> |
| **Claimed result** | 10k grams, n = 2: n_gram Vec<[u8;N]> 16μs, slice_gram Vec<&[u8]> 25μs, n_gram Vec<String> 721μs vs OTHER CRATE B Vec<Vec<u8>> 757μs. n = 128: slice_gram Vec<&[u8]> 41μs, n_gram Vec<String> 674μs vs OTHER CRATE B 1890μs, OTHER CRATE A 5193μs |
| **Workload** | Featurize text into n-grams (n = 2, 4, 8, 32, 128) until 10,000 grams are produced, for several output types |
| **Metric** | microseconds to featurize 10k grams |
| **Measured** | 2021-12-14 |
| **Last commit** | 2026-07-21 |
| **Platforms** | Any |
| **Install** | cargo add creature_feature |
| **Links** | [repository](https://github.com/Lambda-Logan/creature_feature) · [documentation](https://docs.rs/creature_feature) · [benchmark](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt) |

## Verdict

The '4x - 60x faster' compares different output types: creature_feature producing stack arrays or borrowed slices (16-41 us per 10k grams) against other crates allocating a Vec per gram. When creature_feature also allocates (Vec<String>), it is at parity for bigrams (721 vs 757 us) and about 1.9-2.8x faster at n=32 and n=128 (ratios derived from page data). The competitor crates are anonymized and their bench code isn't in the repo, so the comparison can't be rerun; the results file is from December 2021.

**Why tier C:** First-party results file; only creature_feature's own output-type bench is in the repo, competitors are unnamed, and no hardware is given.

## Use it when

- Feature extraction where you can keep grams as slices, fixed arrays or hashes instead of owned Strings

## Skip it when

- You need owned String grams for short n: it was at parity with other crates there

## How it is fast

Lets the caller pick the gram representation: borrowed slices (&str, &[T]), const-generic arrays [T; N] or a 64-bit hash avoid one heap allocation per gram.

## What it costs

- Borrowed outputs tie gram lifetimes to the input text

## Problems with the evidence

- Competitors unnamed and not reproducible
- Hardware not stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In most benchmarks, `creature_feature` is anywhere between 4x - 60x faster.
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/README.md)

> n = 2 @ creature_feature::n_gram + Vec<String> (from &str)     Result: 4699     Microseconds to featurize 10k grams: 721μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> n = 2 @ creature_feature::slice_gram + Vec<&[u8]> (from &str)     Result: 4699     Microseconds to featurize 10k grams: 25μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> n = 2 @ creature_feature::n_gram + Vec<[u8;N]> (from &str)     Result: 4699     Microseconds to featurize 10k grams: 16μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> n = 2 @ OTHER CRATE B + Vec<Vec<u8>> (from Iterator of <u8>)     Result: 4699     Microseconds to featurize 10k grams: 757μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> n = 128 @ OTHER CRATE A + Vec<Vec<char>> (from Iterator of <char>)     Result: 4573     Microseconds to featurize 10k grams: 5193μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> Microseconds to featurize 10k grams: 674μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> Microseconds to featurize 10k grams: 1890μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> Microseconds to featurize 10k grams: 5193μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

> Microseconds to featurize 10k grams: 41μs
>
> — [github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa…](https://github.com/Lambda-Logan/creature_feature/blob/fc7129493f8fd435d76aa866cf621e4960b88a72/benchmarks/2021_12_14.txt)

</details>
