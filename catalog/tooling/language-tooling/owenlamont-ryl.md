# ryl (YAML linter and formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> yamllint-compatible YAML linter and formatter in Rust; its pinned benchmark lints 29x-290x faster than yamllint and formats faster than yamlfmt, dprint and Prettier.

| | |
|---|---|
| **Beats** | yamllint 1.38.0 (Python) for linting with extends: default; yamlfmt 0.21.0, dprint 0.64.3 with pretty_yaml 0.6.0, and Prettier 3.10.1 for formatting |
| **Claimed result** | Lint, extends: default, ryl vs yamllint: 1 KiB 2.3 ms vs 67 ms; 9.4 MiB 0.513 s vs 30 s; 1,000 files 22 ms vs 5.34 s; 10,000 files 0.171 s vs 49.6 s. Format (max common work), ryl vs yamlfmt vs dprint + pretty_yaml vs Prettier: 9.4 MiB file 821 ms vs 1.21 s vs 4.82 s vs 9.68 s; 10,000 files 309 ms vs 2.31 s vs 1.27 s vs 29.7 s |
| **Workload** | Linting and formatting pinned real-world YAML drawn from 40 repositories: single files from 1 KiB to 9.4 MiB, and 1 to 10,000 files under 16 KiB; every run on a fresh copy of the inputs with caches off, tool order alternating; median of 10 runs |
| **Metric** | wall time (median of 10 runs); peak RSS (median of 3) |
| **Toolchain** | ryl 0.30.0, yamllint 1.38.0, yamlfmt 0.21.0 (native binary), Prettier 3.10.1, dprint 0.64.3 with pretty_yaml 0.6.0 |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows through PyPI wheels, npm, conda-forge, winget, Scoop and Homebrew; builds from source with Rust 1.100.1 or newer |
| **Install** | uv tool install ryl (or pip install ryl, npm install -g @owenlamont/ryl, cargo install ryl) |
| **Links** | [repository](https://github.com/owenlamont/ryl) · [documentation](https://ryl-docs.pages.dev/) · [benchmark](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md) |

## Verdict

ryl's November 2026 benchmark on pinned real-world YAML has it linting a 1 KiB file in 2.3 ms against yamllint's 67 ms, a 9.4 MiB file in 0.513 s against 30 s, and 10,000 small files in 0.171 s against 49.6 s, 29x, 58x and 290x faster (derived from page data), with the two tools sharing 87,521 of their diagnostics. It also formatted faster than yamlfmt, dprint and Prettier at every size. The README is candid that ryl may use several threads while yamllint uses one, and no machine is named.

**Why tier C:** First-party, but unusually careful: a public script, pinned tool versions, fresh inputs and empty caches per run, alternating order, and a diagnostic-overlap check; the hardware and OS are not stated.

## Use it when

- yamllint takes seconds to tens of seconds over a repository's YAML in CI or pre-commit
- You want one tool for YAML linting and formatting that reads existing .yamllint configuration

## Skip it when

- You need yamllint's exact findings: on the benchmark inputs yamllint reported 255 diagnostics that ryl did not, and ryl 18 that yamllint did not
- YAML 1.1 semantics matter to you: ryl reads YAML as 1.2, so values such as leading-zero integers can be interpreted differently

## How it is fast

ryl is a native binary that parses YAML with a vendored saphyr DOM and runs its yamllint-style rules in Rust, checking many files on several threads. yamllint is a Python program that pays interpreter start-up (most of its 67 ms on a 1 KiB file), tokenises with PyYAML and runs its rules in Python on one thread, so the ratio grows from about 29x on one small file to 290x on 10,000 files.

## What it costs

- Not a byte-for-byte reimplementation of yamllint: some rules report differently
- Under the max-common-work profile yamlfmt used less memory than ryl at small sizes

## Problems with the evidence

- First-party benchmark with no hardware or OS stated
- ryl may use several threads while yamllint and Prettier use one, which accounts for part of the multi-file ratios
- The README says ryl is usable today but edge-case behaviour is still maturing

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | Lint, `extends: default` | 1 KiB | 9.4 MiB | 1,000 files | 10,000 files | | --- | ---: | ---: | ---: | ---: | | ryl | 2.3 ms | 0.513 s | 22 ms | 0.171 s | | yamllint | 67 ms | 30 s | 5.34 s | 49.6 s |
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> | 9.4 MiB file | 821 ms, 174 MiB | 1.21 s, 645 MiB | 4.82 s, 240 MiB | 9.68 s, 1.9 GiB |
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> | 10,000 files | 309 ms, 31 MiB | 2.31 s, 96 MiB | 1.27 s, 45 MiB | 29.7 s, 285 MiB |
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> Median of 10 runs; peak RSS is the median of 3 more:
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> On the benchmark inputs they   share 87,521 diagnostics. yamllint alone reports 255
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> ryl alone reports 18:
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> ryl, dprint and yamlfmt may use several threads, Prettier and yamllint one.
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> | ryl | 0.30.0 | | yamllint | 1.38.0 | | yamlfmt | 0.21.0 | | Prettier | 3.10.1 | | dprint + pretty_yaml | 0.64.3 + 0.6.0 |
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> (98% of the 76,000 YAML files in the 40 pinned repos are under 16 KiB)
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> It is usable today, but edge-case behaviour is still maturing.
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

> ryl reads YAML as 1.2
>
> — [github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7…](https://github.com/owenlamont/ryl/blob/e269e8f2fd95fdf8157e0863b8e8bd9d14d7336d/README.md)

</details>
