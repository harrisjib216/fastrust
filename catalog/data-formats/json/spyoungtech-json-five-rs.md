# json-five (JSON5 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Round-tripping JSON5 parser that was 3x to 20x faster than json5 0.4.1, but the rewritten json5 1.x now parses about 2.1x faster than it.

| | |
|---|---|
| **Beats** | The json5 crate 0.4.1 (callum-oakley/json5-rs, the pest-based release current at the time), parsing into serde_json::Value and (de)serializing structs; json5 has since been rewritten as 1.x |
| **Claimed result** | json-five README, json_five vs json5 0.4.1 vs serde_json: big (25MB) 580.31 ms vs 3.0861 s vs 150.39 ms; medium-ascii (5MB) 199.88 ms vs 706.94 ms vs 59.008 ms; deserialize (size 1000000) 674.13ms vs 9.5758s; serialize (size 1000000) 245.26ms vs 4.6211s, summarised as 3-4x in typical scenarios and up to 20x in synthetic tests. json5 1.x README, throughput into serde_json::Value on small, medium and large inputs: json5-rs 227.47, 220.99 and 224.51 MiB/s vs json-five-rs 105.36, 107.08 and 106.45 MiB/s; that makes the rewritten json5 2.06x to 2.16x faster than json-five, and json-five 3.5x to 5.3x faster than json5 0.4.1 on the two real files in its own table (derived from page data). |
| **Workload** | json-five's table: criterion benches parsing a 25 MB JSON file (json-iterator test data), a 5 MB ASCII file and small synthetic documents into serde_json::Value, plus struct (de)serialization at sizes 10 to 1,000,000. json5's table: criterion parse of small, medium and large JSON5 files into serde_json::Value. |
| **Metric** | time per parse (criterion) and throughput (MiB/s) |
| **Hardware** | Intel Core i9-10900K (json-five's table); json5's table: the author's machine, unstated |
| **OS** | Windows (json-five's table) |
| **Toolchain** | rustc 1.83.0, criterion 0.5, cargo bench (json-five's table) |
| **Measured** | 2025-02 |
| **Last commit** | 2026-05-13 |
| **Platforms** | Any Rust target; edition 2024; serde support is an optional default feature |
| **Install** | cargo add json-five |
| **Links** | [repository](https://github.com/spyoungtech/json-five-rs) · [documentation](https://docs.rs/json-five) · [benchmark](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md) |

## Verdict

The 3x to 20x lead was measured against json5 0.4.1. json5 has since been rewritten (1.x, no pest dependency), and its December 2025 README benchmark, which includes json-five 0.3, has json5 parsing about 2.1x faster than json-five on all three inputs. The claim no longer holds against the current version of the crate it was measured against.

**Why tier C:** json-five's own table is reproducible (criterion benches in the repo, i9-10900K, Windows, rustc 1.83.0) but compares an old json5; the newer counter-measurement is json5's first-party criterion run on an unstated machine.

## Use it when

- You need to edit JSON5 while keeping comments, formatting and token positions (round-tripping), which json5 does not offer
- You are stuck on json5 0.4.x and cannot upgrade

## Skip it when

- You only deserialize JSON5 config into structs: json5 1.x is faster by its own benchmark and is the more used crate
- Your input is plain JSON: serde_json was 2x to 5x faster than json-five in every row of json-five's own table

## How it is fast

A hand-written tokenizer and parser with a zero-copy model (borrowing from the input), compared with the pest PEG grammar that json5 0.4 used; json5 1.x replaced pest with its own hand-written char-based parser and overtook it.

## What it costs

- Keeping round-trip information costs time compared with a parser that only builds values
- Smaller user base than json5

## Problems with the evidence

- The baseline is json5 0.4.1; json5 was rewritten in 1.x (released from 2025 onward) and the table was never updated (the README says it won't be unless significant changes happen)
- The newer json5 benchmark is first-party to json5 and gives no hardware or toolchain
- The json-five README describes itself as very early, with breaking changes possible even in patch releases

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Notwithstanding the general caveats of benchmarks, in initial testing, `json_five` definitively outperforms `json5-rs`. In typical scenarios observations have been 3-4x performance, and up to 20x faster in some synthetic tests.
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md)

> These benchmarks were run on Windows on an i9-10900K with rustc 1.83.0 (90b35a623 2024-11-26). This table won't be updated unless significant changes happen.
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md)

> | test                       | json_five | json5     | serde_json | |----------------------------|-----------|-----------|------------| | big (25MB)                 | 580.31 ms | 3.0861 s  | 150.39 ms  | | medium-ascii (5MB)         | 199.88 ms | 706.94 ms | 59.008 ms  |
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md)

> | deserialize (size 1000000) | 674.13ms  | 9.5758s   | 119.03ms   |
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md)

> | serialize (size 1000000)   | 245.26ms  | 4.6211s   | 115.84ms   |
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/README.md)

> json5 = "0.4.1"
>
> — [github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d…](https://github.com/spyoungtech/json-five-rs/blob/650be6a39503371b2ea5bbc69d635f79ba977241/Cargo.toml)

> There's a [criterion][] benchmark in benches comparing performance against [serde-rs/json][], [spyoungtech/json-five-rs][], and [google/serde_json5][] (which is based on a fork of an earlier version of this library). Throughput on my machine at the time of writing is summarised below. Higher is better.
>
> — [github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0b…](https://github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0ba23a2d66d817/README.md)

> | crate                    | small        | medium       | large        | |--------------------------|--------------|--------------|--------------| | serde-rs/json            | 513.51 MiB/s | 519.16 MiB/s | 511.84 MiB/s | | callum-oakley/json5-rs   | 227.47 MiB/s | 220.99 MiB/s | 224.51 MiB/s | | spyoungtech/json-five-rs | 105.36 MiB/s | 107.08 MiB/s | 106.45 MiB/s |
>
> — [github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0b…](https://github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0ba23a2d66d817/README.md)

> json-five = "0.3.0"
>
> — [github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0b…](https://github.com/callum-oakley/json5-rs/blob/a045305b1b4db98ab0d397928d0ba23a2d66d817/Cargo.toml)

</details>
