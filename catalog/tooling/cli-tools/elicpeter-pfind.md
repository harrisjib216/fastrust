# pfind (parallel file finder for macOS APFS, against fd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Four-thread work-stealing file walker tuned for APFS's per-volume directory lock: about 4.7x faster than fd and 2x faster than bfs on a 1M-file tree.

| | |
|---|---|
| **Beats** | fd (fd -t f --no-ignore --hidden), with bfs and ripgrep --files as further references |
| **Claimed result** | Apple M2 Max, 1M-file tree, hyperfine mean of 10: all_files 219 ms vs fd 1074 ms, bfs 486 ms, rg 1080 ms; extension_jpg 220 vs 1058 ms; count_only 211 vs 995 ms (4.71x faster than fd). Smallest lead over the runner-up across 25 cells 1.40x (bfs, extension_jpg / deep) |
| **Workload** | Listing all files or filtering by extension or glob in synthetic trees of 10K to 1M files (flat, 363-deep and 2,000-wide shapes) on an internal APFS volume, page cache warm |
| **Metric** | wall time (hyperfine mean of 10 runs after 3 warm-ups) |
| **Hardware** | Apple M2 Max, 12 cores (8 performance, 4 efficiency), internal SSD |
| **OS** | macOS 26.2 (APFS) |
| **Toolchain** | Release build with LTO and codegen-units = 1 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-07 |
| **Platforms** | macOS (tuned for APFS); builds on Linux with num_cpus workers, untuned |
| **Install** | cargo install pfind |
| **Links** | [repository](https://github.com/elicpeter/pfind) · [documentation](https://docs.rs/pfind) · [benchmark](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md) |

## Verdict

On an M2 Max listing a synthetic one-million-file tree, pfind took 211-225 ms against 995-1074 ms for fd (about 4.7x-4.9x, derived from page data) and 477-755 ms for bfs, with identical file counts. Its own README says it is a narrow tool: no regex or ignore files, nondeterministic order, macOS-only tuning, and the competitors ran with their default thread counts, which the README argues is exactly what APFS's per-volume lock punishes.

**Why tier A:** First-party, but the benchmark harness (benchmark.py, hyperfine) and per-cell results are in the repository, the hardware, OS, build flags and exact competitor command lines are stated, and counts are checked to match.

## Use it when

- Listing or extension-filtering very large file trees on Macs
- Building tools that enumerate APFS volumes and can live without ignore files and regex

## Skip it when

- You need .gitignore handling, regex matching or deterministic output order: use fd
- Linux filesystems, where its tuning has not been measured

## How it is fast

APFS serialises getdirentries64 per volume, so more than about four concurrent readers just queue in the kernel; pfind fixes the worker count at four on macOS, uses a Chase-Lev work-stealing deque per worker, and parks idle workers instead of spinning on yield syscalls.

## What it costs

- Glob matching only (* and ?), no ignore files

## Problems with the evidence

- Synthetic trees of 100-byte files; real trees with ignore rules are a different workload
- fd, rg and bfs ran with default thread counts, not -j 4
- One machine; single 0.1.0 release

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> One-million-file tree, hyperfine 10 runs, 3 warmups, idle system.
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> | all_files       |  219 ms |  486 ms |  1074 ms |  1080 ms | | extension_jpg   |  220 ms |  626 ms |  1058 ms |  1023 ms | | extension_multi |  222 ms |  755 ms |  1045 ms |  1032 ms | | name_glob       |  225 ms |  542 ms |  1064 ms |   891 ms | | count_only      |  211 ms |  477 ms |   995 ms |   972 ms |
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> The smallest gap to the nearest competitor (always `bfs`) is 1.40x on `extension_jpg / deep`; on flat trees the floor lifts to 1.74x (`all_files / small`) and most cells exceed 2x. On `count_only / large` pfind is 4.71x faster than `fd`. Counts match `fd --no-ignore --hidden` exactly at every cell.
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> Apple M2 Max, 12 cores (8 performance plus 4 efficiency), macOS 26.2, internal APFS volume.
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> Both criteria hold for the published binary across all 25 cells (5 scenarios × 5 dataset shapes).
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> | fd     | `fd -t f . <root> --no-ignore --hidden`                    |
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

> If your workload would benefit from regex, gitignore awareness, or deterministic output, use `fd`.
>
> — [github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c60…](https://github.com/elicpeter/pfind/blob/ef31443a42bf4f6c2699f557b2b60a22c601b9ff/README.md)

</details>
