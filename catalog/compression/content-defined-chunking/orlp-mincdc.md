# MinCDC (content-defined chunking, against FastCDC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Content-defined chunking](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Zlib` · 🟢 active

> Minimum-of-window content-defined chunker: 5-9x faster than FastCDC with about the same deduplication and a bounded chunk-size distribution.

| | |
|---|---|
| **Beats** | FastCDC 2020 from the fastcdc crate 3.2, at the same 8 KiB target chunk size |
| **Claimed result** | 8 KiB target, linux-6.0.tar in memory: MinCDCHash4-s 41.3 GB / s (AMD 9950X), 23.8 GB / s (Apple M2 Pro) vs FastCDC-s 6.6 GB / s, 4.1 GB / s; MinCDCHash4-l 44.5 GB / s vs FastCDC-l 5.2 GB / s. Normalized dedup 60.92% vs 61.81% |
| **Workload** | Chunking linux-6.0.tar held in memory (speed), and all Linux 6.x tarballs (dedup ratio), with 8 KiB expected chunks and min/max of ±25% or ±50% |
| **Metric** | throughput (GB/s) and deduplication ratio |
| **Hardware** | AMD Ryzen 9 9950X; Apple M2 Pro |
| **Last commit** | 2025-12-07 |
| **Platforms** | Any Rust target; SIMD-accelerated |
| **Install** | cargo add mincdc |
| **Links** | [repository](https://github.com/orlp/mincdc) · [documentation](https://docs.rs/mincdc) · [benchmark](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md) |

## Verdict

Chunking linux-6.0.tar in memory at an 8 KiB target, MinCDC ran at 41-45 GB/s on a Ryzen 9950X against FastCDC's 5.2-6.6 GB/s, and 15.7-26.1 GB/s against 3.2-4.1 GB/s on an M2 Pro, about 5-9x (derived from page data). Its deduplication across all Linux 6.x tarballs, normalised to equal mean chunk size, is within about one point of FastCDC's (60.5-61.6% vs 61.8%), and its chunk sizes stay inside the configured range where FastCDC has a long tail.

**Why tier A:** First-party, but the benchmark program (examples/chunk_only.rs, with FastCDC as a dev-dependency), the dataset download script and both machines are public, and dedup ratios are normalised for chunk size; no rustc version or build flags are stated.

## Use it when

- Deduplicating backups, sync or storage systems where chunking throughput is the bottleneck
- You want chunk sizes strictly bounded by min and max

## Skip it when

- You need chunk boundaries compatible with an existing FastCDC or Rabin-chunked store

## How it is fast

Instead of rolling a hash and testing a mask byte by byte, it picks the boundary at the minimum of a 4-byte window value (optionally hashed with one multiply-add) over the allowed [min, max] range, which vectorises with SIMD.

## What it costs

- Slightly lower normalised dedup than FastCDC on this dataset; MinCDCHash4 is ~10% slower than MinCDC4 but recommended for robustness

## Problems with the evidence

- First-party; single dataset (Linux tarballs)
- Speed measured on one in-memory file

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> MinCDC is several times faster than the commonly used [FastCDC](https://crates.io/crates/fastcdc) while providing a similar amount of deduplicating power.
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md)

> To determine the chunking speed I only chunked `linux-6.0.tar` while the file was loaded into memory to avoid disk overhead.
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md)

> | MinCDCHash4-s | 41.3 GB / s |  23.8 GB / s | 61.08% |            8015 |              60.92% | | MinCDCHash4-l | 44.5 GB / s |  15.7 GB / s | 61.57% |            8221 |              61.57% | | MinCDC4-s     | 41.7 GB / s |  26.1 GB / s | 62.11% |            7383 |              60.52% | | MinCDC4-l     | 42.0 GB / s |  16.9 GB / s | 64.51% |            6436 |              60.69% | | FastCDC-s     …
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md)

> | Algorithm     |   AMD 9950X | Apple M2 Pro | Dedup% | Mean Chunk Size | Dedup% (normalized) |
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md)

> MinCDCHash4 never creates a chunk outside of the specified range, except for the last chunk which may be smaller.
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/README.md)

> fastcdc = "3.2.1"
>
> — [github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f519…](https://github.com/orlp/mincdc/blob/638840e6809274e3e8e9916951d3c3ae4f3f5191/Cargo.toml)

</details>
