# actson (push-based, non-blocking JSON parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> An event-based JSON parser for non-blocking I/O; it beats serde_json on multi-GB GeoJSON, but by 1.18x-1.25x against serde_json's own streaming mode, not the 1.8x-3.3x against Value.

| | |
|---|---|
| **Beats** | serde_json 1.0.114 reading through a BufReader with from_reader: into serde_json::Value, into GeoJSON structs, and through a custom streaming Deserializer that visits one Feature at a time |
| **Claimed result** | Mean time on California.geojson, the largest file: actson BufReader 12.257 s, actson Tokio 15.718 s, actson Tokio two tasks 13.625 s; serde_json Value 40.727 s, struct 17.950 s, custom streaming deserializer 15.345 s. On Alaska.geojson, the smallest: actson BufReader 0.11299 s; serde_json Value 0.20290 s, struct 0.14896 s, custom deserializer 0.13297 s. Across the nine files actson BufReader is 1.18x-1.25x faster than the streaming serde_json deserializer, 1.32x-1.46x faster than struct deserialization and 1.80x-3.32x faster than parsing into Value; single-task actson on Tokio is 0.4% faster to 9.8% slower than the streaming deserializer (derived from page data) |
| **Workload** | Microsoft US building-footprint GeoJSON files for nine states, 31 MB to 3.6 GB, each a single FeatureCollection, parsed from disk start to finish; actson reads every field name, string, integer and float as an event and discards it, the serde_json variants deserialize Features (type strings, nested coordinate vectors and a HashMap of untagged string-or-integer properties). Each run is a separate process; hyperfine with 3 warm-ups and 5 runs. |
| **Metric** | time |
| **Hardware** | MacBook Pro 16" 2023, Apple M3 Pro, 36 GB RAM |
| **Toolchain** | cargo b -r (default release profile); actson 0.5.0, serde_json 1.0.114; rustc version not stated |
| **Measured** | 2024-03-13 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target (safe Rust, no SIMD); optional Tokio feeder |
| **Install** | cargo add actson (features = ["tokio"] for the async feeder) |
| **Links** | [repository](https://github.com/michel-kraemer/actson-rs) · [documentation](https://docs.rs/actson) · [benchmark](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json) |

## Verdict

In the README's hyperfine run actson is fastest on every file, as claimed, but it only tokenizes: the loop reads each string and number and builds nothing, while every serde_json variant builds Rust values. Against the one serde_json variant that also streams (a custom Deserializer), actson with a BufReader is 1.18x-1.25x faster and actson on Tokio is level; the 1.8x-3.3x gaps are against parsing whole multi-gigabyte files into a Value tree (ratios derived from page data).

**Why tier A:** First-party, but the benchmark program, run-all.sh and the raw hyperfine results are in the repository, the input files are public, and the machine is stated; built with cargo b -r, rustc version not given.

## Use it when

- Files too large to hold as a value tree (gigabytes), where serde_json::Value's time and memory grow badly
- Parsing JSON as it arrives on a socket or async stream, where you can't block waiting for a full document
- You only need a few fields or want to index records one event at a time

## Skip it when

- Inputs of a few KB to a couple of MB: the README itself recommends serde_json there
- You need typed structs at the end: you would rebuild them from events by hand, and serde_json's streaming Deserializer was within 1.25x while doing that work
- Throughput matters more than streaming: a single-task Tokio actson was no faster than serde_json's streaming deserializer

## How it is fast

It is a byte-at-a-time state machine derived from JSON.org's JSON_checker that emits events (start object, field name, value) as soon as bytes arrive, so memory stays constant and no tree is built; the caller pulls a string or number only when it asks for one. The gains over serde_json come from not materializing values, and from the two-task Tokio mode overlapping file reads with parsing; there is no SIMD or other fast-path scanning.

## What it costs

- A low-level event API: building your own data structures from events is manual work that serde derives for you
- Strings and numbers are reparsed from an internal buffer on request; there is no zero-copy borrowing from the input
- No SIMD, so on small in-memory documents serde_json, simd-json or sonic-rs are faster

## Problems with the evidence

- Not like for like: the actson loops read values and throw them away, while each serde_json variant allocates Strings, coordinate Vecs and a HashMap per Feature, and the untagged property enum makes serde buffer each value first; a serde_json pass with IgnoredAny, the closer equivalent, was not measured
- The run dates from March 2024 (actson 0.5.0, serde_json 1.0.114); the benchmark's dependencies have been updated since but the results and charts were not regenerated
- actson 0.5.0 did not decode escape sequences in strings; unescaping and UTF-16 surrogate support arrived in January 2025, so current actson does more work than the measured one
- The numbers are in the raw results file; the README shows them only as charts
- One machine, five runs per case; serde_json was read through from_reader, which is slower than from_slice on an in-memory buffer

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> "command": "actson-bufreader|data/California.geojson|3598943044",       "mean": 12.25739227068,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "actson-tokio|data/California.geojson|3598943044",       "mean": 15.71857814272,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "actson-tokio-twotasks|data/California.geojson|3598943044",       "mean": 13.62578511792,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-value|data/California.geojson|3598943044",       "mean": 40.72724593432,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-struct|data/California.geojson|3598943044",       "mean": 17.95009538432,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-custom-deser|data/California.geojson|3598943044",       "mean": 15.34568980912,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "actson-bufreader|data/Alaska.geojson|31456211",       "mean": 0.11299722592000001,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-value|data/Alaska.geojson|31456211",       "mean": 0.20290560072,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-struct|data/Alaska.geojson|31456211",       "mean": 0.14896773432000002,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> "command": "serde-custom-deser|data/Alaska.geojson|31456211",       "mean": 0.13297729272,
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/results.json)

> Actson with a `BufReader` performs best on every file tested (`actson-bufreader` benchmark).
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/README.md)

> The `serde-custom-deser` benchmark is the only Serde benchmark whose performance is on par with the slowest asynchronous Actson benchmark `actson-tokio` (which runs with only one Tokio task).
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/README.md)

> if your JSON input files are small (a few KB or maybe 1 or 2 MB), you should probably stick to [Serde JSON](https://github.com/serde-rs/json)
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/README.md)

> *Tested on a MacBook Pro 16" 2023 with an M3 Pro Chip and 36 GB of RAM.*
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/README.md)

> hfcmd="hyperfine -w 3 -r 5 --export-json results.json"
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/run-all.sh)

> // make sure all values are parsed             JsonEvent::FieldName => _ = parser.current_str(),             JsonEvent::ValueString => _ = parser.current_str(),             JsonEvent::ValueInt => _ = parser.current_int::<i64>(),             JsonEvent::ValueFloat => _ = parser.current_float(),
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/src/actson.rs)

> #[derive(Deserialize)] #[serde(untagged)] pub enum PropertyValue {     String(String),     Int(i64), }
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/src/serde.rs)

> while (seq.next_element::<Feature>()?).is_some() {                 count += 1;             }
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/src/serde.rs)

> let _: Value = serde_json::from_reader(reader)?;
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/geojson_benchmarks/src/serde.rs)

> The event-based parser code and the JSON files used for testing are largely based on the file [JSON_checker.c](http://www.json.org/JSON_checker/)
>
> — [github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b…](https://github.com/michel-kraemer/actson-rs/blob/7217643c7916645974e8d4d59b6b745abb33c3e6/README.md)

</details>
