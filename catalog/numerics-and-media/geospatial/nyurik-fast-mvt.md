# fast-mvt (Mapbox Vector Tile reader and writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Integer-only MVT reader and writer; 10.8x faster decoding than mvt-reader and 5.4x faster encoding than the mvt crate in its author's benchmark.

| | |
|---|---|
| **Beats** | The mvt 0.15.0 crate for encoding and mvt-reader 2.3.0 for decoding (mvt cannot decode), plus tinymvt 0.3.0 for both |
| **Claimed result** | Decoding (Intel Core i9-10885H, Rust 1.100): fast-mvt 64.5 ms, 238.9 MiB/s; lazy 71.2 ms; tinymvt 0.3.0 221.7 ms (3.4x slower); mvt-reader 2.3.0 694.9 ms, 22.2 MiB/s (10.8x slower). Encoding from a parsed tile: fast-mvt 4.4 ms, 194.4 MiB/s; tinymvt 14.2 ms (3.2x slower); mvt 0.15.0 23.7 ms, 36.2 MiB/s (5.4x slower). From an owned tile including the clone: 11.5 ms vs tinymvt 23.2 ms (2.0x slower) and mvt 32.2 ms (2.8x slower). Instructions: decoding 593 M vs tinymvt 1,703 M and mvt-reader 4,454 M; encoding 37.5 M vs tinymvt 115.3 M and mvt 202.2 M. |
| **Workload** | Decoding every layer, feature id, geometry and property of a sample of the real-world tiles in mapbox/mvt-fixtures, and encoding the same tiles back to protobuf from an already parsed integer tile model (borrowed, or cloned inside the timed work), through each crate's public API with small adapters for mvt and tinymvt. |
| **Metric** | time and throughput (criterion), CPU instructions (Callgrind) |
| **Hardware** | Intel Core i9-10885H |
| **OS** | Linux (x86-64) |
| **Toolchain** | Rust 1.100, cargo bench with the default bench profile (release optimizations plus debug info); criterion for wall-clock, gungraun with Valgrind Callgrind for instruction counts; fast-mvt 0.8 |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Pure Rust library with geo-types i32 geometry, plus an optional mvt command-line tool |
| **Install** | cargo add fast-mvt (cargo binstall fast-mvt for the CLI) |
| **Links** | [repository](https://github.com/nyurik/fast-mvt) · [documentation](https://docs.rs/fast-mvt) · [benchmark](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md) |

## Verdict

On real-world tiles from mapbox/mvt-fixtures, fast-mvt decoded 10.8x faster than mvt-reader and 3.4x faster than tinymvt, and encoded 5.4x faster than mvt and 3.2x faster than tinymvt from a borrowed tile (2.8x and 2.0x when each encoder starts from an owned copy). Deterministic instruction counts under Callgrind agree in direction (7.5x and 5.4x fewer instructions than mvt-reader and mvt). Competitors are driven through adapter code from fast-mvt's integer tile model, which the mvt encoder takes as f64 coordinates.

**Why tier A:** Criterion and Callgrind harnesses are in the repository with a public fixture corpus, and the CPU, OS and Rust version are stated; first-party.

## Use it when

- You serve, filter or re-encode vector tiles in Rust and spend time decoding or encoding them
- You only need some layers of each tile: the lazy reader skips the rest
- Your geometry is already in tile-space integers

## Skip it when

- You start from geographic coordinates: fast-mvt does not project, scale or round, so you need that step yourself (mvt and geozero do it for you)
- You need to build whole tilesets rather than encode single tiles; use a tiler such as tippecanoe or manby

## How it is fast

It reads a tile in one pass without per-feature allocations, decoding geometry commands and tag indexes straight from the protobuf bytes, with a lazy reader that decodes only the layers and features you touch. Encoding writes integer tile-space coordinates directly, with no floating-point transform or rounding, and can encode from a borrowed tile so the caller's geometry is never cloned.

## What it costs

- Integer tile-space geometry only; no projection, clipping or simplification
- A newer crate than mvt, with an API that has changed across 0.x releases

## Problems with the evidence

- First-party benchmark, one machine.
- The mvt and tinymvt timings include adapter code converting from fast-mvt's tile model into their APIs, and mvt's encoder takes f64 coordinates, so part of its time is conversion it would also do in real use but not from this model.
- Tiles that mvt-reader cannot read are filtered out of the decoding corpus before timing, so all decoders see the same subset.
- The README tables were refreshed on 2026-11-18 right after a reader rewrite; competitor versions are pinned in the tables (mvt 0.15.0, tinymvt 0.3.0, mvt-reader 2.3.0).

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Measured on an Intel Core i9-10885H, x86-64 Linux, with Rust 1.100.
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> | `fast-mvt` | 64.5 ms | 238.9 MiB/s | - | | `fast-mvt`, lazy | 71.2 ms | 216.4 MiB/s | 1.1x slower | | `tinymvt 0.3.0` | 221.7 ms | 69.5 MiB/s | 3.4x slower | | `mvt-reader 2.3.0` | 694.9 ms | 22.2 MiB/s | 10.8x slower |
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> | `fast-mvt` | 4.4 ms | 194.4 MiB/s | - | | `tinymvt 0.3.0` | 14.2 ms | 60.3 MiB/s | 3.2x slower | | `mvt 0.15.0` | 23.7 ms | 36.2 MiB/s | 5.4x slower |
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> | `fast-mvt` | 11.5 ms | 74.8 MiB/s | - | | `tinymvt 0.3.0` | 23.2 ms | 37.0 MiB/s | 2.0x slower | | `mvt 0.15.0` | 32.2 ms | 26.6 MiB/s | 2.8x slower |
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> | `fast-mvt` | 593 M | - | | `fast-mvt`, lazy | 640 M | 1.1x more | | `tinymvt 0.3.0` | 1,703 M | 2.9x more | | `mvt-reader 2.3.0` | 4,454 M | 7.5x more |
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> | `fast-mvt` | 37.5 M | - | 107.2 M | - | | `tinymvt 0.3.0` | 115.3 M | 3.1x more | 185.0 M | 1.7x more | | `mvt 0.15.0` | 202.2 M | 5.4x more | 271.7 M | 2.5x more |
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> Note that "owned" benchmark includes deep-cloning of each tile, so it makes no sense to compare throughput between the owned vs referenced table above, only between different encoders.
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> The crate does not project, scale, round, or handle floating point geometry coordinates; callers provide and receive tile-space integers.
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/README.md)

> let dir = Path::new(env!("CARGO_MANIFEST_DIR")).join("fixtures/mvt-fixtures/real-world");
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/benches/common/mod.rs)

> Geometry::Point(_) | Geometry::MultiPoint(_) => GeomEncoder::<f64>::new(GeomType::Point),
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/benches/common/encode.rs)

> // Filter out fixtures that mvt-reader cannot inspect up front (both
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/benches/common/mod.rs)

> read tiles in one pass, without per-feature allocations
>
> — [github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f…](https://github.com/nyurik/fast-mvt/blob/0fb12e553d6c13b889a780edd4fa0d7590f2817e/CHANGELOG.md)

</details>
