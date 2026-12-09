# simdnbt (Minecraft NBT decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A tape-based NBT decoder borrowed from simdjson's design that reads Minecraft NBT 5x (owned) to 27x (borrowed, lazily validated) faster than fastnbt.

| | |
|---|---|
| **Beats** | fastnbt 2.5 (the most-downloaded NBT crate, serde-based) decoding into fastnbt::Value, plus hematite-nbt, valence_nbt and the author's earlier azalea-nbt |
| **Claimed result** | Decoding complex_player.dat: simdnbt::borrow 4.3000 GiB/s, ussr_nbt::borrow 1.2167 GiB/s, simdnbt::owned 828.09 MiB/s, azalea_nbt 328.62 MiB/s, valence_nbt 275.88 MiB/s, hematite_nbt 161.77 MiB/s, fastnbt 160.98 MiB/s. Writing: simdnbt::owned 2.6633 GiB/s, azalea_nbt 2.1755 GiB/s, graphite_binary 1.8010 GiB/s. Borrowed decoding is about 27x fastnbt and owned about 5.1x (derived from page data). |
| **Workload** | Decoding and encoding one gunzipped Minecraft player file (complex_player.dat) in memory |
| **Metric** | throughput |
| **Toolchain** | Nightly Rust (portable_simd, allocator_api) |
| **Measured** | 2025-03-15 |
| **Last commit** | 2026-09-30 |
| **Platforms** | Any target nightly Rust supports |
| **Install** | cargo add simdnbt (nightly toolchain) |
| **Links** | [repository](https://github.com/azalea-rs/simdnbt) · [documentation](https://docs.rs/simdnbt) · [benchmark](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md) |

## Verdict

Decoding complex_player.dat, the borrowed decoder reaches 4.3 GiB/s and the owned one 828 MiB/s against 161 MiB/s for fastnbt, about 27x and 5x, and simdnbt also writes fastest. The authors flag that the borrowed path skips MUTF-8 and array decoding that other crates do, so the owned figure is the fairer comparison. One file, no hardware, nightly only.

**Why tier C:** First-party criterion comparison (benches/compare.rs) in the repository, with no CPU, OS or nightly version stated.

## Use it when

- Minecraft servers, proxies or tools that decode lots of NBT (chunks, items, player data)
- You only read a few fields from each blob, where the lazy borrowed tape pays off most

## Skip it when

- You need stable Rust
- You need serde deserialization into your own types (only experimental Serialize support)
- Compounds with many keys looked up repeatedly, since lookups are linear

## How it is fast

Parsing builds a simdjson-style tape that borrows from the input; strings stay as raw MUTF-8 and integer arrays stay big-endian until accessed, with SIMD used to byte-swap arrays and to check for plain ASCII; compounds are left unsorted and searched linearly.

## What it costs

- Nightly-only
- Borrowed results keep the input buffer alive

## Problems with the evidence

- The authors call the comparison somewhat unfair: the borrowed decoder skips MUTF-8 and integer-array decoding that other crates perform
- One input file; no hardware or toolchain version
- The predecessor azalea-nbt claimed to be about twice as fast as Graphite NBT, but this table shows them level (328.62 vs 333.47 MiB/s)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | [simdnbt::borrow](https://docs.rs/simdnbt/latest/simdnbt/borrow/index.html)    | 4.3000 GiB/s | | [ussr_nbt::borrow](https://docs.rs/ussr-nbt/latest/ussr_nbt/borrow/index.html) | 1.2167 GiB/s | | [simdnbt::owned](https://docs.rs/simdnbt/latest/simdnbt/owned/index.html)      | 828.09 MiB/s |
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> | [graphite_binary](https://docs.rs/graphite_binary/latest/graphite_binary/)     | 333.47 MiB/s | | [azalea_nbt](https://docs.rs/azalea-nbt/latest/azalea_nbt/)                    | 328.62 MiB/s | | [valence_nbt](https://docs.rs/valence_nbt/latest/valence_nbt/)                 | 275.88 MiB/s |
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> | [hematite_nbt](https://docs.rs/hematite-nbt/latest/nbt/)                       | 161.77 MiB/s | | [fastnbt](https://docs.rs/fastnbt/latest/fastnbt/)                             | 160.98 MiB/s |
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> | simdnbt::owned  | 2.6633 GiB/s | | simdnbt::borrow | 2.4228 GiB/s | | azalea_nbt      | 2.1755 GiB/s | | graphite_binary | 1.8010 GiB/s |
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> Note that the benchmark is somewhat unfair, since Simdnbt takes a few shortcuts that other libraries don't.
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> - it doesn't validate/decode MUTF-8 strings or integer arrays while parsing.
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/README.md)

> fastnbt = "2.5.0"
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/Cargo.toml)

> #![feature(portable_simd)]
>
> — [github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d…](https://github.com/azalea-rs/simdnbt/blob/4d426efe074701bebec94b611ae90a78d07a11c3/simdnbt/src/lib.rs)

> At the time of writing, Azalea NBT is the fastest NBT decoder (approximately twice as fast as Graphite NBT, the second fastest)
>
> — [docs.rs/azalea-nbt/0.8.0/azalea_nbt/](https://docs.rs/azalea-nbt/0.8.0/azalea_nbt/)

</details>
