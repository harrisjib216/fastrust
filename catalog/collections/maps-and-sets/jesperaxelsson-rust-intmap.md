# intmap (IntMap, hash map for integer keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Integer-key hash map with a multiply-by-prime hash; 3.5x faster than std HashMap's SipHash on u64 lookups, level with hashbrown, and 1.5x slower when grown from empty.

| | |
|---|---|
| **Beats** | std::collections::HashMap<u64, u64> with its default SipHash-1-3 hasher; the same run also has hashbrown 0.15 (foldhash), AHashMap and std's HashMap with a pass-through hasher |
| **Claimed result** | Median time for the whole loop, random u64 keys, AMD Ryzen 9 3900X: contains_key for every key, IntMap 35.47 µs vs std HashMap 124.3 µs, hashbrown 35.93 µs, AHashMap 29.73 µs, std HashMap with a pass-through hasher 17.62 µs; insert into a pre-sized map, IntMap 65.54 µs vs std 222.8 µs, hashbrown 88.73 µs, pass-through 95.23 µs; insert without reserving capacity, IntMap 752.6 µs vs std 495 µs, hashbrown 214.2 µs, pass-through 161.7 µs. IntMap is about 3.5x faster than std on lookups and 3.4x on pre-sized inserts, but 1.5x slower than std and 3.5x slower than hashbrown when growing from empty (derived from page data). |
| **Workload** | divan benchmarks over 10 000 random u64 keys (fixed seed, sorted and deduplicated) used as both key and value: contains_key for every key in a filled map; insert every key into a map created with capacity and cleared between iterations; insert every key into a fresh map with no reserved capacity. 100 samples per benchmark. |
| **Metric** | time per loop (divan median) |
| **Hardware** | AMD Ryzen 9 3900X |
| **OS** | Manjaro Linux (kernel 6.6.40) |
| **Toolchain** | cargo bench in integration_tests (divan 0.1, hashbrown 0.15.2, ahash 0.8.11); rustc version and flags not stated |
| **Measured** | 2025-04-11 |
| **Last commit** | 2025-10-26 |
| **Platforms** | All Rust targets with std; MSRV 1.58 |
| **Install** | cargo add intmap |
| **Links** | [repository](https://github.com/JesperAxelsson/rust-intmap) · [documentation](https://docs.rs/intmap) · [benchmark](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md) |

## Verdict

Against std's HashMap with SipHash the README's table holds: lookups 3.5x and pre-sized inserts 3.4x faster. But the lead is the hasher, not the map: in the same run hashbrown with foldhash was level on lookups, AHashMap faster, and std's HashMap with a pass-through hasher twice as fast, and when the map grows from empty IntMap was the slowest map measured, 1.5x slower than std and 3.5x slower than hashbrown.

**Why tier C:** First-party divan medians with public benchmark code and the CPU and OS named, but no rustc version, one table only, and random u64 keys only.

## Use it when

- Trusted integer keys with a size you know up front (IntMap::with_capacity), where you want an integer-only map without picking a hasher.
- You already depend on it: on random u64 keys it is as fast as hashbrown for lookups and faster than std's HashMap with SipHash.

## Skip it when

- The map grows from empty: inserts without reserved capacity were 1.5x slower than std's HashMap and 3.5x slower than hashbrown.
- Keys can be chosen by an outside party: the README warns that no effort is made against DoS attacks.
- Keys share their low bits (multiples of a power of two, aligned addresses, IDs with a fixed low tag): the bucket index uses only the low bits of key times prime, which depend only on the key's low bits, so such keys pile into a few buckets.
- You can use hashbrown or std's HashMap with foldhash, FxHash or ahash, which matched or beat it in the same run.

## How it is fast

IntMap hashes a key with one multiplication by a large prime and masks off the low bits to pick one of a power-of-two number of buckets, so there is no SipHash and no hasher state. That is where its lead over std's HashMap comes from: std's SwissTable with a cheap hasher (hashbrown's foldhash, ahash, or a pass-through hasher) matches or beats it. Each bucket is its own Vec of key-value pairs and the table doubles once it is more than 90.9% full; a resize builds a new Vec for every bucket and pushes every entry again, which is why growing from empty is slow.

## What it costs

- Separate chaining with one heap Vec per bucket: more allocations and pointer chasing than an open-addressing table, and slow resizes.
- Unseeded, deterministic hash with no DoS resistance.
- Integer keys only (types implementing IntKey: u8 to u128, i8 to i128 and newtypes over them).

## Problems with the evidence

- First-party table from April 2025 (intmap 3.1.0); the hardware sentence above it was written in July 2024 for an earlier table, and no rustc version is given.
- Only random u64 keys are measured; sequential, clustered and adversarial keys, where the low-bits index matters, are not.
- The std baseline uses SipHash-1-3, so most of the 3.5x is the hasher; FxHashMap benchmarks were added to the suite in April 2025 but are not in the README table.
- Insert timings spread widely within a run (IntMap pre-sized insert 64.91 µs fastest, 208.8 µs slowest), so the medians are the only stable figures.
- Independent: the README of inttable 0.1.0 (July 2024, a competing hash-free u64 map by another author) ran libtest benchmarks on an Intel i7-10610U with 10,000 random keys against intmap 2.x and std's HashMap with its default hasher: intmap was about 1.8x faster on lookups (75.2 vs 137.4 µs) and 1.9x faster on pre-sized inserts (90.0 vs 171.8 µs), but 2.2x slower when growing from empty (867.5 vs 400.8 µs), the same pattern as the first-party table (derived from page data).

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-10</summary>

> Benchmarks were performed on an AMD Ryzen 9 3900X running Manjaro with kernel version 6.6.40.
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> Performance of 10 000 elements compared to some other common hash tables:
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> basic_bench                              fastest       │ slowest       │ median        │ mean          │ samples │ iters
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_get_ahash                         29.57 µs      │ 38.53 µs      │ 29.73 µs      │ 29.88 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_get_brown                         35.66 µs      │ 47.53 µs      │ 35.93 µs      │ 36.24 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_get_built_in                      123.4 µs      │ 133.7 µs      │ 124.3 µs      │ 124.6 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_get_intmap                        34.42 µs      │ 54.78 µs      │ 35.47 µs      │ 36.19 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_get_no_op                         17.38 µs      │ 20.38 µs      │ 17.62 µs      │ 17.7 µs       │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_brown                      61.57 µs      │ 103 µs        │ 88.73 µs      │ 85.99 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_built_in                   170.3 µs      │ 231.5 µs      │ 222.8 µs      │ 220.1 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_intmap                     64.91 µs      │ 208.8 µs      │ 65.54 µs      │ 67.49 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_no_op                      54.26 µs      │ 102.2 µs      │ 95.23 µs      │ 93.72 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_without_capacity_brown     159.3 µs      │ 223.3 µs      │ 214.2 µs      │ 210.8 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_without_capacity_built_in  387.2 µs      │ 521.5 µs      │ 495 µs        │ 487.5 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_without_capacity_intmap    744.4 µs      │ 772.3 µs      │ 752.6 µs      │ 753.8 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> ├─ u64_insert_without_capacity_no_op     160.3 µs      │ 178 µs        │ 161.7 µs      │ 164.9 µs      │ 100     │ 100
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> Be aware that no effort is made against DoS attacks.
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> I use a specialized hash function for integers which multiplies the key with their largest prime.
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/README.md)

> let mut map: HashMap<u64, u64> = HashMap::with_capacity(data.len());
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/integration_tests/benchmark/benches/basic_bench.rs)

