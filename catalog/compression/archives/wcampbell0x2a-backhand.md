# backhand (unsquashfs-backhand, SquashFS extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust SquashFS reader/writer whose unsquashfs is up to 1.7x faster than squashfs-tools on small firmware images and uses about 40-50% less heap, but slower on an AppImage.

| | |
|---|---|
| **Beats** | squashfs-tools unsquashfs 4.7.5 (C) for wall time; unsquashfs 4.6.1 for peak heap |
| **Claimed result** | unsquashfs-backhand (dist, glibc) vs squashfs-tools unsquashfs 4.7.5, mean wall time: OpenWrt ath79 image 27.3 ms vs 46.2 ms; OpenWrt ipq40xx image 27.1 ms vs 47.4 ms; 2611E3.squashfs 47.2 ms vs 72.0 ms; ubifs rootfs 84.6 ms vs 98.7 ms; crates-io.squashfs 6.4 ms vs 7.8 ms; airootfs.sfs 0.958 s vs 1.249 s; but 870D97.squashfs 70.7 ms vs 68.9 ms and Plexamp-4.6.1.AppImage 131.8 ms vs 78.6 ms. Peak heap: 46.3MB vs 79.2MB and 63.8MB vs 120.4MB |
| **Workload** | Extracting eight SquashFS images (OpenWrt firmware, vendor images, an AppImage, an Arch ISO rootfs, a crates.io snapshot) to a temporary directory, page cache dropped before each run |
| **Metric** | mean wall time (hyperfine); peak heap (heaptrack) |
| **Hardware** | AMD Ryzen 7 9800X3D (8 cores / 16 threads) |
| **OS** | Arch Linux |
| **Toolchain** | cargo +stable, --profile=dist with xz/zstd/gzip/parallel features (glibc and musl targets, with and without -C target-cpu=native); squashfs-tools from the distribution package |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows (library and CLI); benchmarks are x86_64 Linux only |
| **Install** | cargo add backhand (library) or cargo install backhand-cli (unsquashfs-backhand) |
| **Links** | [repository](https://github.com/wcampbell0x2a/backhand) · [documentation](https://docs.rs/backhand) · [benchmark](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md) |

## Verdict

On the maintainer's eight-image table the default glibc build of unsquashfs-backhand beats squashfs-tools on six images, by 1.2x to 1.7x on the OpenWrt firmware images (27.3 ms vs 46.2 ms; 47.2 ms vs 72.0 ms), but it is slightly slower on 870D97.squashfs (70.7 ms vs 68.9 ms) and 1.7x slower on the Plexamp AppImage (131.8 ms vs 78.6 ms). Peak heap is clearly lower on both images measured.

**Why tier A:** The comparison script (bench.bash, hyperfine with cache drops and warmups) and the cargo flags are in the repository, and BENCHMARK.md lists the CPU and OS; the rustc version is only given as "+stable". First-party.

## Use it when

- Extracting or inspecting router/IoT firmware SquashFS images, including vendor variants (custom magic, endianness, compressors) that squashfs-tools rejects
- Embedding SquashFS reading or writing in a Rust program instead of shelling out

## Skip it when

- Extracting larger desktop images such as AppImages, where squashfs-tools was 1.7x faster in the same run
- You need SquashFS features backhand does not write, such as v3 images (read-only support)

## How it is fast

Parallel decompression of data blocks (the parallel feature), feature-gated codecs so the binary carries only what it needs, and a dist profile with LTO; it reads the whole image through its own Rust parser instead of squashfs-tools' C code.

## What it costs

- Fewer squashfs-tools options (no xattr filtering, limited v3 write support)

## Problems with the evidence

- The authors warn it is not a like-for-like comparison: backhand and its compression libraries are built with LTO, squashfs-tools comes from the distribution package
- Wall time was measured against unsquashfs 4.7.5 but the heap table against 4.6.1
- Most images extract in tens of milliseconds, so differences of a few milliseconds are near the run-to-run spread hyperfine reports
- Maintainer-run benchmark on a single machine

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-09</summary>

> This is not meant to be a perfect benchmark against squashfs-tools. Certain features such
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> Model name:                AMD Ryzen 7 9800X3D 8-Core Processor
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> These benchmarks are created from `bench.bash`, on the following CPU running arch linux:
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `openwrt-22.03.2-ipq40xx-generic-netgear_ex6100v2-squashfs-factory.img`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `2611E3.squashfs`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `crates-io.squashfs`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `airootfs.sfs`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `img-1571203182_vol-ubi_rootfs.ubifs`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ## Wall time: `backhand/unsquashfs` vs `squashfs-tools/unsquashfs-4.7.5`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `openwrt-22.03.2-ath79-generic-tplink_archer-a7-v5-squashfs-factory.bin`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 27.3 ± 1.2 | 25.4 | 30.7 | 1.03 ± 0.07 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 46.2 ± 5.2 | 36.6 | 56.9 | 1.75 ± 0.21 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 27.1 ± 1.0 | 25.1 | 29.9 | 1.02 ± 0.06 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 47.4 ± 5.6 | 38.8 | 59.1 | 1.79 ± 0.22 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 70.7 ± 2.0 | 67.1 | 74.6 | 1.03 ± 0.08 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 68.9 ± 4.8 | 61.6 | 79.2 | 1.00 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 84.6 ± 3.2 | 81.0 | 91.5 | 1.01 ± 0.06 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 98.7 ± 4.0 | 91.8 | 104.0 | 1.18 ± 0.07 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 47.2 ± 1.8 | 43.7 | 51.5 | 1.00 ± 0.07 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 72.0 ± 4.3 | 63.4 | 80.9 | 1.53 ± 0.13 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ### `Plexamp-4.6.1.AppImage`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 131.8 ± 1.6 | 129.5 | 134.6 | 1.68 ± 0.15 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 78.6 ± 7.0 | 70.1 | 92.2 | 1.00 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 6.4 ± 0.1 | 6.1 | 6.7 | 1.16 ± 0.03 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 7.8 ± 0.1 | 7.3 | 8.0 | 1.41 ± 0.04 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `backhand-dist-gnu` | 0.958 ± 0.088 | 0.902 | 1.129 | 1.04 ± 0.10 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> | `squashfs-tools` | 1.249 ± 0.005 | 1.237 | 1.254 | 1.36 ± 0.03 |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> ## Heap Usage: `backhand/unsquashfs` vs `squashfs-tools/unsquashfs-4.6.1`
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> backhand-test/test-assets/test_re815_xev160/870D97.squashfs` | 46.3MB |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> backhand-test/test-assets/test_re815_xev160/870D97.squashfs` | 79.2MB |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> backhand-test/test-assets/test_tplink_ax1800/img-1571203182_vol-ubi_rootfs.ubifs` | 63.8MB |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> backhand-test/test-assets/test_tplink_ax1800/img-1571203182_vol-ubi_rootfs.ubifs` | 120.4MB |
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/BENCHMARK.md)

> FLAGS="--bins --locked --profile=dist --no-default-features --features xz --features zstd --features gzip --features parallel"
>
> — [github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc…](https://github.com/wcampbell0x2a/backhand/blob/8d558cc151f81fb1916818cb34bc689e3d0822f8/bench.bash)

</details>
