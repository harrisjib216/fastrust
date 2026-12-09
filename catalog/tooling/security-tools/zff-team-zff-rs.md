# zff (forensic container format and zffacquire tooling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Forensic container format with zstd/lz4 chunks; its tool imaged a ~20 GB disk 6.6x faster than ewfacquire in one first-party run, but the published chart is internally inconsistent.

| | |
|---|---|
| **Beats** | ewfacquire 20240506 from libewf writing EWF (E01/Ex01) images, the standard disk-imaging format; also Guymager 0.8.12 and linpmem 3.3-rc1 (AFF4) |
| **Claimed result** | Acquisition of a ~20GB image, seconds: ewfacquire 108.44, ewfacquire (Ex01) 110.21, zffacquire 16.48, with encryption 28.81, with signing 19.49, with lz4 12.11, Guymager 55.33. Read speed: zffacquire Zffv3 image 4.24 GB/s, Zffv2 1.98, xmount on ewfacquire Ex01 1.13, on Guymager E01 1.05. That is 6.6x faster acquisition than ewfacquire and 3.8x faster reads than xmount over an Ex01 image (derived from page data) |
| **Workload** | Imaging a ~20 GB raw disk image (ext4 file system containing a copied Debian 11.2 DVD ISO and its extracted files, otherwise zeros) from internal NVMe, output discarded to /dev/null; then reading the mounted image sequentially with dd |
| **Metric** | time (s) for acquisition; read throughput (GB/s) |
| **Hardware** | AMD Ryzen 7 7800X3D, 32 GB DDR5, Samsung 980 Pro NVMe |
| **OS** | Gentoo Linux |
| **Measured** | 2026-06 |
| **Last commit** | 2026-10-27 |
| **Platforms** | Cross-platform library (MSRV 1.89); zffacquire and zffmount are separate tools |
| **Install** | cargo add zff (the library); the zffacquire tools are distributed separately |
| **Links** | [repository](https://github.com/zff-team/zff-rs) · [documentation](https://docs.rs/zff) · [benchmark](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md) |

## Verdict

The README's chart puts zffacquire at 16.48 s to image a ~20 GB disk against 108.44 s for ewfacquire and 55.33 s for Guymager, and reading the image back at 4.24 GB/s against 1.13 GB/s for an Ex01 image through xmount. But the acquisition chart lists 11 tools and 12 values, so values past the seventh cannot be matched to tools with certainty; ewfacquire ran with its fast deflate setting against zstd; the test image is an ext4 file system holding a Debian DVD's contents with the rest zeros; and the project itself calls the results indicative, from one system and dataset.

**Why tier C:** First-party; commands for every tool, the machine and the image-generation script are given, but zff's version, threads and compression level are not stated and the numbers exist only as chart data.

## Use it when

- You build forensic tooling in Rust and control both acquisition and analysis, so a new format is acceptable
- Acquisition time dominates your workflow and you have the CPU to spare for zstd

## Skip it when

- Images must open in EnCase, FTK, Autopsy or other tools that read E01 but not zff
- Chain-of-custody procedures require an established, court-tested format

## How it is fast

Data is stored in independent chunks compressed with zstd or lz4 instead of EWF's zlib deflate, which compresses and decompresses several times faster; chunking also lets encryption, hashing and deduplication work per chunk, and the format is streamable so acquisition does not need to seek.

## What it costs

- A new format with little support in mainstream forensic suites
- Encryption and signing add time (28.81 s and 19.49 s against 16.48 s)

## Problems with the evidence

- The acquisition chart has 11 labels and 12 bar values, so the linpmem rows (and possibly the last zff row) may be shifted
- ewfacquire was run with -c fast (deflate); the zffacquire compression level and thread count are not given
- The test image is mostly zeros plus Debian DVD content, which favours fast compressors
- The README calls the results indicative, not definitive, from a single system and dataset

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> x-axis "Tool" ["ewfacquire¹", "ewfacquire (Ex01)²", "zffacquire³", "zffacquire (+encryption)⁴", "zffacquire (+data signing)⁵", "zffacquire (lz4)⁶", "Guymager (e01-Image)⁷", "linpmem/aff4 (default settings)⁸", "linpmem/aff4 (default settings with 8 threads)⁹", "linpmem (snappy compression)¹⁰", "linpmem (lz4 compression)¹¹" ]
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> bar [108.44, 110.21, 16.48, 28.81, 19.49, 12.11, 55.33, 133.18, 27.57, 28.38, 15.83, 12.36 ]
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> bar [4.24, 1.98, 1.13, 1.05]
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> x-axis "Tool" ["zffacquire (Zffv3, zstd-Image)¹", "zffacquire (Zffv2, zstd-Image)²", "xmount (ewfacquire Ex01-Image)³", "xmount (guymager e01-Image)⁴" ]
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> The following benchmark was created for a \~20GB prebuilt image
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> - AMD Ryzen 7 7800X3D 8-Core Processor - 32GB DDR5 RAM   - internal Samsung 980 Pro NVMe 1TB
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> ¹using ```ewfacquire example01.dd -t example01_ewf -b 64 -c fast -S 7.9EiB -u```, using ewfacquire 20240506
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> - Benchmarks were conducted on a single system and dataset
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> - Results should be considered **indicative, not definitive**
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/README.md)

> dd if=/dev/zero of=example01.dd count=10485760 bs=2048 status=progress;
>
> — [github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f6…](https://github.com/zff-team/zff-rs/blob/aa4896ad9ffdace6aaf369d0963e211f2f67debc/benchmarks/gen_benchmark_image.sh)

</details>
