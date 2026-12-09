# javaid (Checkstyle-compatible Java linter, against Checkstyle)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `LGPL-2.1-or-later` · 🟢 active

> Rust reimplementation of the Checkstyle modules in Google's and Sun's bundled configs, with identical findings, 3.6x-5.7x faster per thread and 22x-38x faster on 16 threads, in a tenth of the memory.

| | |
|---|---|
| **Beats** | Checkstyle 14.4.0 on OpenJDK 21 with default JVM settings (single-threaded), running its bundled google_checks.xml and sun_checks.xml |
| **Claimed result** | Wall seconds, Checkstyle 14.4.0 vs javaid 1 thread vs 16 threads: Google config, Guava 67.9 s vs 18.2 s (3.7x) vs 2.88 s (24x); Google, Spring 153.6 s vs 26.8 s (5.7x) vs 4.06 s (38x); Sun, Guava 43.3 s vs 12.0 s (3.6x) vs 1.94 s (22x); Sun, Spring 72.4 s vs 17.1 s (4.2x) vs 2.67 s (27x). One file: 1.0 to 1.3 s vs 9 to 15 ms |
| **Workload** | Linting Guava (3,277 files) and Spring Framework (9,293 files) with Checkstyle's bundled Google (106 modules) and Sun (73 modules) configurations; and one file, Guava's Joiner.java, from process start |
| **Metric** | wall-clock seconds (median of 3 runs for javaid, 2 for Checkstyle) and peak RSS |
| **Hardware** | Intel Core i7-10700 (8 cores, 16 threads) desktop, load average 2 to 5 |
| **OS** | Linux 7.0 |
| **Toolchain** | javaid 1.0.x release build (Rust 1.96, edition 2024); OpenJDK 21.0.12 |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-11-05 |
| **Platforms** | Any platform with a Rust toolchain (no prebuilt binaries yet) |
| **Install** | cargo install javaid |
| **Links** | [repository](https://github.com/rsmb7z/javaid) · [documentation](https://docs.rs/javaid) · [benchmark](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/bench/results/full-configs.md) |

## Verdict

With the full bundled Google and Sun configurations on Guava (3,277 files) and Spring Framework (9,293 files), javaid produced the same findings as Checkstyle and was 3.6x-5.7x faster on one thread (the like-for-like comparison, since Checkstyle is single-threaded) and 22x-38x faster on 16 threads, in 37-400 MB instead of 3.0-3.9 GB. A one-file run takes 9-15 ms instead of 1.0-1.3 s, mostly JVM start-up.

**Why tier A:** First-party, but the timing script, raw TSV, pinned corpus commits, CPU, JDK, OS and date are published, and findings were verified identical; the machine was an ordinary desktop under light load and Checkstyle was timed only twice.

## Use it when

- Checkstyle is a slow step in CI or pre-commit hooks on a large Java codebase
- You want Checkstyle findings in an editor or hook where JVM start-up (about a second) is too slow

## Skip it when

- Your checkstyle.xml uses modules beyond the 128 javaid implements, or custom Checkstyle checks; unsupported modules are reported and skipped
- You need Checkstyle's own output formats or plugin integrations

## How it is fast

A native binary parses Java with tree-sitter and runs every configured check on each file in one pass, spreading files across threads; Checkstyle starts a JVM, builds its own AST per file and runs on one thread with a multi-gigabyte heap.

## What it costs

- A separate implementation that must track Checkstyle releases (matches 14.4.0)
- Javadoc parse-error lines that Checkstyle prints are left out

## Problems with the evidence

- One desktop machine with background load; Checkstyle was timed twice per configuration
- Parity is verified on Guava and Spring with the two bundled configs; other configurations may expose differences
- LGPL-2.1-or-later, like Checkstyle

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Point it at your existing `checkstyle.xml` and get the findings Checkstyle 14.4.0 prints, in a fraction of the time.
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/README.md)

> Measured 2026-11-05 on an i7-10700 (8 cores, 16 threads), OpenJDK 21.0.12, Linux 7.0. A desktop, not an isolated lab machine: load average was 2 to 5 from ordinary desktop apps.
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/bench/results/full-configs.md)

> | Google, Guava | 67.9 s | 18.2 s (3.7x) | 2.88 s (24x) | | Google, Spring | 153.6 s | 26.8 s (5.7x) | 4.06 s (38x) | | Sun, Guava | 43.3 s | 12.0 s (3.6x) | 1.94 s (22x) | | Sun, Spring | 72.4 s | 17.1 s (4.2x) | 2.67 s (27x) | | Peak memory | 3.0 to 3.9 GB | 37 to 300 MB | 190 to 400 MB | | One file (`Joiner.java`), process start to exit | 1.0 to 1.3 s | 9 to 15 ms | not applicable |
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/README.md)

> Checkstyle runs on one thread, so the one-thread column is the like-for-like comparison.
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/README.md)

> Wall-clock seconds, median of 3 runs (javaid) and 2 runs (Checkstyle).
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/bench/results/full-configs.md)

> With Checkstyle's   bundled Google and Sun configs, zero differences on Guava and Spring Framework: 1,778,237 findings   with Google's, 1,696,055 with Sun's
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/README.md)

> built and tested with Rust 1.96; the crate uses edition 2024
>
> — [github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4eb…](https://github.com/rsmb7z/javaid/blob/19a115ca3d19c05fec4e9352ac63f578cc4ebcfd/README.md)

</details>
