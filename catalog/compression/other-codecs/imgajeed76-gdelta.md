# gdelta (GDelta delta compression in Rust, against VCDIFF)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust GDelta delta encoder: about 5x faster encoding than open-vcdiff with slightly better compression on its synthetic suite; bsdiff still compresses smaller.

| | |
|---|---|
| **Beats** | open-vcdiff through the vcdiff 0.1.0 binding crate (VCDIFF, RFC 3284), with qbsdiff and zstd dictionaries also measured |
| **Claimed result** | Synthetic (2,097 tests): gdelta encode 496 MB/s, decode 4.4 GB/s, 68% saved; vcdiff 94 MB/s, 2.6 GB/s, 64% saved; qbsdiff 22 MB/s, 84% saved; zstd_dict 14 MB/s. Git histories: mdn/content encode 4 µs vs vcdiff 49 µs; tokio 5 µs vs 28 µs |
| **Workload** | 15 data formats x 7 change patterns x 3 sizes of synthetic edits, plus every file version against its predecessor in the tokio and mdn/content git histories |
| **Metric** | encode/decode throughput (MB/s) and median encode time |
| **Hardware** | AMD Ryzen 7 7800X3D, 64 GB DDR5 |
| **OS** | Fedora Linux 42 |
| **Toolchain** | Rust 1.83+ |
| **Measured** | 2025-12 |
| **Last commit** | 2026-02-12 |
| **Platforms** | Any Rust target |
| **Install** | cargo add gdelta |
| **Links** | [repository](https://github.com/ImGajeed76/gdelta) · [documentation](https://docs.rs/gdelta) · [benchmark](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md) |

## Verdict

Across 2,097 synthetic cases gdelta encoded at 496 MB/s against 94 MB/s for VCDIFF (about 5.3x, derived from page data) and decoded at 4.4 GB/s against 2.6 GB/s, while saving slightly more space (68% vs 64%); on real git file histories it encoded in 4-5 µs against 28-49 µs. The baseline is open-vcdiff through an unmaintained 2016 binding with target matching on, not xdelta3 as the companion xpatch README labels it, and bsdiff still compresses much better (84%).

**Why tier A:** First-party, but the Criterion suite and its competitors are in the repository and the CPU, OS and Rust version are stated.

## Use it when

- Deduplication or sync systems delta-encoding many similar chunks of a few KB to a few hundred KB
- Version histories where encode latency matters more than the last few percent of size

## Skip it when

- You need the smallest patches (bsdiff) or an interoperable standard format (VCDIFF/xdelta3)

## How it is fast

GDelta samples the base chunk with a fast rolling hash at a sparse rate and extends matches greedily in both directions, skipping work after a match, so encoding touches far fewer positions than VCDIFF's dictionary and target-match search.

## What it costs

- Lower compression than bsdiff; its own format, not VCDIFF

## Problems with the evidence

- Baseline is a 2016 open-vcdiff binding with target matching enabled; xdelta3 itself not measured
- Synthetic averages mix data formats and edit patterns

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> CPU:    AMD Ryzen 7 7800X3D 8-Core Processor (16 threads) RAM:    64 GB DDR5 OS:     Fedora Linux 42 Rust:   1.83+ with default optimizations
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md)

> - 15 data formats × 7 change patterns × 3 sizes = 315 test cases per algorithm
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md)

> | gdelta      | 496 MB/s     | 4.4 GB/s     | 68% saved   | 100% ✅       |
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md)

> | vcdiff      | 94 MB/s      | 2.6 GB/s     | 64% saved   | 100% ✅       | | qbsdiff     | 22 MB/s      | 111 MB/s     | 84% saved   | 100% ✅       | | zstd_dict   | 14 MB/s      | 16 MB/s      | 55% saved   | 100% ✅       |
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md)

> | **vcdiff**      | Standard VCDIFF format implementation            | 0.1.0   |
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/PERFORMANCE.md)

> **Synthetic benchmarks (2,097 tests):**
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/README.md)

> | **gdelta**    | 97.0% saved | 4 µs        | **Fastest**      | | vcdiff        | 95.6% saved | 49 µs       | Standard format  |
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/README.md)

> | **gdelta**    | 94.5% saved | 5 µs        | **Fastest**      | | vcdiff        | 93.1% saved | 28 µs       | Standard format  |
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/README.md)

> Ok(vcdiff::encode(base, new, format, true))
>
> — [github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbb…](https://github.com/ImGajeed76/gdelta/blob/2cc0ec87e75cd4e8bb11547d5e531ecbbea475fe/benches/comprehensive.rs)

> High-level bindings to open-vcdiff
>
> — [docs.rs/vcdiff/0.1.0/vcdiff/](https://docs.rs/vcdiff/0.1.0/vcdiff/)

> | vcdiff (xdelta3)  | 97 bytes     | 0.0276            | 97.2%       | 15 µs         | 3 µs          |
>
> — [github.com/ImGajeed76/xpatch/blob/12493fb2d4e799ed7f6826f622bf09cb4…](https://github.com/ImGajeed76/xpatch/blob/12493fb2d4e799ed7f6826f622bf09cb420c4622/README.md)

</details>
