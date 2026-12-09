# gzippy (parallel gzip, against pigz and GNU gzip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Zlib` · 🟢 active

> Rust gzip/pigz drop-in billed as 'the fastest parallel gzip' whose only published pigz comparison has it 5.5% slower at -9 on 4 threads.

| | |
|---|---|
| **Beats** | pigz at matched level and thread count; GNU gzip single-threaded |
| **Claimed result** | README: silesia.tar -9 -p4 vs pigz 1.055x wall (gzippy's time over pigz's, per the sprint log: down from 1.38× and 1.076); 211 MB of logs on an M4: 0.07 s on 14 threads, 0.53 s single-threaded vs GNU gzip 0.58 s; decodes at 300-2000 MB/s |
| **Workload** | A 21-file corpus at nine levels with 1 and 4 threads against gzip, pigz and libdeflate; silesia.tar at level 9 with 4 threads; 211 MB of logs |
| **Metric** | wall time ratio and compressed size |
| **Hardware** | Apple M4 laptop for the single figure; census machine not named |
| **Toolchain** | gzippy 1.0.x |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (install script, Homebrew, Debian packages, AUR) |
| **Install** | cargo install gzippy, or brew install jackdanger/gzippy/gzippy |
| **Links** | [repository](https://github.com/JackDanger/gzippy) · [documentation](https://docs.rs/gzippy) · [benchmark](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/README.md) |

## Verdict

The crate is described as 'The fastest parallel gzip', but the only head-to-head wall-time figure against pigz in the README, silesia.tar at -9 with 4 threads, is '1.055x wall', which the project's own sprint log shows is gzippy's time over pigz's: a loss that shrank from 1.38x to 1.076 and then 1.055. The other numbers are one laptop run, 0.53 s single-threaded against GNU gzip's 0.58 s (about 1.09x, derived from page data), and a 14-thread time with no pigz figure beside it; decompression speed is given with no baseline.

**Why tier C:** First-party; the census is described in a committed sprint log, but the 'frozen box' hardware is not named and the README gives single summary figures rather than the per-cell data.

## Skip it when

- You expect it to beat pigz: the published comparison shows parity to slightly slower
- You need a measured decompression speedup: none is published against gzip, pigz or rapidgzip

## How it is fast

Compression splits input into blocks deflated in parallel with a port of libdeflate's matchfinders plus its own level-1/6 paths and a near-optimal parser at the top levels; decompression ports rapidgzip's approach of finding deflate block boundaries in the compressed stream so it can decode in parallel.

## Problems with the evidence

- '1.055x wall' reads like a speedup in the README's 'How fast' section but is a ratio of gzippy's time to pigz's
- The single-threaded gzip figure is one run on one laptop
- Size: 12 of 1,006 cells, all single-threaded, came out larger than the rival, by at most 1.07%

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> description = "The fastest parallel gzip. Drop-in replacement for gzip and pigz, and a Rust library."
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/Cargo.toml)

> | silesia.tar -9 -p4 vs pigz | 1.055x wall |
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/README.md)

> A single laptop number for feel: 211 MB of logs on an M4, 0.07 s on 14 threads, 0.53 s single-threaded (GNU gzip: 0.58 s). Decodes at 300-2000 MB/s.
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/README.md)

> | size, 1006 cells | 12 fail. All single-threaded. Worst +1.07% |
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/README.md)

> ## 1. pigz L9/T4 — we are 1.38× slower (the biggest wall loss)
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/docs/board/sprint-2026-09-25.md)

> census cell 1.076 → 1.055 on the frozen box
>
> — [github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e…](https://github.com/JackDanger/gzippy/blob/ddba7c31a2c0a6e293b0c904e46a01b3e51f6fa2/docs/board/sprint-2026-09-25.md)

</details>
