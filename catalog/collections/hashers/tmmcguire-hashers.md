# hashers (collection of non-cryptographic Hashers: FNV, FxHash, lookup3, SpookyHash and others)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Collection of classic non-cryptographic Hashers; in its author's 2018 HashMap test only 32-bit FxHash clearly beat SipHash (1.8x), most were within 12% and some up to 3.4x slower.

| | |
|---|---|
| **Beats** | std HashMap/HashSet with the default RandomState (DefaultHasher, SipHash-1-3) on the 2018 Robin Hood table |
| **Claimed result** | Anagram search over a HashMap/HashSet of words: default 2.475s; fxhash32 1.376s (55.6%); fnv-1a 32 2.195s (88.7%); fnv-1a 64 2.296s (92.8%); lookup3 2.354s (95.1%); sdbm 2.319s (93.7%); djb2 2.569s (103.8%); fxhash 2.647s (107%); oaat 2.952s (119.3%); spooky 4.094s (165.4%); bricolage 8.498s (343.4%). Hashing 1000 dictionary words: default 9,481 ns/iter, fxhash 5,009, fnv1a64 11,435, spooky 26,120. Hashing the whole word file: default 361,301 ns/iter, fxhash 256,959, spooky 193,378, fnv1a64 1,239,444. So 1.8x faster for fxhash32 and 0.6x for spooky in the HashMap program (derived from page data). |
| **Workload** | anagrams-hashmap example: count the 7440 dictionary words that can be spelled from 'asdwtribnowplfglewhqagnbe', about 33 million HashMap lookups keyed by word-sized byte strings; plus libtest benches hashing 1000 words and the whole word file |
| **Metric** | time (s, one run per hasher; ns per iteration for the hash-only benches) |
| **Measured** | 2018-10-20 |
| **Last commit** | 2018-10-20 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add hashers |
| **Links** | [repository](https://github.com/tmmcguire/hashers) · [documentation](https://docs.rs/hashers) · [benchmark](https://maniagnosis.crsr.net/2018/10/rust-hashers.html) |

## Verdict

In the author's own HashMap workload (about 33 million lookups of dictionary-word keys) most of the alternative hashers landed within about 12% of the default, three were slower (SpookyHash 1.65x, one-at-a-time 1.19x, bricolage 3.43x), and only the 32-bit FxHash was clearly faster at 1.8x. Swapping in one of these hashers is not a reliable speedup.

**Why tier C:** First-party blog post with the benchmark and example programs in the public repository; one run per hasher, no CPU, OS or rustc version, and from October 2018, before std moved to hashbrown.

## Use it when

- You want to compare many classic hash functions, including their chi-squared and Kolmogorov-Smirnov quality tests, in one place

## Skip it when

- You want a faster hasher for production maps: rustc-hash or foldhash are maintained and were not part of this comparison
- Keys can be chosen by an attacker; none of these functions resists HashDoS, as the README warns

## How it is fast

Each hasher drops SipHash's keyed mixing rounds for a cheaper per-byte or per-word loop (FNV's multiply-XOR, FxHash's rotate-XOR-multiply, Jenkins' lookup3 and SpookyHash on blocks). Whether that wins depends on key size: byte-at-a-time functions (bricolage, one-at-a-time, FNV on long input) lose to SipHash, block-based ones win on large inputs.

## What it costs

- No HashDoS resistance in any of the included functions
- Several functions (djb2, sdbm, fxhash32, loselose) are 32-bit or weak and fail the author's distribution tests

## Problems with the evidence

- Measured on the 2018 std HashMap (Robin Hood hashing); since Rust 1.36 std uses hashbrown, so the default's cost relative to these hashers has changed
- One timed run per hasher in the HashMap program, no machine or compiler named
- The author's own quality tests flag fxhash on dictionary words (chi-squared 1473.2659), the same input the HashMap benchmark used
- The author calls the hash-only benchmarks largely unhelpful

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> default       2.475s bricolage     8.498s (343.4%) djb2          2.569s (103.8%) fnv-1a 32     2.195s (88.7%) fnv-1a 64     2.296s (92.8%) fxhash        2.647s (107%) fxhash32      1.376s (55.6%) fxhash64      2.567s (103.7%) lookup3       2.354s (95.1%) oaat          2.952s (119.3%) sdbm          2.319s (93.7%) spooky        4.094s (165.4%)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> (There are 7440 of them, out of about 33 million HashMap lookups.)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> default            9,481 ns/iter (+/- 615)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> Two are to hash 1000 dictionary words and to hash the entire dictionary.
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> fxhash             5,009 ns/iter (+/- 390)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> fnv1a64           11,435 ns/iter (+/- 701)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> spooky            26,120 ns/iter (+/- 1,416)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> default               361,301 ns/iter (+/- 101,824)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> fxhash                256,959 ns/iter (+/- 9,187)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> fnv1a64             1,239,444 ns/iter (+/- 23,934)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> spooky                193,378 ns/iter (+/- 4,973)
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> the project has a number of largely unhelpful benchmarks for each hash function
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> fxhash : 1473.2659
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> Posted on October 20, 2018
>
> — [maniagnosis.crsr.net/2018/10/rust-hashers.html](https://maniagnosis.crsr.net/2018/10/rust-hashers.html)

> It uses implementations of HashMap and HashSet parameterized by Hashers, and reports the time taken by each hasher as well as a comparison with DefaultHasher.
>
> — [github.com/tmmcguire/hashers/blob/a1d5b1d6154e2c742e670e40487ba51e7…](https://github.com/tmmcguire/hashers/blob/a1d5b1d6154e2c742e670e40487ba51e7e547e0c/README.md)

> Many (most? all?) of these functions are not designed to prevent collision-based denial of service attacks.
>
> — [github.com/tmmcguire/hashers/blob/a1d5b1d6154e2c742e670e40487ba51e7…](https://github.com/tmmcguire/hashers/blob/a1d5b1d6154e2c742e670e40487ba51e7e547e0c/README.md)

</details>
