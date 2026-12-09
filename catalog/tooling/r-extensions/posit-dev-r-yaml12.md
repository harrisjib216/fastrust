# yaml12 (YAML 1.2 for R, in Rust via savvy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (savvy) with R wrappers` · `MIT` · 🟢 active

> A Rust-based YAML 1.2 reader and writer for R that is 2-3.5x faster than the yaml package on ordinary files and avoids yaml's blow-up on multi-megabyte documents.

| | |
|---|---|
| **Beats** | The yaml package (libyaml-based, YAML 1.1), the standard R YAML reader and writer |
| **Claimed result** | Read, median: 840-byte file 33.3µs vs 116.3µs; 13697028-byte file 462.8ms vs 57.7s (about 125x, derived from page data). Write, median: 13296-byte object 54.9µs vs 146.4µs; largest object 6.12ms vs 12.12ms |
| **Workload** | Reading and writing YAML documents made of one mixed node (strings, block string, booleans, integers, floats, null) repeated 2^1 to 2^15 times |
| **Metric** | median time (bench::mark) |
| **Hardware** | not stated |
| **Toolchain** | bench::mark in a pkgdown article; release profile lto = true, codegen-units = 1 (rustc >= 1.71); R version not stated |
| **Last commit** | 2026-08-26 |
| **Platforms** | R (CRAN; source builds need a Rust toolchain) |
| **Install** | install.packages("yaml12") |
| **Links** | [repository](https://github.com/posit-dev/r-yaml12) · [documentation](https://posit-dev.github.io/r-yaml12/) · [benchmark](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html) |

## Verdict

The package's benchmark article shows yaml12 faster than yaml at every file size: about 2-3.5x on small and medium files, widening to 57.7 s vs 0.46 s on a 13.7 MB file where yaml's read time grows faster than linearly, and about 2x on writes.

**Why tier C:** First-party (Posit); the full bench::mark code and output are in the rendered article, but the machine, R version and date of the render are not stated.

## Use it when

- Reading large YAML files from R
- You want YAML 1.2 semantics (yes/no are strings, not booleans)

## Skip it when

- Code that depends on YAML 1.1 behaviour or yaml's handler hooks
- Tiny config files where both take microseconds

## How it is fast

Parsing and emitting are done in Rust by a patched fork of the saphyr YAML library, and R vectors are built directly through savvy. The article does not analyse why the yaml package slows down super-linearly on large files; yaml12 scales roughly linearly with size.

## What it costs

- Building from source needs a Rust toolchain
- Different defaults and semantics from yaml

## Problems with the evidence

- One synthetic document shape repeated; real files with deep nesting may differ
- No hardware or R version is given for the rendered results
- YAML 1.2 and 1.1 differ semantically, so the two packages do not always return the same objects

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Compare yaml12 and yaml for reading and writing YAML over a range of document sizes.
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml12::read_… 840 32.1µs 33.3µs
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml::read_ya… 840 102.4µs 116.3µs
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml12::read_… 13697028 431.7ms 462.8ms
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml::read_ya… 13697028 57.7s 57.7s
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml12::write_… 13296 b… 53.9µs 54.9µs
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml::write_ya… 13296 b… 135.5µs 146.4µs
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml12::write_… 1695792… 6.08ms 6.12ms
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> yaml::write_ya… 1695792… 12ms 12.12ms
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

> saphyr = { git = "https://github.com/t-kalinowski/saphyr", branch = "r-patched" }
>
> — [github.com/posit-dev/r-yaml12/blob/4c37a8b6cab48cb6f8d85ef51dd79316…](https://github.com/posit-dev/r-yaml12/blob/4c37a8b6cab48cb6f8d85ef51dd79316db36eda2/src/rust/Cargo.toml)

> Across all tested file sizes and for this workload, yaml12 is faster than yaml at reading and writing YAML.
>
> — [posit-dev.github.io/r-yaml12/articles/benchmarks.html](https://posit-dev.github.io/r-yaml12/articles/benchmarks.html)

</details>
