# fbz (parallel bzip2, gzip, LZ4, ZIP and tar CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `Apache-2.0` · 🟢 active

> One CLI for bzip2/gzip/LZ4/ZIP/tar that uses all cores; 2-12x faster than the single-threaded system tools, about level with other parallel decoders.

| | |
|---|---|
| **Beats** | The system bzip2, gzip and tar, Info-ZIP zip/unzip 3.0/6.00 and lz4 1.10.0 on macOS, all single-threaded |
| **Claimed result** | Decompression of 80.5 MiB SimpleWiki XML: .bz2 163 ms vs bzip2 1.17 s (7.2x); .zip 18 files 30 ms vs unzip 360 ms (12x); .gz 31 ms vs gzip 76 ms (2.5x); .lz4 55 ms vs 56 ms (1.0x). Compression: .bz2 736 ms vs 3.30 s (4.5x); .gz 147 ms vs 1.40 s (9.5x); .zip 1 file 142 ms vs 1.47 s (10x); .lz4 35 ms vs 29 ms (0.83x). Full SimpleWiki bzip2 decode: fbz 18 threads 2.515 s, crabz2 4.460 s, bzip2 20.310 s, fbz serial 21.279 s |
| **Workload** | Compressing and validating-decompressing the first 84,423,012 bytes of Simple English Wikipedia XML in each format; full Wikipedia dumps for the development comparisons |
| **Metric** | Wall time (single run after one warm-up) |
| **Hardware** | Apple Silicon development machine (model not named; 18 threads in the development runs) |
| **OS** | macOS |
| **Toolchain** | Release build |
| **Last commit** | 2026-12-02 |
| **Platforms** | Portable Rust; Python wheels |
| **Install** | cargo install fbz, or pip install fbz |
| **Links** | [repository](https://github.com/AnswerDotAI/fbz) · [documentation](https://docs.rs/fbz) · [benchmark](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md) |

## Verdict

The README's 2.1-12x wins over bzip2, gzip, tar and zip on an 80.5 MiB file are single timings of a multi-threaded tool against single-threaded ones, and its own development notes show where the speed comes from: decoding the full Simple English Wikipedia, fbz took 2.515 s on 18 threads against bzip2's 20.310 s, but 21.279 s run serially, and crabz2, another parallel Rust decoder, took 3.815 s to fbz's 3.881 s on English Wikipedia streams. On a full 1.57 GiB gzip file fbz took 0.33 s to rapidgzip-rust's 0.36 s. LZ4 is a tie or slower (55 vs 56 ms decoding, 35 vs 29 ms encoding). The numbers hold as stated, but pigz, lbzip2 and rapidgzip are the fair comparison and are not in the headline tables.

**Why tier C:** First-party single observations after one warm-up on an unnamed Apple Silicon machine; the test harness and fixture commands are in the repository.

## Use it when

- Compressing or decompressing large bzip2 or gzip files on multi-core machines where only single-threaded tools are installed
- You want one validated CLI and Python API across bzip2, gzip, LZ4, ZIP and tar

## Skip it when

- LZ4, where it ties or trails the reference lz4
- Single-core environments: serial fbz is no faster than bzip2

## How it is fast

It parallelises every codec: bzip2 blocks are found by scanning for non-byte-aligned markers and decoded speculatively in parallel, gzip decoding follows rapidgzip's approach of starting mid-stream without the 32 KiB history window, gzip and LZ4 encoding split the input into independently encoded segments joined into one standard stream, and ZIP entries are processed concurrently.

## What it costs

- Parallel encoders trade memory for throughput (bounded by --memory-limit, default 1G)
- Legacy randomized bzip2 blocks from before bzip2 0.9.5 are unsupported

## Problems with the evidence

- Headline tables compare against single-threaded tools; pigz, lbzip2 and rapidgzip are absent from them
- Single observations on one unnamed Apple Silicon machine
- The development tables are described by the project as research comparisons, not a CLI ranking

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> The same 80.5 MiB SimpleWiki XML payload is used in every row with automatic thread selection. Each CLI is warmed once, then measured once on the primary Apple Silicon development machine.
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.bz2` | 163 ms | `bzip2`: 1.17 s | 7.2x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.zip` (18 files) | 30 ms | `unzip`: 360 ms | 12x | | `.gz` | 31 ms | `gzip`: 76 ms | 2.5x | | `.tar.gz` | 57 ms | `tar`: 118 ms | 2.1x | | `.lz4` | 55 ms | `lz4`: 56 ms | 1.0x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.bz2` | 736 ms | `bzip2`: 3.30 s | 4.5x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.gz` | 147 ms | `gzip`: 1.40 s | 9.5x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.zip` (1 file) | 142 ms | `zip`: 1.47 s | 10x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | `.lz4` | 35 ms | `lz4`: 29 ms | 0.83x |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> The familiar reference CLIs are the system `bzip2`, `gzip`, and `tar`; Apple Info-ZIP `zip`/`unzip` 3.0/6.00; and Homebrew `lz4` 1.10.0.
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> `fbz` validated the stream in 0.33 seconds, compared with 0.36 seconds for a local `rapidgzip-rust` checkout and 1.37 seconds for Apple `gzip`.
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> All results are single local release-mode observations after one untimed warm-up, not statistical aggregates.
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/README.md)

> | fbz | parallel, 18 threads, streaming sink | 2.515 | | crabz2 0.4.0 | parallel | 4.460 | | bzip2 | serial CLI | 20.310 |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/DEV.md)

> | fbz | serial, in process | 21.279 |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/DEV.md)

> | crabz2 0.4.0 | parallel, in process | 3.815 | | fbz | parallel, 18 threads, in process | 3.881 |
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/DEV.md)

> The tables record distinct implementation experiments, not a user-facing CLI ranking.
>
> — [github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6…](https://github.com/AnswerDotAI/fbz/blob/65246a8273e8a86be7b4ef03352ba6500f6e6daf/DEV.md)

</details>
