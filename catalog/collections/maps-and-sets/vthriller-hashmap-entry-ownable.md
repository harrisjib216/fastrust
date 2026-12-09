# hashmap-entry-ownable

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Entry API that takes borrowed keys and allocates only on insert, 1.4-2x faster than HashMap::entry(key.to_string()) in 2019.

| | |
|---|---|
| **Beats** | HashMap::entry(key.to_string()) and get_mut-then-insert on std HashMap and hashbrown |
| **Claimed result** | std HashMap: entry_ownable 1,586,380 vs entry 2,162,452 vs get_or_insert 2,310,910 ns/iter (1 pass); 5,631,416 vs 11,278,344 vs 6,602,424 (8 passes). hashbrown: 3,749,296 vs 8,350,365 vs 3,837,979 (8 passes) |
| **Workload** | Count occurrences of about 8,000 13-character &str keys in a HashMap<String, _>, repeating the key set 1, 2, 4 or 8 times |
| **Metric** | time per iteration (ns) |
| **Toolchain** | nightly Rust (#[bench], hash_raw_entry feature) |
| **Measured** | 2019-03 |
| **Last commit** | 2019-03-21 |
| **Platforms** | Nightly Rust for std HashMap; hashbrown 0.1 otherwise |
| **Install** | cargo add hashmap-entry-ownable |
| **Links** | [repository](https://github.com/vthriller/hashmap-entry-ownable) · [documentation](https://docs.rs/crate/hashmap-entry-ownable) · [benchmark](https://github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa38d8c3bb24c7297fdd35f/README.md) |

## Verdict

Counting about 8,000 distinct string keys seen once, entry_ownable took 1,586,380 ns/iter against 2,162,452 for std's entry() (1.4x, derived from page data), and with keys repeated 8 times 5,631,416 against 11,278,344 (2.0x); against get_mut-then-insert the gain was 1.17-1.46x, and on hashbrown with 8 passes only 1.02x. The crate is built on the raw-entry API: std's unstable hash_raw_entry has been removed from nightly, and the hashbrown support targets hashbrown 0.1. hashbrown's own entry_ref now does the same job, so the crate is obsolete.

**Why tier C:** First-party #[bench] results with the bench code in the repository; hardware and toolchain aren't stated.

## Use it when

- Never for new code: use hashbrown's HashMap::entry_ref

## Skip it when

- You are on stable Rust or a current nightly, where std's raw-entry API no longer exists
- You use a current hashbrown, which has entry_ref

## How it is fast

It hashes the borrowed key once, looks it up through raw_entry_mut().from_key_hashed_nocheck, and converts it to an owned String only when the slot is vacant, so repeated keys never allocate and new keys are hashed once instead of twice.

## What it costs

- Entry::key() and matching on Occupied/Vacant aren't supported

## Problems with the evidence

- Std support depends on the hash_raw_entry nightly feature, since removed
- hashbrown support pinned to hashbrown 0.1
- Hardware and toolchain not stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> test silly_bench::entry_1         ... bench:   2,162,452 ns/iter (+/- 17,586) test silly_bench::get_or_insert_1 ... bench:   2,310,910 ns/iter (+/- 7,183) test silly_bench::entry_ownable_1 ... bench:   1,586,380 ns/iter (+/- 7,156)
>
> — [github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa…](https://github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa38d8c3bb24c7297fdd35f/README.md)

> test silly_bench::entry_8         ... bench:  11,278,344 ns/iter (+/- 82,014) test silly_bench::get_or_insert_8 ... bench:   6,602,424 ns/iter (+/- 33,360) test silly_bench::entry_ownable_8 ... bench:   5,631,416 ns/iter (+/- 54,613)
>
> — [github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa…](https://github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa38d8c3bb24c7297fdd35f/README.md)

> test silly_bench::entry_8         ... bench:   8,350,365 ns/iter (+/- 39,678) test silly_bench::get_or_insert_8 ... bench:   3,837,979 ns/iter (+/- 20,885) test silly_bench::entry_ownable_8 ... bench:   3,749,296 ns/iter (+/- 5,678)
>
> — [github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa…](https://github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa38d8c3bb24c7297fdd35f/README.md)

> For `std::collections::HashMap`, nightly version of Rust is required, along with the crate feature `nightly`.
>
> — [github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa…](https://github.com/vthriller/hashmap-entry-ownable/blob/a95c3250269b208eafa38d8c3bb24c7297fdd35f/README.md)

</details>
