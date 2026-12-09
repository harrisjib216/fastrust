# density-rs (Density compression rewritten in Rust, against LZ4 and Snappy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Pure-Rust port of the Density codec: chameleon compresses dickens about 4.6x faster than lz4_flex at a better ratio, with equal decompression speed.

| | |
|---|---|
| **Beats** | lz4_flex 0.11 (raw block API, default safe features) and snap 1.1 (framed streaming API), run by the same divan harness |
| **Claimed result** | dickens (10192446 bytes), fastest run: chameleon compress (1.749x) 2.212 GB/s, decompress 3 GB/s; lion compress (1.966x) 706.5 MB/s; lz4_flex compress (1.585x) 476 MB/s, decompress 2.993 GB/s; snap framed compress (1.607x) 356.4 MB/s, decompress 786.6 MB/s |
| **Workload** | Compressing and decompressing Silesia corpus 'dickens' (10 MB English text) in memory on one core |
| **Metric** | throughput (divan, fastest of 25 samples) |
| **Last commit** | 2025-08-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo add density-rs |
| **Links** | [repository](https://github.com/g1mv/density) · [documentation](https://docs.rs/density-rs) · [benchmark](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log) |

## Verdict

In the repository's single-core in-memory run on Silesia 'dickens', the chameleon algorithm compresses at 2.212 GB/s with a 1.749x ratio against lz4_flex's 476 MB/s at 1.585x, about 4.6x faster at a better ratio, and decompresses at the same speed (3 GB/s vs 2.993 GB/s) (ratio derived from page data). The slower lion mode still compresses at 706.5 MB/s with a 1.966x ratio. The comparison is weaker than it looks in two places: snap is driven through its framed streaming encoder (with CRCs) rather than its raw API, and lz4_flex runs with its default safe-code features, so the LZ4 C library would be a stronger baseline. It is also a single English text file.

**Why tier C:** First-party; the divan benches for all three codecs and a full run log are in the repository, but the machine, OS and toolchain are not stated (the 41 ns timer precision suggests Apple Silicon) and only one file is measured.

## Use it when

- Very fast compression of text-like data where both ends run density-rs
- Compression speed matters more than ecosystem compatibility

## Skip it when

- You need an interoperable format such as LZ4 frame, Snappy or zstd
- Incompressible or binary data, which was not measured

## How it is fast

Works on 4-byte units with small hash dictionaries kept in cache and branch-light predictions, so each step consumes 32 bits rather than one byte.

## What it costs

- Small ecosystem and a format only Density reads

## Problems with the evidence

- One machine, unnamed; one text file
- snap measured through its framed stream API
- lz4_flex rather than the LZ4 C library; the README's third-party squash/lzbench links cover the older C version of Density

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **Density** features an integrated single-core **in-memory benchmark**.
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/README.md)

> Using file ./benches/data/dickens.txt (10192446 bytes)
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log)

> ├─ chameleon                                     │               │               │               │         │ │  ├─ compress/raw      (1.749x)   4.606 ms      │ 5.252 ms      │ 4.725 ms      │ 4.742 ms      │ 25      │ 25 │  │                               2.212 GB/s    │ 1.94 GB/s     │ 2.156 GB/s    │ 2.149 GB/s    │         │ │  ╰─ decompress/raw               3.397 ms      │ 3.567 ms      │ 3.4…
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log)

>    ├─ compress/raw      (1.966x)   14.42 ms      │ 14.79 ms      │ 14.55 ms      │ 14.55 ms      │ 25      │ 25    │                               706.5 MB/s    │ 689.1 MB/s    │ 700.4 MB/s    │ 700.2 MB/s    │         │
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log)

> ╰─ default                                       │               │               │               │         │    ├─ compress/raw      (1.585x)   21.41 ms      │ 22.37 ms      │ 21.79 ms      │ 21.79 ms      │ 25      │ 25    │                               476 MB/s      │ 455.5 MB/s    │ 467.6 MB/s    │ 467.5 MB/s    │         │    ╰─ decompress/raw               3.405 ms      │ 3.667 ms      │ 3.4…
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log)

> ╰─ default                                       │               │               │               │         │    ├─ compress/stream   (1.607x)   28.59 ms      │ 29.17 ms      │ 28.87 ms      │ 28.88 ms      │ 25      │ 25    │                               356.4 MB/s    │ 349.3 MB/s    │ 352.9 MB/s    │ 352.8 MB/s    │         │    ╰─ decompress/stream            12.95 ms      │ 13.64 ms      │ 13.…
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benchmark.log)

> use snap::write::FrameEncoder;
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/benches/snappy.rs)

> lz4_flex = "0.11.5"
>
> — [github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c…](https://github.com/g1mv/density/blob/58938943bb0dfd85b186551a3d1d36cc286f9c1d/Cargo.toml)

</details>
