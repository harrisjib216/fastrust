# mutagen-rs (Rust audio-tag reader with a mutagen-compatible Python API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `MIT` · 🟡 stale

> Rust reimplementation of Python's mutagen tag reader; real parsing looks 10-20x faster than pure-Python mutagen, but the advertised 100-300x measures its own result caches.

| | |
|---|---|
| **Beats** | Python's pure-Python mutagen library, parsing the same MP3, FLAC, OGG and MP4 files |
| **Claimed result** | README cold single-file: MP3 0.279 vs 0.0010 ms/file (270x), FLAC 110x, OGG 270x, MP4 310x; batch 78-220x. Benchmark history: baseline 18.5x MP3, 7.5x FLAC, 12.1x OGG, 15.5x MP4; latest run (2026-02-05_17-04-47) 19.9x, 8.5x, 11.5x, 17.1x, 20.9x auto |
| **Workload** | Opening an audio file and reading all tags plus stream info, iterating every key and value, through the Python API; batch mode over 40 copies of each test file |
| **Metric** | ms per file (Python timing loop); Criterion ns per parse for the lofty-rs comparison |
| **Hardware** | Unstated ('our development hardware') |
| **Measured** | 2026-02-05 |
| **Last commit** | 2026-02-10 |
| **Platforms** | Python wheels; Rust crate |
| **Install** | pip install mutagen-rs, or cargo add mutagen-rs |
| **Links** | [repository](https://github.com/AiBrush/mutagen-rs) · [documentation](https://docs.rs/mutagen-rs) · [benchmark](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/benchmarks/SUMMARY.md) |

## Verdict

The '100-300x faster cold reads' are not cold parses: the README's own methodology says a 'cold' read clears only a result cache while file bytes and parsed templates persist, so repeated reads of the same file return a PyDict_Copy of cached data. The repository's benchmark history shows what parsing costs: its baseline run was 7.5-18.9x faster than mutagen per file, two intermediate runs on the same day reached 49.6-151x, and the latest recorded run is back at 8.5-20.9x; the README kept the peak figures. The batch numbers add rayon threads and stat-based dedup of 40 copies per file, and the lofty-rs comparison is lazy parse against full parse. A real 10-20x over pure Python is plausible; 100-300x is a cache benchmark.

**Why tier C:** First-party; the Python and Criterion harnesses and dated result files are in the repository, but no hardware, Python or mutagen version is given and the headline mode measures cache hits.

## Use it when

- Scanning large music libraries from Python where mutagen's pure-Python parsing is the bottleneck
- Re-reading the same files repeatedly in a long-running process, where its caches do help

## Skip it when

- You need mutagen's full format coverage (APE, ASF, AIFF, WavPack and others) or exact behaviour
- One-shot reads of files that change, where the caches give nothing

## How it is fast

Native parsing of ID3, Vorbis comments and MP4 atoms with lazy frame decoding, plus three cache layers (result, parsed template, file bytes) and rayon-parallel batch reads with stat-based dedup; the caches, not parsing, produce the headline numbers.

## What it costs

- Cached data can be stale if a file changes on disk between reads

## Problems with the evidence

- 'Cold' reads keep parsed templates and file data cached between iterations
- Batch figures include multi-core parallelism and dedup of duplicate files
- The lofty-rs comparison is lazy parsing against full parsing, as the README notes
- No hardware or version details; single author; no commits since February 2026

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Drop-in replacement for Python's [mutagen](https://github.com/quodlibet/mutagen) with **100-300x faster cold reads** and **100-350x faster** cached/batch processing.
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> | MP3    | 0.279 ms/file   | 0.0010 ms/file  | **270x** | | FLAC   | 0.112 ms/file   | 0.0010 ms/file  | **110x** | | OGG    | 0.220 ms/file   | 0.0008 ms/file  | **270x** | | MP4    | 0.247 ms/file   | 0.0008 ms/file  | **310x** |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> Cold reads use a three-tier cache: result cache (cleared by `clear_cache()`) → template cache (persists) → file cache (persists). First read parses from disk; subsequent cold reads return `PyDict_Copy` of cached templates.
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> Batch speedup includes benefits from rayon parallelism (multi-core) and stat-based dedup, not just faster parsing.
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> The lofty-rs comparison is lazy-parse vs full-parse, so the speedup partly reflects deferred work rather than eliminated work.
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> | OGG    | 120   | 0.303 ms/file   | 0.0039 ms/file   | **78x**  |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> | Auto   | 1520  | 0.380 ms/file   | 0.0017 ms/file   | **220x** |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> Cold/warm benchmarks run on our development hardware.
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/README.md)

> | `2026-02-05 (baseline)` | 18.5x | 7.5x | 12.1x | 15.5x | 18.9x |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/benchmarks/SUMMARY.md)

> | `2026-02-05_14-36-28` | **106.5x (+88.7)** | 49.6x (+42.1) | **139.2x (+127.2)** |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/benchmarks/SUMMARY.md)

> | `2026-02-05_15-17-15` | **104.2x (-2.3)** | 60.5x (+10.9) | **151.0x (+11.8)** |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/benchmarks/SUMMARY.md)

> | `2026-02-05_17-04-47` | 19.9x (-84.3) | 8.5x (-52.0) | 11.5x (-139.5) | 17.1x (-95.8) | 20.9x (-106.4) |
>
> — [github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4…](https://github.com/AiBrush/mutagen-rs/blob/fe95d9cf6e4e4e4353ce831a9eea92f4e73fbd16/benchmarks/SUMMARY.md)

</details>
