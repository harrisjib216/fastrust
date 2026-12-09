# NoProto (no_proto, mutable zero-copy serialization format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Schema-at-runtime binary format that edits fields in place: 2.3x bincode and about 24x serde_json on a one-field update, but 4.9x slower than bincode to encode or fully decode.

| | |
|---|---|
| **Beats** | serde_json and bincode 1.3 through serde (plus flatbuffers, prost/protobuf, MessagePack, BSON and Avro in the same table) |
| **Claimed result** | 'between 50x - 300x faster than other dynamic formats' for read-update-write; table (ops/ms): Update 1 no_proto 9524 vs bincode 4115, flatbuffers 2532, serde_json 403, avro-rs 40; Encode 1393 vs bincode 6757 and serde_json 938; Decode All 1883 vs bincode 9259 and serde_json 646. update vs serde_json works out to about 24x, not 50x (derived from page data) |
| **Workload** | The flatbuffers benchmark object (a list of structs with strings, floats and nested structs): encode, decode all fields, decode one field, and decode-update-reencode one string field, 1,000,000 loops each |
| **Metric** | Operations per millisecond (higher is better) |
| **Measured** | 2021-02 |
| **Last commit** | 2026-04-28 |
| **Platforms** | Any Rust target; no_std supported |
| **Install** | cargo add no_proto |
| **Links** | [repository](https://github.com/only-cliches/NoProto) · [documentation](https://docs.rs/no_proto) · [benchmark](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md) |

## Verdict

The author's table backs the narrow claim: changing one field in place runs 9524 ops/ms against 4115 for bincode, 2532 for flatbuffers and 403 for serde_json, because NoProto edits the buffer without deserializing it. The headline '50x - 300x faster than other dynamic formats' only holds against Avro and BSON; against serde_json and the json crate the table gives about 22-24x. NoProto is also 4.9x slower than bincode to encode (1393 vs 6757 ops/ms) and 4.9x slower to decode all fields (1883 vs 9259). The serde_json side is handicapped: it parses with from_reader, the slow path, into owned Strings and copies the output string into a Vec. Hardware is not stated, and the Rust crate has been frozen at 0.9.60 since 2021.

**Why tier C:** First-party loop-and-SystemTime harness in the repository, no hardware or toolchain stated, single run per format.

## Use it when

- A database-like read-modify-write loop on buffers whose schema is only known at runtime
- You need byte-wise sortable keys from the same format

## Skip it when

- Encode or full decode dominates: bincode, postcard or rkyv are several times faster in the same table
- You need an actively developed Rust implementation

## How it is fast

Values live at pointer-addressed offsets inside the buffer, so reading one field or overwriting one value touches only that region instead of deserializing and re-serializing the whole object; strings are read zero-copy from the buffer.

## What it costs

- Buffers are larger than bincode or protobuf (308 vs 163 and 154 bytes here)
- Schemas are parsed at runtime, so there is no compile-time type checking

## Problems with the evidence

- '50x - 300x' holds only against Avro and BSON in the README's own table; JSON is about 22-24x
- serde_json is benchmarked through from_reader into owned Strings with an extra output copy, which understates it
- Updates in place leave dead space unless the buffer is compacted; the benchmark's compact() call is commented out
- No hardware, toolchain or repetition count beyond one loop of 1,000,000 per cell; numbers from early 2021 dependency versions (bincode 1.3, serde_json 1.0.61, rkyv 0.3)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> It can do the common database read -> update -> write operation between 50x - 300x faster than other dynamic formats.
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |        [no_proto](https://crates.io/crates/no_proto)       |    1393 |       1883 |    55556 |     9524 |          308 |         198 |
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |         [avro-rs](https://crates.io/crates/avro-rs)        |     156 |         57 |       56 |       40 |          702 |         337 |
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |      [serde_json](https://crates.io/crates/serde_json)     |     938 |        646 |      644 |      403 |          446 |         198 |
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |     [flatbuffers](https://crates.io/crates/flatbuffers)    |    3165 |      16393 |   250000 |     2532 |          264 |         181 |
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |         [bincode](https://crates.io/crates/bincode)        |    6757 |       9259 |    10000 |     4115 |          163 |         129 |
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> **Legend**: Ops / Millisecond, higher is better
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> let mut decoded: FooBarContainer = serde_json::from_reader(&buffer[..]).unwrap();
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/bench/src/run_bench_serde_json.rs)

> // new_buff.compact(None)?;
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/bench/src/run_bench_no_proto.rs)

> The stable Rust implementation is pinned to `no_proto` `0.9.60`.
>
> — [github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebb…](https://github.com/only-cliches/NoProto/blob/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

</details>
