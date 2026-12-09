# manby (tippecanoe-compatible vector tiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-2-Clause` · 🟢 active

> Drop-in tippecanoe replacement that makes the same vector tiles 10x to 20x faster, mostly by parallelizing the whole pyramid.

| | |
|---|---|
| **Beats** | tippecanoe 2.82.0 (C++, felt/tippecanoe) built with its own Makefile, writing PMTiles |
| **Claimed result** | macOS (Apple M5 Max, 18 cores), tippecanoe vs manby: 4 million points dropping the densest 61.4 s, 2,276 MB vs 3.10 s, 1,128 MB (19.8x); points clustered at every zoom 87.7 s, 3,443 MB vs 7.11 s, 1,450 MB (12.3x); 17,522 roads to z14 11.8 s vs 0.71 s (16.6x); 85,186 census tracts to z12 46.6 s vs 2.98 s (15.6x); tracts coalescing the densest 24.8 s vs 2.01 s (12.3x). Linux (Snapdragon X Elite, 12 cores): points 88.5 s vs 5.56 s (15.9x), roads 59.0 s vs 1.23 s (48.0x), tracts to z12 196.8 s vs 5.26 s (37.4x), tracts coalescing 36.1 s vs 3.60 s (10.0x). Larger than memory with a 1 GB budget, macOS: 40 million points 652 s, 10,206 MB vs 79 s, 1,139 MB; tracts 20 times over 564 s vs 137 s. With tippecanoe's output in memory the Linux roads take it 27 s, about 22x manby's time (derived from page data). |
| **Workload** | Building PMTiles tilesets from newline-delimited GeoJSON with tippecanoe's options: 4 million clustered random points (556 MB) with dropping or clustering as needed, the 17,522 US primary roads of TIGER/Line 2024 to z14 (122,725 tiles), and the 85,186 US census tracts of 2023 to z12 (312,073 tiles) or with -zg coalescing; plus 40 million points and the tracts repeated 20 times for inputs larger than memory. Medians of three runs (larger-than-memory runs once), wall time and peak resident memory, with decoded tiles checked against tippecanoe's. |
| **Metric** | wall time and peak resident memory |
| **Hardware** | Apple M5 Max, 18 cores, 128 GB; Lenovo Yoga Slim 7x, Snapdragon X Elite, 12 cores, 32 GB |
| **OS** | macOS; Arch Linux ARM (btrfs with zstd compression) |
| **Toolchain** | manby 0.2.15, release profile with lto = "thin" and codegen-units = 1; Linux builds of manby and tippecanoe made in the rust:1.89-bookworm Docker image (GCC for tippecanoe); macOS compilers not stated (Apple clang for tippecanoe) |
| **Measured** | 2026-11-29 |
| **Last commit** | 2026-12-06 |
| **Platforms** | macOS and Linux command-line binary, also usable as a Rust library and from Python and R |
| **Install** | cargo install manby (Rust 1.90+), brew install birkskyum/tap/manby, or pip install manby |
| **Links** | [repository](https://github.com/birkskyum/manby) · [documentation](https://docs.rs/manby) · [benchmark](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md) |

## Verdict

On seven tiling jobs over points, roads and census tracts, manby made tiles that decode identically to tippecanoe's 12.3x to 19.8x faster on an 18-core M5 Max and 10.0x to 48.0x faster on a 12-core Snapdragon laptop, with less peak memory on macOS. The 48.0x and 37.4x Linux figures are inflated by tippecanoe's slow SQLite step on a compressed btrfs disk (the roads take it 27 s rather than 59 with output in memory, about 22x) and by tippecanoe using 8 of 12 cores there. The author says a faithful Rust port runs at C++ speed, so the gain is in scheduling and parallelism rather than the language.

**Why tier A:** The scripts, data download and point generator are in the repository, both machines are described, the Linux builds name their Docker image, and outputs are checked against tippecanoe's; first-party, and tippecanoe's runs come from earlier sessions than manby's on the same machines.

## Use it when

- You build tilesets with tippecanoe today and want the same tiles faster: it takes tippecanoe's options and passes tippecanoe's 188 expected outputs
- Builds are dominated by point dropping or clustering, or by many tiles at high zoom
- You build from Python or R data frames, DuckDB queries or GeoParquet without a GeoJSON export step

## Skip it when

- You need byte-identical tiles across architectures without care: tippecanoe's own arm64 builds fuse multiply-adds and make a few tiles differently, so match the reference build first
- Memory is tight and you cannot set a budget: on Linux arm64 manby's peak memory was slightly above tippecanoe's
- You depend on a tippecanoe feature listed in manby's differences page

## How it is fast

manby sorts the features once and keeps them in memory, tiles every zoom level of the pyramid in parallel on all cores, retries tiles that exceed the size limit in memory rather than reprocessing the zoom level, and writes PMTiles directly instead of through SQLite. tippecanoe's C++ pipeline works zoom by zoom through temporary files and, on Linux here, rounds its thread count down to a power of two. A line-by-line Rust port of tippecanoe in the same repository runs at C++ speed, so the speedup is scheduling, not language.

## What it costs

- Holds features in memory by default (a budget of half the available memory), spilling to temporary files only above --memory-budget
- Uses every core, which may not suit shared build machines

## Problems with the evidence

- First-party numbers from a project first released in November 2026.
- tippecanoe's figures come from earlier sessions than manby's on the same machines, not interleaved runs.
- The Linux 48.0x and 37.4x are inflated by tippecanoe writing PMTiles through SQLite on compressed btrfs and using 8 of 12 cores; with output in memory the roads take tippecanoe 27 s rather than 59.
- The larger-than-memory figures come from an earlier 0.2 release and were run once each.
- The speedup comes from parallel scheduling, so it shrinks on machines with few cores.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> Against tippecanoe 2.82.0 (C++ built with its own Makefile), writing PMTiles with the same tiles. Medians of three runs; memory is peak resident memory.
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> On macOS (Apple M5 Max, 18 cores, 128 GB):
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 4 million points, `-zg --drop-densest-as-needed` | 61.4 s, 2,276 MB | 3.10 s, 1,128 MB | 19.8x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | The same points, `-zg -r1 --cluster-densest-as-needed --accumulate-attribute=value:sum` | 87.7 s, 3,443 MB | 7.11 s, 1,450 MB | 12.3x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 17,522 roads at `-z14`, 122,725 tiles | 11.8 s, 327 MB | 0.71 s, 266 MB | 16.6x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 85,186 census tracts at `-z12`, 312,073 tiles | 46.6 s, 566 MB | 2.98 s, 478 MB | 15.6x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 85,186 census tracts, `-zg --coalesce-densest-as-needed` | 24.8 s, 554 MB | 2.01 s, 519 MB | 12.3x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> On Linux (Lenovo Yoga Slim 7x, Snapdragon X Elite, 12 cores, 32 GB, Arch Linux ARM):
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 4 million points, `-zg --drop-densest-as-needed` | 88.5 s, 1,088 MB | 5.56 s, 1,187 MB | 15.9x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 17,522 roads at `-z14`, 122,725 tiles | 59.0 s, 240 MB | 1.23 s, 339 MB | 48.0x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 85,186 census tracts at `-z12`, 312,073 tiles | 196.8 s, 456 MB | 5.26 s, 500 MB | 37.4x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 85,186 census tracts, `-zg --coalesce-densest-as-needed` | 36.1 s, 451 MB | 3.60 s, 522 MB | 10.0x |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | 40 million points (5.6 GB), `-zg --drop-densest-as-needed` | macOS | 652 s, 10,206 MB | 79 s, 1,139 MB |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> | The census tracts 20 times over (3 GB), `-zg --coalesce-densest-as-needed` | macOS | 564 s, 4,810 MB | 137 s, 1,022 MB |
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> Its faithful Rust port [tippecanoe-rs](https://github.com/birkskyum/manby/tree/main/crates/tippecanoe-rs) runs at C++ speed, so the speedup comes from how the work is scheduled rather than the language
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/README.md)

> tippecanoe uses 8 of the 12 cores here, as it rounds its thread count down to a power of 2, which keeps its memory low. manby uses all 12.
>
> — [birkskyum.github.io/manby/reference/benchmarks/](https://birkskyum.github.io/manby/reference/benchmarks/)

> With its output in memory, the roads take it 27 s rather than 59.
>
> — [birkskyum.github.io/manby/reference/benchmarks/](https://birkskyum.github.io/manby/reference/benchmarks/)

> manby is release 0.2.15 on both macOS and Linux. The larger-than-memory figures are from an earlier 0.2 release.
>
> — [birkskyum.github.io/manby/reference/benchmarks/](https://birkskyum.github.io/manby/reference/benchmarks/)

> Its runs and manby’s come from separate sessions on the same machine, as tippecanoe’s do not change with manby’s version.
>
> — [birkskyum.github.io/manby/reference/benchmarks/](https://birkskyum.github.io/manby/reference/benchmarks/)

> tippecanoe, tile-join and manby were built for it in a Debian 12 arm64 container, from the `rust:1.89-bookworm` image with `libsqlite3-dev` and `zlib1g-dev` added
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/bench/README.md)

> [profile.release] debug = 1 lto = "thin" codegen-units = 1
>
> — [github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e438…](https://github.com/birkskyum/manby/blob/91a5d2e506811b11c66c9b41b949f61e43856834/Cargo.toml)

</details>
