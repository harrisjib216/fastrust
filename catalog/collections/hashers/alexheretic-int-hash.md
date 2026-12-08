# int_hash (pass-through integer hasher, every release yanked)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> Pass-through hasher for integer keys; 1.2-21.6x faster than SipHash in 2018 but tied with FxHash, so its author withdrew it and yanked every release.

| | |
|---|---|
| **Beats** | std HashMap's RandomState (SipHash-1-3) on the pre-hashbrown Robin Hood table (Rust of December 2018); also rustc-hash 1 (FxHasher), fnv, seahash and twox-hash |
| **Claimed result** | int_hash 0.2.0, HashMap with 100,000 keys per test on an Intel i5-4670K. Against Rust's default SipHash: random numbers 1.23-9.61x faster, natural numbers 3.82-21.6x, 32× table 1.59-4.94x; u64_rand::find_all 3,089,568 vs 1,349,341 ns/iter (x 2.29), u64_natural::find_all 3,119,084 vs 157,473 ns/iter (x 19.81). Against rustc-hash (FxHasher): random numbers 0.95-1.29x, natural numbers 1.26-2.15x, 32× table 0.94-1.28x; u64_rand::find_all 1,313,015 vs 1,349,341 ns/iter (x 0.97). |
| **Workload** | For each key set (random u8, u16, u32, usize and u64; sequential natural numbers; multiples of 32) and each hasher: insert_all inserts every key into a HashMap of default size, find_all looks every key up in a pre-filled map. Keys are read from files of 100,000 unique integers. |
| **Metric** | time (ns per iteration, libtest bench) |
| **Hardware** | Intel Core i5-4670K |
| **Toolchain** | nightly rustc with #![feature(test)] (cargo bench); version not stated; std HashMap of December 2018 (Robin Hood hashing, before hashbrown) |
| **Measured** | 2018-12-08 |
| **Last commit** | 2018-12-09 |
| **Platforms** | All Rust targets with std |
| **Install** | Not installable from crates.io: every version (0.1.0 to 0.2.1) is yanked |
| **Links** | [repository](https://github.com/alexheretic/int-hash) · [documentation](https://docs.rs/crate/int_hash/0.2.1) · [benchmark](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md) |

## Verdict

The README promised the fastest option for integer key hashmaps, and its 2018 table had it 1.23-9.61x faster than SipHash on random keys and up to 21.6x on sequential ones. Against FxHash, the hasher it falls back on for larger keys, it was 0.95-1.29x on random keys, a tie. The author then wrote that it does not clearly surpass fx-hash, recommended rustc-hash instead, and every release is now yanked.

**Why tier C:** First-party libtest benchmarks with public code and key files and the CPU named, but no rustc version beyond a nightly bench harness, from 2018, against a std table that has since been replaced.

## Skip it when

- Always: every release is yanked, and its author recommends rustc-hash, which tied it on random keys.
- On today's std HashMap (hashbrown since Rust 1.36), sequential small keys no longer get the Robin Hood table's benefit, and hashbrown takes its 7-bit tag from the top bits of the hash, which a pass-through hash of small integers leaves constant (not measured).

## How it is fast

For keys of up to 8 bytes the hasher just collects the bytes, and finish() returns them as a u64 XORed with a fixed constant: no multiply and no mixing rounds. Larger keys fall back to FxHasher. The big wins are on sequential integers, which then land in consecutive slots of the table, and against SipHash, which runs keyed mixing rounds on every key. On random keys a single multiply (FxHash) costs about the same.

## What it costs

- No mixing at all: keys that differ only in bits the table does not index by collide, and the hash is trivially predictable, so there is no DoS resistance.
- Keys over 8 bytes fall back to FxHasher, so it is no faster than rustc-hash for them.

## Problems with the evidence

- Measured in December 2018 against std's Robin Hood table with SipHash; since Rust 1.36 std's HashMap is hashbrown's SwissTable, so the SipHash ratios are not current.
- The report says it used the full 100,000-key sample, but the committed benchmark defaults to a 300-key sample, so a plain cargo bench does not reproduce the report.
- The largest ratios (up to 21.6x) are for sequential natural numbers, the best case for a pass-through hash; on random u64 keys it was 2.29x faster than SipHash on lookups and 1.29x on inserts.
- First-party; one machine; no independent run was found.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> This crate attempts to provide the **fastest option for integer key hashmaps** in the Rust language.
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> Rust default _aka **SipHash**_ | Random numbers | **1.23-9.61x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> Rust default _aka **SipHash**_ | Natural numbers | **3.82-21.6x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> Rust default _aka **SipHash**_ | 32× table | **1.59-4.94x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> `rustc-hash` _aka **fx**_ | Random numbers | **0.95-1.29x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> `rustc-hash` _aka **fx**_ | Natural numbers | **1.26-2.15x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> `rustc-hash` _aka **fx**_ | 32× table | **0.94-1.28x** faster
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/README.md)

> Results from a full 100,000 sample of various test integer key value collection, see `./benches`. The benchmark system used an Intel i5-4670K.
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> # HashMap Benchmark Report (2018-12-08)
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> u64_rand::find_all              3,089,568             1,349,341           -1,740,227  -56.33%   x 2.29
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> u64_rand::insert_all            6,068,173             4,719,502           -1,348,671  -22.23%   x 1.29
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> u64_natural::find_all           3,119,084             157,473             -2,961,611  -94.95%  x 19.81
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> u64_rand::find_all              1,313,015            1,349,341               36,326    2.77%   x 0.97
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/bench_report.md)

> NativeEndian::read_u64(data).bitxor(0xe26a_f83e_0dff_34cc)
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/src/lib.rs)

> const BENCH_MAP_SIZE: usize = 300; // 100_000;
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/benches/map.rs)

> #![feature(test)]
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/benches/map.rs)

> version = "0.2.0"
>
> — [github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc4…](https://github.com/alexheretic/int-hash/blob/a50d7290f78ba6b9680dec8bae8bc462d05a16ea/Cargo.toml)

> While the function's performance does seem superior for 64-bit data in benchmarks, it does _not_ clearly surpass fx-hash and seems to be more volatile in practice.
>
> — [github.com/alexheretic/int-hash/blob/07691d25bd2e8c8a609d0ef1cf0745…](https://github.com/alexheretic/int-hash/blob/07691d25bd2e8c8a609d0ef1cf0745484b1f976a/README.md)

> Because of this I would recommend the [rustc-hash](https://github.com/rust-lang/rustc-hash) crate for integer hash maps & sets.
>
> — [github.com/alexheretic/int-hash/blob/07691d25bd2e8c8a609d0ef1cf0745…](https://github.com/alexheretic/int-hash/blob/07691d25bd2e8c8a609d0ef1cf0745484b1f976a/README.md)

> int_hash-0.2.1 has been yanked.
>
> — [docs.rs/crate/int_hash/0.2.1](https://docs.rs/crate/int_hash/0.2.1)

</details>
