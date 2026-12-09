# membuffer (lazy flat memory buffer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Lazy length-prefixed buffer whose 7 ns vs 2.1 ms win over serde_json compares an unchecked pointer cast with a full JSON parse.

| | |
|---|---|
| **Beats** | serde_json::from_str into a struct of borrowed &str fields |
| **Claimed result** | Screenshot of #[bench] output: three 1 MB string fields 7 ns/iter vs 2,129,597 ns/iter for serde_json, and 5 ns/iter at 10 MB and 100 MB (read from the image, derived from page data) |
| **Workload** | Write three 1 MB strings into a buffer and time getting them back as &str, against serde_json::from_str of a struct holding the same three strings |
| **Metric** | ns per iteration (nightly libtest #[bench]) |
| **Toolchain** | Rust nightly (test feature) |
| **Measured** | 2021-02 |
| **Last commit** | 2021-05-18 |
| **Platforms** | Any |
| **Install** | cargo add membuffer |
| **Links** | [repository](https://github.com/ShadowItaly/membuffer) · [documentation](https://docs.rs/membuffer) · [benchmark](https://github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296bd58e051208a/README.md) |

## Verdict

The README's screenshot has membuffer 'deserializing' three 1 MB strings in 7 ns against 2,129,597 ns for serde_json, but the two sides do different work: membuffer reads a length table and returns the bytes through std::str::from_utf8_unchecked, while serde_json parses and validates 3 MB of JSON. Constant 5 ns for 10 MB and 100 MB payloads shows nothing is read. The README itself says that when all fields are read it is only marginally faster than serde_json and not as safe.

**Why tier D:** The numbers are only in a screenshot of a nightly #[bench] run with no machine or versions; the benchmark code is in the README.

## Skip it when

- The input can come from anywhere untrusted: strings skip UTF-8 validation and slices are made by pointer casts
- You read most fields: the README says the gain over serde_json is then marginal
- You want a maintained zero-copy format (rkyv, FlatBuffers, Cap'n Proto)

## How it is fast

Entries are stored with a small header of offsets, so loading returns slices into the buffer without parsing. Strings are returned with from_utf8_unchecked and numeric slices by casting the raw pointer, so no validation happens.

## What it costs

- Serde values inside the buffer are stored as JSON strings and parsed on access

## Problems with the evidence

- The comparison is lazy access against a full parse, not like-for-like
- Numbers only in an image, from one nightly run
- Unsafe unchecked conversions make the speed partly a matter of skipped validation

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> The membuffer load only the data structure layout and returns a slice to the strings instead of parsing the whole structure.
>
> — [github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296b…](https://github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296bd58e051208a/README.md)

> When reading all fields in the serialized data structure this crate will be only marginally faster than serde_json and is not as safe
>
> — [github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296b…](https://github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296bd58e051208a/README.md)

> let reader: BenchSerde = serde_json::from_str(&string).unwrap();
>
> — [github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296b…](https://github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296bd58e051208a/README.md)

> unsafe{ Ok(std::str::from_utf8_unchecked(mem)) }
>
> — [github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296b…](https://github.com/ShadowItaly/membuffer/blob/ab641a2a5e1de6f6e7ed93569296bd58e051208a/src/lib.rs)

</details>
