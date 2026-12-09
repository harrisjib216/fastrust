# count-lines (lc, line counter, against wc -l)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> wc -l replacement that counts a 51 GB file 2.9x faster than GNU wc exactly, or estimates the count in a third of a second.

| | |
|---|---|
| **Beats** | wc -l (GNU coreutils and the macOS BSD wc), and rg -c '' |
| **Claimed result** | 51 GB, 1 billion lines, cold, Apple M1 Max: lc --exact 7.7 s vs GNU wc -l 22.5 s (2.9x slower) vs macOS wc -l 53.3 s (6.9x slower) vs rg -c '' 40.0 s; lc --estimate 0.36 s |
| **Workload** | Counting newlines in one 51 GB generated text file with 1 billion lines of 1-99 random letters, nothing cached |
| **Metric** | wall time |
| **Hardware** | Apple M1 Max, fast SSD |
| **OS** | macOS |
| **Last commit** | 2026-11-04 |
| **Platforms** | Any platform Rust supports |
| **Install** | cargo install count-lines |
| **Links** | [repository](https://github.com/stringertheory/count-lines) · [documentation](https://docs.rs/count-lines) · [benchmark](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/README.md) |

## Verdict

Counting a 51 GB, 1-billion-line file from a cold cache on an M1 Max, lc --exact took 7.7 s against 22.5 s for GNU wc -l, 53.3 s for macOS wc -l and 40.0 s for rg -c ''. The exact path is a single-threaded 64 KiB read loop with the bytecount crate's SIMD newline count, so the gain is from larger reads and vectorised counting, not threads. The 21x '--estimate' figure (0.36 s) is a different, approximate answer from sampling 160 MB of the file; it is off by up to several percent on unevenly distributed lines, which the README documents.

**Why tier C:** First-party; one machine and one file, but the exact code path, the Criterion bench that generates the 1-billion-line fixture and the accuracy tables are public; no tool versions or rustc version are stated.

## Use it when

- Counting lines of very large files, especially on macOS where BSD wc is slow
- A quick approximate count of a multi-GB file is enough

## Skip it when

- You need wc's other counts (words, bytes, characters)
- Estimates on files with very uneven line lengths, or on hard disks and network storage where random reads are slow

## How it is fast

The exact count reads 64 KiB blocks and counts newlines with bytecount's SIMD routines; the estimate reads 2,500 random 64 KB chunks and scales the line density to the file size.

## What it costs

- Estimates are approximate (typical error 0.02% to 5.4% depending on line distribution)

## Problems with the evidence

- One machine and one generated file
- Files over 2 GB are estimated by default unless --exact is passed

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Time to count a 51GB file with 1 billion lines on an Apple M1 Max, starting with nothing in memory:
>
> — [github.com/stringertheory/count-lines/blob/6325e5631143e94790276863…](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/README.md)

> | `wc -l` (macOS) | 53.3 s | 6.9x slower | | `rg -c ''` | 40.0 s | 5.2x slower | | `wc -l` (GNU) | 22.5 s | 2.9x slower | | `lc --exact` | 7.7 s | | | `lc --estimate` | 0.36 s | 21x faster |
>
> — [github.com/stringertheory/count-lines/blob/6325e5631143e94790276863…](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/README.md)

> | Lines of about 1MB each | 5.4% | 15% |
>
> — [github.com/stringertheory/count-lines/blob/6325e5631143e94790276863…](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/README.md)

> count += bytecount::count(&buffer[..bytes_read], b'\n') as u64;
>
> — [github.com/stringertheory/count-lines/blob/6325e5631143e94790276863…](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/src/lib.rs)

> const CHUNK_SIZE: usize = 1 << 16; // 64KB
>
> — [github.com/stringertheory/count-lines/blob/6325e5631143e94790276863…](https://github.com/stringertheory/count-lines/blob/6325e5631143e947902768633278eb072f1bb264/src/lib.rs)

</details>
