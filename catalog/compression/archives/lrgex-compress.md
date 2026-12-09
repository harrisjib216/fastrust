# LRGEX Compress (Windows right-click zstd archiver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Explorer right-click zstd archiver; 1.7x 7-Zip's fastest preset on average, but only ahead on data that does not compress.

| | |
|---|---|
| **Beats** | 7-Zip at its fastest preset (-mx=1); also WinRAR -m1 and Windows' built-in Compress-Archive |
| **Claimed result** | Overall LRGEX 235.6 MB/s vs 7-Zip 138.0 MB/s (1.7× faster). Large files (3.6 GB): 497 vs 135 MB/s; mixed (1.4 GB): 314 vs 130 MB/s, both at ratio 1.005; already compressed (1 GB): 257 vs 122 MB/s. Highly compressible (270 MB): 100 vs 275 MB/s; many small files (10K): 19 vs 38 MB/s. 7-Zip extracts 1.6×–6.9× faster. 7-Zip is 2.75x faster on highly compressible data (derived from page data) |
| **Workload** | Compressing five datasets (3.6 GB of large files, 1.4 GB mixed content, 1 GB already-compressed data, 270 MB highly compressible data, 10,000 small files), each tool at its fastest preset, five runs per combination, archives extracted and verified by file count and size |
| **Metric** | compression throughput in MB/s (median of 5 runs); overall is the mean over all 25 runs per tool |
| **OS** | Windows |
| **Toolchain** | LRGEX Compress default (zstd); 7-Zip -mx=1; WinRAR -m1 -r; Windows Compress-Archive Fastest. Versions not stated |
| **Last commit** | 2026-09-19 |
| **Platforms** | Windows |
| **Install** | LRGEX-Compress-setup.exe from the GitHub releases, or choco install lrgex-compress |
| **Links** | [repository](https://github.com/LRGEX/Compress) · [documentation](https://github.com/LRGEX/Compress#readme) · [benchmark](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md) |

## Verdict

The 1.7x overall figure comes from averaging throughput across five datasets, and LRGEX wins only on the three where nothing compresses: on the large-files, mixed and already-compressed sets every tool's ratio is 1.00-1.16, so the comparison is mostly how quickly each tool copies incompressible bytes. On the two sets that do compress, 7-Zip's fastest preset is 2.75x faster on highly compressible data (275 against 100 MB/s) and 2x faster on 10,000 small files (38 against 19 MB/s), and 7-Zip extracts 1.6x-6.9x faster everywhere, as the README itself reports.

**Why tier C:** First-party table with per-dataset times, sizes and integrity checks, five runs and medians, and the competitors' flags; no hardware, Windows version, date, dataset contents or benchmark script are published.

## Use it when

- You bundle large, already-compressed files (videos, installers, images) on Windows and want the archive made quickly
- You want a right-click tool that also extracts zip, rar and 7z without 7-Zip or WinRAR installed

## Skip it when

- Your data compresses well or is many small files, where 7-Zip -mx=1 was 2-2.75x faster in the same table
- Extraction speed matters: 7-Zip extracted 1.6x-6.9x faster
- The recipient does not have LRGEX: .zgx is its own format

## How it is fast

It writes its own .zgx format with Zstandard across all cores at a fixed speed-first setting, and on incompressible input (video, already-compressed files) zstd passes data through faster than 7-Zip's single-preset path.

## What it costs

- Extraction is slower by design: each file is written under a temporary name and renamed only when complete

## Problems with the evidence

- No hardware, Windows build, tool versions or date stated; datasets not published
- The overall figure is a mean of throughputs dominated by the 3.6 GB incompressible set
- Ratios of about 1.0 on three of five datasets mean little actual compression was measured

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Reproducible compression benchmark: LRGEX Compress vs 7-Zip, WinRAR, and Windows ZIP. Fastest legitimate compression preset for each competitor; zero configuration for LRGEX.
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> | Large files (3.6 GB) | **497** | 135 | 83 | 33 | | Mixed content (1.4 GB) | **314** | 130 | 90 | 32 | | Already compressed (1 GB) | **257** | 122 | 81 | 32 | | Highly compressible (270 MB) | 100 | **275** | 133 | 68 | | Many small files (10K) | 19 | **38** | 7 | 0.4 |
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> ### Overall: LRGEX **235.6 MB/s** · 7-Zip **138.0 MB/s** · WinRAR **78.9 MB/s** · Windows ZIP **32.6 MB/s**
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> **LRGEX is 1.7× faster than 7-Zip overall** — fastest in 3 of 5 real-world categories.
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> **7-Zip extracts faster** (1.6×–6.9× depending on dataset)
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> LRGEX: zero configuration (as shipped) · 7-Zip: `-mx=1` · WinRAR: `-m1 -r` · Windows ZIP: `Compress-Archive Fastest`
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> | LRGEX | Zero configuration | 1390.5 MB | 4.46 | 313.8 | 3.68 | 1.005 | PASS | | 7-Zip | Fastest | 1391 MB | 10.75 | 130 | 1.43 | 1.005 | PASS |
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

> Each application/dataset combination ran **5 times**; **median** published
>
> — [github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de720…](https://github.com/LRGEX/Compress/blob/930054721b061c77a96dd6e40f8cec9de7202339/README.md)

</details>
