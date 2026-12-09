# peek-poke (WebRender display-list serialization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (unsafe pointer writes)` · `MIT OR Apache-2.0` · 🟢 active

> WebRender's fixed-layout "poke into a byte slice" serializer, benchmarked at about 11x faster than bincode serialization for one small struct.

| | |
|---|---|
| **Beats** | bincode 1.x serializing the same small struct through serde |
| **Claimed result** | Serialize: 2.7321 ns (peek-poke) vs 31.326 ns (bincode); deserialize: 5.3672 ns vs 26.439 ns; about 11.5x and 4.9x (derived from page data) |
| **Workload** | Serialize and deserialize a struct with a u8, a u16, a two-variant enum and an Option<usize> |
| **Metric** | Time per operation (Criterion) |
| **Measured** | 2020-01 |
| **Last commit** | 2025-10-07 |
| **Platforms** | Anywhere Rust builds; byte layout follows the host |
| **Install** | cargo add peek-poke |
| **Links** | [repository](https://github.com/servo/webrender) · [documentation](https://docs.rs/peek-poke) · [benchmark](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md) |

## Verdict

The README benchmark puts poke_into at about 2.7 ns against 31.3 ns for bincode::serialize, and peek_from at 5.4 ns against 26.4 ns for bincode::deserialize, on one four-field struct. That is plausible for a fixed-layout copy into a pre-sized buffer, but it is a single tiny struct against bincode 1.x from 2019-2020, with no hardware stated, and peek-poke is a WebRender-internal format rather than a general serializer.

**Why tier C:** First-party Criterion output in the README with the struct shown; no hardware, toolchain or bincode version, and the comparison bench is not described further.

## Use it when

- You send many small, fixed-shape records between threads or processes of the same build, as WebRender does with display lists

## Skip it when

- You need a stable, versioned or cross-platform wire format
- You want a general serde-compatible serializer: bincode 2, postcard or rkyv are the usual choices now

## How it is fast

A derive generates code that writes each field straight into a pre-reserved byte buffer at a known maximum size, with no serde visitor, no length checks per field and no varint encoding; reading copies fields back out the same way.

## What it costs

- Unsafe code and host-dependent layout
- Buffers must be sized for the maximum encoded size up front

## Problems with the evidence

- One four-field struct; no hardware or bincode version given
- Compared against bincode 1.x; bincode 2 and zero-copy formats have changed the picture since
- Built for WebRender's needs and published from the Firefox tree, not as a general-purpose crate

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Below are the benchmark results of comparison between `peek-poke` and `bincode` serializing and deserializing same `struct`:
>
> — [github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888…](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md)

> struct::serialize/peek_poke::poke_into time: [2.7267 ns 2.7321 ns 2.7380 ns]
>
> — [github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888…](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md)

> time: [31.264 ns 31.326 ns 31.389 ns]
>
> — [github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888…](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md)

> time: [5.3544 ns 5.3672 ns 5.3817 ns]
>
> — [github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888…](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md)

> time: [25.155 ns 26.439 ns 27.661 ns]
>
> — [github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888…](https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/peek-poke/README.md)

</details>
