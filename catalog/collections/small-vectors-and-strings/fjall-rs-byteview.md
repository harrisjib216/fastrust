# byteview

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Immutable, cheaply cloneable byte slice that inlines short values (used by the fjall LSM-tree); 2.7x less memory than Arc<[u8]> for 10-byte values, no gain at 10 KB.

| | |
|---|---|
| **Beats** | Arc<[u8]> (and bytes::Bytes in the memory tables) |
| **Claimed result** | Construction 2-2.5x faster than Arc<[u8]> (chart only). Memory: 200M empty strings Arc<[u8]> 9.6 GB, bytes::Bytes 6.4 GB, ByteView 4.8 GB; 200M 10-byte strings 12.8 GB vs 12.8 GB vs 4.8 GB; 100M 20-byte strings 6.4 GB vs 6.4 GB vs 2.4 GB; 50M strings labelled len=30 4.0 GB vs 4.0 GB vs 3.6 GB; 500k strings of "helloworld".repeat(1000) 5 GB for all three |
| **Workload** | Allocate millions of byte strings of a fixed length and hold them; construct values of known length |
| **Metric** | resident memory; construction time (chart) |
| **Measured** | 2024-09 |
| **Last commit** | 2026-10-24 |
| **Platforms** | Any Rust target |
| **Install** | cargo add byteview |
| **Links** | [repository](https://github.com/fjall-rs/byteview) · [documentation](https://docs.rs/byteview) · [benchmark](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md) |

## Verdict

The speed claim (constructed 2-2.5x faster than Arc<[u8]>) is shown only as a chart image. The memory tables hold for short values: 4.8 GB against 12.8 GB for 200M ten-byte strings, but the gain shrinks to 3.6 against 4.0 GB at the next size and disappears at 10,000 bytes.

**Why tier D:** The construction speedup is only in an image; the memory figures are first-party text tables with no hardware, allocator or method described.

## Use it when

- You hold many small keys or values, as an LSM-tree or cache does
- You slice and clone byte buffers often

## Skip it when

- Values are mostly kilobytes or larger, where memory is the same as Arc<[u8]>
- You need mutability or the Bytes ecosystem integration

## How it is fast

A ByteView is a 24-byte handle that stores short values inline with no heap allocation, keeps a prefix inline for fast comparisons, and for longer values points into a reference-counted allocation without a weak count, so sub-slices clone without allocating.

## What it costs

- Inline storage makes every handle 24 bytes, even for long values

## Problems with the evidence

- The construction-speed figure is only a chart image
- The 30-byte row's sample string is actually 40 bytes long
- No method, allocator or platform stated for the memory figures

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Values with a known length can be constructed 2-2.5x faster than using `Arc<[u8]>`:  !Constructor benchmark
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> Allocating 200M "" (len=0) strings:  |  Struct         | Memory Usage | |-----------------|--------------| | `Arc<[u8]>`     | 9.6 GB      | | `tokio::Bytes`  | 6.4 GB       | | `ByteView`     | 4.8 GB       |
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> Allocating 200M "helloworld" (len=10) strings:  |  Struct         | Memory Usage | |-----------------|--------------| | `Arc<[u8]>`     | 12.8 GB      | | `tokio::Bytes`  | 12.8 GB       | | `ByteView`     | 4.8 GB       |
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> | `Arc<[u8]>`     | 6.4 GB       | | `tokio::Bytes`  | 6.4 GB       | | `ByteView`     | 2.4 GB       |
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> Allocating 50M "helloworldhelloworldhelloworldhelloworld" (len=30) strings:  |  Struct         | Memory Usage | |-----------------|--------------| | `Arc<[u8]>`     | 4.0 GB       | | `tokio::Bytes`  | 4.0 GB       | | `ByteView`     | 3.6 GB       |
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> Allocating 500k `"helloworld".repeat(1000)` (len=10'000) strings:  |  Struct         | Memory Usage | |-----------------|--------------| | `Arc<[u8]>`     | 5 GB       | | `tokio::Bytes`  | 5 GB       | | `ByteView`     | 5 GB       |
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

> Allocating 100M "helloworldhelloworld" (len=20) strings:
>
> — [github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f…](https://github.com/fjall-rs/byteview/blob/5c8a6831e86c6cba6a4626b99c36a8e8f9ddad5a/README.md)

</details>
