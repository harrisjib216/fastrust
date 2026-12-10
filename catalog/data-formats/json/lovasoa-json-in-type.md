# json_in_type

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🔴 abandoned

> A JSON encoder that puts an object's shape in its type; about 1.24x faster than serde_json for derived structs in 2019, far faster only against serde_json's json! macro.

| | |
|---|---|
| **Beats** | serde_json 1.x serialization (the json! macro and #[derive(Serialize)]), circa 2019 |
| **Claimed result** | Criterion slope estimates, json_in_type vs serde_json: 8 nested objects via macro 189.12 ns vs 2.5929 us; simple object via macro 476.67 ns vs 1.3623 us; simple object via derive 604.92 ns vs 751.52 ns; 1600-byte string 1.1969 GiB/s vs 832.62 MiB/s; string with many special characters 243.71 us vs 149.65 us (json_in_type slower). Derive case about 1.24x faster, special-character strings about 1.6x slower (derived from page data) |
| **Workload** | Encoding to a String: a JSON object nested 8 deep built with each library's macro, a small object {void, list, hello} built by macro and by derive, plain strings of 100, 1,600 and 25,600 bytes, and a string with many characters that need escaping. |
| **Metric** | time per encode and throughput |
| **Hardware** | AMD Ryzen 5 1600X |
| **Toolchain** | criterion 0.2; rustc version not stated |
| **Measured** | 2019 |
| **Last commit** | 2019-11-23 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add json_in_type (and json_in_type_derive for #[derive(JSONValue)]) |
| **Links** | [repository](https://github.com/lovasoa/json_in_type) · [documentation](https://docs.rs/json_in_type) · [benchmark](https://github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4def8a4cd7d/README.md) |

## Verdict

The 'order of magnitude' figure is against serde_json's json! macro, which first builds a heap-allocated Value map: 189 vs 2,593 ns for 8 nested objects. For the like-for-like case, a derived struct, the criterion report shows 605 vs 752 ns, about 1.24x (derived from page data); plain strings encode about 1.4x faster, but strings full of escapes are about 1.6x slower (244 vs 150 µs). The crate has not changed since 2019.

**Why tier B:** First-party criterion reports with the benchmark source in the repository and the CPU named, plus Crate Race, an unaffiliated automated benchmark (rustc 1.31.1, January 2019), which repeated the macro comparison: json_in_type's json_object! against serde_json 1.0.34's json! and the json crate.

## Use it when

- Emitting JSON from literal-shaped objects written with a macro, where serde_json would build a Value first
- Write-only JSON output with no need for deserialization

## Skip it when

- You serialize derived structs: serde_json was within about 25% in the author's own test, and serde's ecosystem is far larger
- Strings are escape-heavy: json_in_type was about 1.6x slower
- You need parsing as well; this is an encoder only

## How it is fast

json_object! builds a nested type whose fields are the keys, so serialization writes pre-known key strings straight to the output with no map to build or iterate; numbers go through itoa and ryu-ecmascript, and output is streamed to a writer.

## What it costs

- Serialization only
- Its own JSONValue trait and derive, separate from serde

## Problems with the evidence

- The headline comparison is against serde_json's json! macro, which allocates a Value tree, not against serialize-from-struct
- Measured in 2019 against the serde_json of the time; serde_json has had escaping and float-formatting work since
- rustc and exact dependency versions are not stated
- No commits since 2019
- Independent: Crate Race (Veniamin Ilmer, unaffiliated; bencher, Intel Core i5-6600, Windows 7, rustc 1.31.1, results committed January 2019) built and serialised JSON with json_in_type 1.0.0's json_object! against serde_json 1.0.34's json! macro and json 0.11.13: 0.083 vs 0.673 vs 0.126 us for one entry and 1.405 vs 31.322 vs 8.262 us for 100 nested objects, about 22x faster than serde_json (derived from page data); like the author's headline, this is the macro path, not serialisation from a derived struct.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> This library is generally faster than SERDE. Here are detailed comparison results on different json serialization tasks realized on an  AMD Ryzen 5 1600X.
>
> — [github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4…](https://github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4def8a4cd7d/README.md)

> This allows for a very compact representation of objects in memory, and up to an order of magnitude better performance than the traditional approach (used by serde's `json!` marco, for instance) where JSON objects are stored in maps.
>
> — [github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4…](https://github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4def8a4cd7d/README.md)

> Slope 188.16 ns 189.12 ns 190.33 ns
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20nested%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20nested%20objects/json_in_type/report/)

> Slope 2.5881 us 2.5929 us 2.5988 us
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20nested%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20nested%20objects/serde_json/report/)

> Slope 475.73 ns 476.67 ns 477.74 ns
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20object%20with%20macro/json_in_type/report/)

> Slope 1.3602 us 1.3623 us 1.3646 us
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20object%20with%20macro/serde_json/report/)

> Slope 603.93 ns 604.92 ns 606.04 ns
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20object%20with%20derive/json_in_type/report/)

> Slope 750.31 ns 751.52 ns 752.78 ns
>
> — [lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20obj…](https://lovasoa.github.io/json_in_type/docs/criterion/encode%20simple%20object%20with%20derive/serde_json/report/)

> Throughput 1.1951 GiB/s 1.1969 GiB/s 1.1986 GiB/s
>
> — [lovasoa.github.io/json_in_type/docs/criterion/string%20encoding%20t…](https://lovasoa.github.io/json_in_type/docs/criterion/string%20encoding%20throughput/json_in_type/1600-bytes%20string/report/)

> Throughput 831.26 MiB/s 832.62 MiB/s 833.83 MiB/s
>
> — [lovasoa.github.io/json_in_type/docs/criterion/string%20encoding%20t…](https://lovasoa.github.io/json_in_type/docs/criterion/string%20encoding%20throughput/serde/1600-bytes%20string/report/)

> Slope 243.44 us 243.71 us 244.00 us
>
> — [lovasoa.github.io/json_in_type/docs/criterion/string%20with%20many%…](https://lovasoa.github.io/json_in_type/docs/criterion/string%20with%20many%20special%20chars/json_in_type/report/)

> Slope 149.46 us 149.65 us 149.85 us
>
> — [lovasoa.github.io/json_in_type/docs/criterion/string%20with%20many%…](https://lovasoa.github.io/json_in_type/docs/criterion/string%20with%20many%20special%20chars/serde/report/)

> [dev-dependencies] criterion = "0.2"
>
> — [github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4…](https://github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4def8a4cd7d/Cargo.toml)

> ryu-ecmascript = "0.1"
>
> — [github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4…](https://github.com/lovasoa/json_in_type/blob/4cf620734817ff391b6564a86394e4def8a4cd7d/Cargo.toml)

> | **[json_in_type](https://crates.io/crates/json_in_type)** | *0.083* | *1.578* | *1.405* |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> | **[json](https://crates.io/crates/json)** | 0.126 | 6.537 | 8.262 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> | **[serde_json](https://crates.io/crates/serde_json)** | 0.673 | - | 31.322 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> Speed units are in microseconds per iteration. Less is better.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> **Nested**: 100 nested entries, each inside of the other.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> json_in_type = "1.0.0"
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> serde_json = "1.0.34"
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> rustc 1.31.1 (b6c32da9b 2018-12-18)
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/README.md)

> let json_build = json!({
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/_serde_json.rs)

> let json_build = json_object!{
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/json_build/_json_in_type.rs)

</details>
