# Tree-Buf (columnar self-describing serializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Self-describing columnar serializer that reports a 2x faster round trip than MessagePack and 10x faster than GeoJSON on its own data, with no published benchmark code.

| | |
|---|---|
| **Beats** | MessagePack (library not named) for a GraphQL response, and GeoJSON (parser not named) for a world-countries FeatureCollection |
| **Claimed result** | GraphQL response (1000 entities): Message Pack 242558 bytes, 1303µs round trip vs Tree-Buf 13545 bytes, 608µs; GeoJSON countries: GeoJson 24090863 bytes, 407ms vs Tree-Buf 6865300 bytes, 39ms (Tree-Buf 1m lossy floats 2268041 bytes, 41ms). README: 'less than 1/2 the time' and 'over 10 times as fast'; about 2.1x and 10.4x (derived from page data) |
| **Workload** | Serialize and deserialize (round trip) a GraphQL response of 1,000 NFT entities and a GeoJSON FeatureCollection of every country's polygons |
| **Metric** | Round-trip CPU time and encoded size in bytes |
| **Last commit** | 2021-10-15 |
| **Platforms** | Any Rust target |
| **Install** | cargo add tree-buf |
| **Links** | [repository](https://github.com/That3Percent/tree-buf) · [documentation](https://docs.rs/tree-buf) · [benchmark](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md) |

## Verdict

The README's tables have Tree-Buf round-tripping a 1,000-entity GraphQL response in 608µs against MessagePack's 1303µs (about 2.1x) and a world-countries GeoJSON file in 39ms against 407ms (about 10.4x), with much smaller output (derived from page data). Neither the benchmark code, the MessagePack or JSON library, nor the machine is given, and the repository ships only an unrelated float-list bench. The GeoJSON row compares a binary columnar format with text JSON, which any binary format would win by a wide margin. The README itself warns the format changes on every release, and the project has had no commit since 2021.

**Why tier C:** First-party README tables; the comparison code, the competing libraries' versions, the hardware and the toolchain are not published.

## Use it when

- Archiving many records of the same shape where size matters more than format stability
- You want to read a subset of fields from a large file without parsing the rest

## Skip it when

- You need a stable wire format: the README warns that it changes rapidly and migrations may be needed on every release
- You need a maintained crate; nothing has landed since 2021

## How it is fast

Tree-Buf lays a value tree out column by column, so each field across all records is stored contiguously and compressed with a type-specific codec (varints, Simple16, packed booleans, optionally lossy floats). Fewer, larger homogeneous runs encode and decode quickly and compress well, and a reader can skip whole columns it does not need.

## What it costs

- Columnar encoding adds work for single small messages
- The lossy-float option trades precision for size

## Problems with the evidence

- The comparison code, the MessagePack and JSON libraries and the hardware are not published
- GeoJSON is text JSON, so the 10x compares a binary columnar format with JSON parsing
- Single unrepeated figures with no variance
- The README warns against production use

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Message Pack   |         242558 |              1303µs |
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> | Tree-Buf       |          13545 |               608µs |
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> Tree-Buf compresses to less than **1/17 the size** as compared to Message Pack, yet finishes reading and writing in less than **1/2 the time**.
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> | GeoJson       |       24090863 |               407ms |
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> | Tree-Buf      |        6865300 |                39ms |
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> | Tree-Buf 1m   |        2268041 |                41ms |
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> In this test, Tree-Buf is over **10 times as fast** as GeoJson, while producing a file that is **2/7th the size**.
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> This test compares the serialization of a complex GraphQL response containing 1000 entities having several fields of different types.
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

> Tree-Buf is in early development, and the format is changing rapidly. It may not be a good idea to use Tree-Buf in production.
>
> — [github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c2835…](https://github.com/That3Percent/tree-buf/blob/77c72a20482524846c957fa1c28353a62b40ce04/README.md)

</details>
