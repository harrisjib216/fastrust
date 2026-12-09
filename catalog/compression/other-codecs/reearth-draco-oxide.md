# draco-oxide (Draco mesh codec, against Google Draco)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust Draco codec, bitstream-compatible with Google Draco: decode 1.4-1.9x faster with less peak memory, encode at parity.

| | |
|---|---|
| **Beats** | Google Draco 1.5.7 (C++, Release build) called in-process through a C shim, at compression level 7 with matching quantization |
| **Claimed result** | Decode (ms, oxide / Draco): DragonAttenuation 22.8 / 34.4, FlightHelmet 12.1 / 16.9, PLATEAU tile 20.6 / 34.0, bunny 4.81 / 9.05, Corset 2.38 / 3.62; encode DragonAttenuation 73.8 / 74.5, FlightHelmet 32.2 / 29.2, PLATEAU 28.3 / 58.5; README: roughly 1.3 to 1.9x faster decode |
| **Workload** | Encoding OBJ meshes (18K-135K faces) with edgebreaker, 11-bit positions, 10-bit texcoords, 8-bit normals, and decoding Google-encoded streams to floats |
| **Metric** | median wall time per encode/decode, plus peak RSS |
| **OS** | Linux (VmHWM-based memory measurement) |
| **Toolchain** | Google Draco 1.5.7, CMake Release |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; decoder builds for wasm32 (about 137 KB) |
| **Install** | cargo add draco-oxide |
| **Links** | [repository](https://github.com/reearth/draco-oxide) · [documentation](https://docs.rs/draco-oxide) · [benchmark](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/README.md) |

## Verdict

Decoding the same Google-encoded streams in-process, draco-oxide was 1.4-1.9x faster on five meshes (e.g. bunny 4.81 ms vs 9.05 ms, DragonAttenuation 22.8 ms vs 34.4 ms; derived from page data), within the README's stated 1.3-1.9x. Encoding is at parity (0.9-1.0x) except a PLATEAU city tile at 2.1x, where draco-oxide also drops degenerate triangles, so that row encodes different geometry. The README states the encode parity rather than claiming a win.

**Why tier C:** First-party; the bench harness, the libdraco build script (pinned to 1.5.7, CMake Release) and the meshes are public, and decoders consume identical streams, but no CPU, OS or rustc version is stated.

## Use it when

- Decoding Draco meshes in Rust or WASM without a C++ dependency
- Encode pipelines that must not stall on malformed meshes

## Skip it when

- You need legacy Draco bitstreams older than 2.2
- Encode speed alone: it is at parity with Google's encoder

## How it is fast

The decoder walks vertex attributes lazily or shares the walks, builds the vertex map lazily and improves locality in the spiral-reversi traversal; the encoder pre-sorts meshes into manifold pieces so later stages avoid per-attribute corner tables.

## What it costs

- Sequential point-cloud method not implemented

## Problems with the evidence

- No hardware stated
- PLATEAU encode row is not like for like (degenerate triangles dropped)
- Alpha releases (0.1.0-alpha)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | DragonAttenuation | 134,995 | 73.8 / 74.5 | 22.8 / 34.4 | | FlightHelmet | 94,722 | 32.2 / 29.2 | 12.1 / 16.9 | | PLATEAU city tile (LOD2) | 81,214 | 28.3 / 58.5 | 20.6 / 34.0 | | bunny | 69,451 | 20.8 / 21.5 | 4.81 / 9.05 | | Corset | 18,324 | 6.34 / 6.19 | 2.38 / 3.62 |
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/README.md)

> It is roughly 1.3 to 1.9x faster than the reference decoder on real meshes while consuming 1.2 to 1.8x less peak memory
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/README.md)

> Encode speed is at parity with Google's original C++ encoder at its default compression level, at nearly identical compression ratios.
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/README.md)

> draco-oxide also compresses it 1.8x smaller than the reference there, in part because its loader drops the degenerate sliver triangles such data carries.
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/README.md)

> Both codecs run in-process on in-memory data and share the same timing harness: each measurement is the median wall time over repeated runs after a warmup.
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/bench/README.md)

> DRACO_TAG="${DRACO_TAG:-1.5.7}"
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/scripts/build-draco.sh)

> -DCMAKE_BUILD_TYPE=Release
>
> — [github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf1…](https://github.com/reearth/draco-oxide/blob/21205b0c8a8b8355aa5bd11781d3cf149639c218/scripts/build-draco.sh)

</details>
