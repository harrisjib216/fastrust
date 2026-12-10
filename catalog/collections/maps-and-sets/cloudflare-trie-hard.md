# trie-hard (read-optimized trie for small key sets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Bulk-loaded trie that beat HashMap 1.65x on Pingora's header-stripping lookups, where most keys miss; HashMap wins below about a 50% miss rate.

| | |
|---|---|
| **Beats** | std HashMap lookups (radix_trie alongside), in Pingora's internal-header removal |
| **Claimed result** | Average runtime of clear_internal_headers on Cloudflare's request sample: original 3.65µs, HashMap lookup 1.53µs, trie-hard 0.93µs. Production sampling: stack trace samples Hashmap 9 / 1103 (0.82% CPU) vs trie-hard 4 / 1171 (0.34%). Loading 15.5k words: trie-hard 11.92 ms vs radix_trie 3.49 ms. trie-hard over HashMap is 1.65x by benchmark and 2.4x by sampled CPU (derived from page data). |
| **Workload** | Removing about 100 internal header names from HTTP requests with 10 to 30 headers each, where over 90% of lookups miss; README chart: 10k reads from a 119-entry map at varying miss rates |
| **Metric** | latency |
| **Toolchain** | criterion (versions not stated) |
| **Measured** | 2024-09 |
| **Last commit** | 2026-03-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add trie-hard |
| **Links** | [repository](https://github.com/cloudflare/trie-hard) · [documentation](https://docs.rs/trie-hard) · [benchmark](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/) |

## Verdict

For the narrow case it was built for, Cloudflare's benchmark of clear_internal_headers went from 1.53 µs with a HashMap to 0.93 µs with trie-hard (1.65x), and production stack sampling agreed (0.82% vs 0.34% of CPU). The README itself limits the claim: HashMap is faster below about a 50% miss rate (shown only in a chart), and loading is 3x slower than radix_trie.

**Why tier C:** First-party blog post and README; the criterion test data, hardware and toolchain are not published, the per-miss-rate results are only in PNG charts, and the production numbers rest on 9 and 4 stack samples.

## Use it when

- Membership tests against a fixed set of around a hundred short keys where most lookups miss, as in header filtering

## Skip it when

- Most lookups hit: the README's chart shows std HashMap faster below a 50% miss rate
- You need incremental inserts or prefix search; it is bulk-loaded only and has no prefix queries

## How it is fast

Each distinct byte in the key set gets one bit, and every node stores its allowed next bytes as a bitmask in an unsigned integer (u8 up to a provided U256), with all nodes in contiguous arrays. A miss is usually detected after the first byte or two with one mask test, without hashing the whole key.

## What it costs

- Construction is about 3x slower than radix_trie (11.92 ms vs 3.49 ms for 15.5k words) and there are no incremental updates
- Masks grow with the alphabet: up to a 256-bit integer for arbitrary bytes

## Problems with the evidence

- The HashMap-vs-trie-hard read results by miss rate are only in PNG charts
- One workload from one company; no hardware or rustc version given
- Production confirmation is based on 9 and 4 sampled stack traces
- BlueCat's competing fast_radix_trie crate benchmarked trie-hard 0.1 with criterion (README as of November 2026, hardware not stated) on the top one million domains reversed: looking up every entry took 355.59 ms with trie-hard against 669.68 ms for radix_trie and 451.81 ms for fast_radix_trie, while building the trie took 1.0870 s against 862.44 ms for radix_trie, which agrees with the README's fast-reads, slow-loading trade-off; HashMap was not in that lookup comparison.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> our original clear_internal_headers function runs in an average of 3.65µs
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> The runtime improves from 3.65µs to 1.53µs
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> Our first attempt used std::HashMap
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> trie-hard reduced the average runtime for clear_internal_headers to under a microsecond (0.93µs)
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> Hits within a trie are still O(L) , but that’s okay, because we are getting misses over 90% of the time.
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> Hashmap 9 / 1103 0.82 0.72 trie-hard 4 / 1171 0.34 0.43
>
> — [blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/](https://blog.cloudflare.com/pingora-saving-compute-1-percent-at-a-time/)

> As you can see, when miss rate gets above 50% the performance of trie-hard surpasses `std::HashMap` and improves as miss rates get higher.
>
> — [github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61…](https://github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61c8320a9ed2/README.md)

> | Trie Hard  | 11.92 ms                 | | Radix Trie | 3.49 ms                  |
>
> — [github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61…](https://github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61c8320a9ed2/README.md)

> | Item       | Time to load 15.5k words |
>
> — [github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61…](https://github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61c8320a9ed2/README.md)

> Here is a chart showing the time taken to read 10k entries from a map that consists of 119 entries
>
> — [github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61…](https://github.com/cloudflare/trie-hard/blob/a1687fe51410b2df9fc020e1fb0b61c8320a9ed2/README.md)

> domains trie insert comparison/TrieHard insert                         time:   [1.0824 s 1.0870 s 1.0919 s] domains trie insert comparison/radix_trie::Trie insert                         time:   [856.71 ms 862.44 ms 868.34 ms]
>
> — [github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae4256444…](https://github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae42564443682e78aa63df76e6241da12/README.md)

> get (times are for getting all 1 million entries)
>
> — [github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae4256444…](https://github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae42564443682e78aa63df76e6241da12/README.md)

> domains trie get comparison/TrieHard get*                         time:   [352.87 ms 355.59 ms 358.43 ms] domains trie get comparison/radix_trie::Trie get                         time:   [665.16 ms 669.68 ms 674.39 ms]
>
> — [github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae4256444…](https://github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae42564443682e78aa63df76e6241da12/README.md)

> trie-hard = "0.1.0"
>
> — [github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae4256444…](https://github.com/bluecatengineering/fast_radix_trie/blob/ede8572ae42564443682e78aa63df76e6241da12/Cargo.toml)

</details>
