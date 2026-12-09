# farmhash (pure-Rust port of Google FarmHash 1.1)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Pure-Rust FarmHash: about 3.6x faster than SipHash on dictionary words in its README, and 2.4x to 6x faster than std's DefaultHasher across sizes in a 2026 independent run.

| | |
|---|---|
| **Beats** | std's SipHasher (SipHash-2-4, the default in 2015) in the README; std's DefaultHasher (SipHash-1-3) in highway-rs's 2026 comparison |
| **Claimed result** | README, the 235887 words of a dictionary on Mac OSX: farmhash 0.06485s, fnv 0.12042s, siphash 0.23546s (about 3.6x faster than SipHash, ratio derived from page data). highway-rs criterion samples, farmhash::hash64 vs DefaultHasher per hash: 1.51 vs 6.26 ns at 1 byte, 1.27 vs 8.06 ns at 16 bytes, 19.05 vs 46.33 ns at 256 bytes and 2464 vs 10458 ns at 64 KiB, about 4.1x, 6.3x, 2.4x and 4.2x (all derived from page data) |
| **Workload** | README: hashing every word of /usr/share/dict/web2 (235,887 words). highway-rs: hashing a zeroed buffer of 1 byte to 64 KiB with farmhash::hash64 and with a fresh DefaultHasher (write then finish); the per-hash times are total sample time over total iterations from the published criterion CSV. |
| **Metric** | time (seconds for the dictionary; ns per hash) |
| **Hardware** | README: a Mac; highway-rs: not stated |
| **OS** | Mac OS X (README); not stated (highway-rs) |
| **Toolchain** | README: nightly #[bench]; highway-rs: RUSTFLAGS="-C target-cpu=native", lto = true, codegen-units = 1, criterion 0.8, rustc version not stated |
| **Measured** | 2026-07 |
| **Last commit** | 2016-03-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add farmhash |
| **Links** | [repository](https://github.com/seiflotfy/rust-farmhash) · [documentation](https://docs.rs/farmhash) · [benchmark](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv) |

## Verdict

The README's dictionary test has farmhash about 3.6x faster than SipHash and 1.9x faster than FNV. An independent 2026 run in highway-rs's comparison agrees: farmhash::hash64 beat DefaultHasher at every input size, by about 4x at 1 byte, 6x at 16 bytes, 2.4x at 256 bytes and 4x at 64 KiB. It is unkeyed, so the win is only for trusted keys, and the crate has not been updated since 2016.

**Why tier B:** Independent criterion data published by highway-rs with public benchmark code and flags (target-cpu=native, LTO), but no CPU or rustc version stated; the README's own figure is a 2015 first-party run with only the OS named.

## Use it when

- Hashing trusted byte strings with a one-shot function (farmhash::hash64 or hash32) where SipHash's DoS resistance is not needed
- You need FarmHash-compatible outputs, for example to match hashes computed by C++ or Go code

## Skip it when

- Keys can be chosen by an outside party: FarmHash is unkeyed
- You need a Hasher for HashMap that is streaming: the README warns FarmHasher gives different results when the same bytes arrive in chunks
- Choosing a fast hasher for new code: in the same highway-rs run ahash was faster than farmhash from 16 bytes up and t1ha from 64 bytes up, and maintained crates (foldhash, rustc-hash, rapidhash, gxhash) cover the same ground

## How it is fast

FarmHash, Google's successor to CityHash, reads the input 8 or more bytes at a time and mixes with multiplies, rotates and shifts in a few independent lanes, picking a code path by length (0 to 16, 17 to 32, 33 to 64 bytes, then 64-byte blocks). It has no key and no per-hasher state to initialize, where SipHash runs keyed compression rounds over every 8-byte word and a finalization.

## What it costs

- No HashDoS resistance
- Hasher interface is not streaming-consistent, so one-shot functions are the intended API

## Problems with the evidence

- The README benchmark dates from 2015 against SipHasher (SipHash-2-4); std has used SipHash-1-3 since Rust 1.13
- highway-rs publishes raw criterion samples, not per-hash times; the ns figures here are total sample time over total iterations
- highway-rs hashes buffers of zeros; DefaultHasher is constructed per hash, as a HashMap does
- Last release 1.1.5 in March 2016

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Port of Google's Farmhash version 1.1 to pure Rust
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> Tested on /usr/share/dict/web2 on Mac OSX
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> farmhash: required 0.06485s with 0/235887 collisions
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> fnv:      required 0.12042s with 1/235887 collisions
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> siphash:  required 0.23546s with 0/235887 collisions
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> Using the hasher interface will give you a different result if you write the same bytearray in chunks before calling finish.
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/README.md)

> dict_bench!(bench_dict_sip, hash_hashing, SipHasher::default());
>
> — [github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f27…](https://github.com/seiflotfy/rust-farmhash/blob/a2374a78c15bd949e7140954f278c1867c66e84e/benches/bench_web2dict.rs)

> group,function,value,throughput_num,throughput_type,sample_measured_value,unit,iteration_count
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

> 64bit,farmhash,1,1,bytes,976123.0,ns,657052
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

> 64bit,hashmap default,4,4,bytes,977035.0,ns,188750
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

> b.iter(|| farmhash::hash64(&data))
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> let mut hasher = DefaultHasher::new();
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> farmhash = "1"
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/Cargo.toml)

> (cd compare && cargo clean && RUSTFLAGS="-C target-cpu=native" cargo bench)
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

</details>
