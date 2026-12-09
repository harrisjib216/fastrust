# serde_avro_fast

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Serde-native Avro (de)serializer that skips apache-avro's Value step; 11x to 20x faster decoding in its author's 2023 benchmark.

| | |
|---|---|
| **Beats** | apache-avro (the Apache Avro project's Rust crate), deserializing with from_avro_datum into its Value type and then from_value into a struct with owned Strings; the 2023 numbers used apache-avro from the Avro git repository |
| **Claimed result** | Deserialize one Avro datum: small record apache_avro 387.04 ns vs serde_avro_fast 19.388 ns (x20 improvement); big record 1.8652 µs vs 166.92 ns (x11 improvement); the README sums this up as >10x more performant |
| **Workload** | Decode a single Avro datum into a struct: a one-string-field record (small) and a user record with four strings, an int and a nested five-string address record (big) |
| **Metric** | time per datum (Criterion median) |
| **Measured** | 2023-03 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add serde_avro_fast |
| **Links** | [repository](https://github.com/Ten0/serde_avro_fast) · [documentation](https://docs.rs/serde_avro_fast) · [benchmark](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/README.md) |

## Verdict

The author's Criterion run shows 19.388 ns against 387.04 ns on a one-field record and 166.92 ns against 1.8652 µs on a nested record (20x and 11x), and the bench code is public. The numbers date from March 2023 against apache-avro's development head of that time, with no hardware stated, and part of the gap is the design difference itself: serde_avro_fast borrows &str from the input while apache-avro builds a Value tree and allocates Strings.

**Why tier C:** First-party Criterion benchmark with public code, but no hardware, OS or rustc version, and not rerun since the README was written in 2023.

## Use it when

- You decode Avro into known Rust structs, especially with borrowed &str fields
- You read Avro object container files at volume

## Skip it when

- You rely on apache-avro's Value API or reader-schema resolution, which serde_avro_fast removes
- You need an Apache-project crate

## How it is fast

Deserialization goes straight from Avro bytes into the target type through serde, with no intermediate Value tree, and strings and bytes can borrow from the input slice. The schema is pre-computed into a self-referential graph so it can be walked without lookups during (de)serialization.

## What it costs

- No reader-schema concept; schema evolution relies on serde type hints and the writer schema
- No dynamic Value type

## Problems with the evidence

- Numbers are from the README written in March 2023 and were not rerun; apache-avro has had several releases since (the bench now pins 0.17)
- The fast side deserializes into &str fields borrowed from the input while the apache-avro side allocates String fields
- No hardware or toolchain is given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> It is consequently >10x more performant (cf benchmarks):
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/README.md)

> apache_avro/small       time:   [386.57 ns 387.04 ns 387.52 ns] serde_avro_fast/small   time:   [19.367 ns 19.388 ns 19.413 ns] <- x20 improvement  apache_avro/big         time:   [1.8618 µs 1.8652 µs 1.8701 µs] serde_avro_fast/big     time:   [165.87 ns 166.92 ns 168.09 ns] <- x11 improvement
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/README.md)

> `Value` is removed. Deserialization is a one-step process, which is fully serde-integrated, and leverages its zero-copy features. The output struct can now borrow from the source slice.
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/README.md)

> let value = apache_avro::from_avro_datum(&schema, &mut &*datum, None).unwrap(); 				apache_avro::from_value::<SmallStructApache>(&value).unwrap()
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/benches/single.rs)

> struct SmallStruct<'a> { 	field: &'a str, }
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/benches/single.rs)

> apache-avro = { version = "0.17"
>
> — [github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987…](https://github.com/Ten0/serde_avro_fast/blob/94e91b146ebb7e3f2c86bddf018987a5a4f92aa0/serde_avro_fast/Cargo.toml)

</details>
