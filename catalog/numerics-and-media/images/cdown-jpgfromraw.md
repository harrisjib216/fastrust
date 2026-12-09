# jpgfromraw (embedded JPEG extraction from RAW files, against exiftool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pulls embedded preview JPEGs out of RAW photos about 15x faster than exiftool by reading only the bytes it needs.

| | |
|---|---|
| **Beats** | exiftool -b -JpgFromRaw (Perl), the usual way to pull preview JPEGs out of RAW files |
| **Claimed result** | About 4000 ARW files, cold cache: jpgfromraw 0:29.72 vs exiftool 7:52.87 wall; File system inputs 22956551 vs 316175244; ~386MiB/s vs ~24MiB/s |
| **Workload** | Extracting the largest embedded JPEG from every RAW (ARW) file in a camera SD card directory of about 4,000 files (11.5 GiB of JPEG output), caches dropped before each run |
| **Metric** | wall time and blocks read (/usr/bin/time -v) |
| **Hardware** | SD card reader (model not stated) |
| **OS** | Linux |
| **Last commit** | 2026-11-10 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install jpgfromraw |
| **Links** | [repository](https://github.com/cdown/jpgfromraw) · [documentation](https://docs.rs/jpgfromraw) · [benchmark](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md) |

## Verdict

Extracting the embedded JPEGs from about 4,000 Sony ARW files on an SD card, each run after dropping the page cache, jpgfromraw took 0:29.72 against 7:52.87 for exiftool (about 15.9x, derived from page data) for the same 11.5 GiB of output. The file-system input counts show why: 22,956,551 blocks read against 316,175,244, so exiftool reads most of every RAW file while jpgfromraw reads little beyond the preview. jpgfromraw also processes several files at once, which accounts for some of the gain.

**Why tier C:** First-party single run of each command with /usr/bin/time -v output and the exact command lines; the SD card, reader and CPU are not named and versions of both tools are not given.

## Use it when

- Culling or previewing large batches of RAW photos straight from a memory card
- You only need the camera's embedded JPEG, not a RAW conversion

## Skip it when

- You need exiftool's metadata handling or its broad camera format coverage

## How it is fast

Parses the TIFF/IFD structure to find the largest embedded JPEG and reads only that region, using madvise hints so the kernel does not read ahead through the rest of the RAW file; files are processed concurrently on Tokio tasks.

## What it costs

- Only extracts embedded previews; supports fewer formats than exiftool

## Problems with the evidence

- One run per tool on one card; hardware unnamed
- Part of the gain is concurrency against a single exiftool process

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> In a directory with 4000 files, jpgfromraw extracts JPEGs about 15 times faster than exiftool:
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 0:29.72         File system inputs: 22956551
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 7:52.87         File system inputs: 316175244
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

> % sudo sh -c 'sync; echo 3 > /proc/sys/vm/drop_caches'
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

> jpgfromraw does ~386MiB/s, and exiftool does ~24MiB/s.
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

> Other than that, jpgfromraw also processes multiple files concurrently
>
> — [github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f788016687081857…](https://github.com/cdown/jpgfromraw/blob/ca9862d06fe33bb8b5f78801668708185749f46d/README.md)

</details>