> vec.push(rng.gen::<u64>());
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/integration_tests/benchmark/benches/basic_bench.rs)

> fn write_u64(&mut self, i: u64) { self.0 = i; }
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/integration_tests/benchmark/benches/basic_bench.rs)

> hashbrown = "0.15.2"
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/integration_tests/benchmark/Cargo.toml)

> (hash as usize) & mod_mask
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/src/int.rs)

> load_factor: 909, // 90.9%
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/src/lib.rs)

> let mut vec: Vec<Vec<(K, V)>> = (0..new_lim).map(|_| Vec::new()).collect();
>
> — [github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6…](https://github.com/JesperAxelsson/rust-intmap/blob/0b5c211f9b356c060c5b8ca6ad05d7eb51348348/src/lib.rs)

> On an Intel(R) Core(TM) i7-10610U(c) CPU(SM) benchmarks give:
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_get_built_in                     ... bench:     137,371.43 ns/iter (+/- 9,054.12)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_get_intmap                       ... bench:      75,162.35 ns/iter (+/- 6,712.48)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_insert_built_in                  ... bench:     171,752.70 ns/iter (+/- 1,718.64)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_insert_intmap                    ... bench:      89,994.67 ns/iter (+/- 7,028.86)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_insert_without_capacity_built_in ... bench:     400,817.85 ns/iter (+/- 3,907.70)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> test tests::u64_insert_without_capacity_intmap   ... bench:     867,470.10 ns/iter (+/- 40,745.32)
>
> — [docs.rs/crate/inttable/0.1.0/source/README.md](https://docs.rs/crate/inttable/0.1.0/source/README.md)

> intmap = "2"
>
> — [docs.rs/crate/inttable/0.1.0/source/Cargo.toml.orig](https://docs.rs/crate/inttable/0.1.0/source/Cargo.toml.orig)

</details>
