# datasusr (DATASUS .dbc reader for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reader for Brazil's DATASUS .dbc health files; about 1.4x to 2.4x faster than healthbR and microdatasus on five real files, at similar peak memory.

| | |
|---|---|
| **Beats** | microdatasus 3.0.0, the established CRAN reader for Brazil's DATASUS files (decompresses .dbc to a temporary .dbf, then foreign::read.dbf); healthbR 0.4.0 works the same way |
| **Claimed result** | Seconds, datasusr vs healthbR vs microdatasus: 50,175 × 113 rows 0.27 / 0.38 / 0.51; 207,921 × 40 0.68 / 1.11 / 1.21; 354,056 × 87 1.70 / 2.50 / 2.88; 792,024 × 37 1.05 / 2.45 / 2.56; 1,281,691 × 60 2.86 / 6.61 / 6.79. Summary: 1.4 to 2.3 times faster than healthbR and 1.7 to 2.4 times faster than microdatasus |
| **Workload** | Reading whole DATASUS .dbc files (SIH, CNES, SIM, SIA extracts; every column) into a data frame, each run in a fresh R process |
| **Metric** | median wall time of three runs, plus peak memory |
| **Hardware** | macOS arm64 (machine not named) |
| **OS** | macOS |
| **Toolchain** | R 4.6.0; datasusr 0.2.1 (datasus-core 0.3.0, LTO, codegen-units 1), healthbR 0.4.0, microdatasus 3.0.0 |
| **Last commit** | 2026-12-05 |
| **Platforms** | CRAN source package (needs Cargo to build); the same datasus-core crate backs a CLI and a Python package |
| **Install** | install.packages("datasusr") |
| **Links** | [repository](https://github.com/StrategicProjects/datasusr) · [documentation](https://strategicprojects.github.io/datasusr/) · [benchmark](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md) |

## Verdict

The README claims a modest margin and its table supports it: on five real DATASUS files from 50,175 to 1,281,691 rows, datasusr took 0.27–2.86 s against microdatasus's 0.51–6.79 s (1.7 to 2.4x) and healthbR's 0.38–6.61 s (1.4 to 2.3x), with the gap growing with file size. Peak memory is not lower across the board: it is up to 19% above healthbR's on the three smaller files.

**Why tier C:** First-party, with the script (benchmarks/readers.R), package and R versions and a median of three fresh-process runs; the machine is given only as macOS arm64.

## Use it when

- Batch-reading many or large DATASUS files (SIA, SIH, SIM) in R
- You only need a few columns of a wide file: select avoids building the rest (0.8 s and 159 MB for 3 of 60 columns on the largest file)

## Skip it when

- You rely on microdatasus's per-system preprocessing functions or healthbR's value labels and dictionaries
- Reading a single small file, where the difference is a fraction of a second

## How it is fast

datasus-core decompresses the PKWare DCL stream and parses the dBase records in one pass in memory, building only the selected columns. microdatasus and healthbR first write a decompressed .dbf to a temporary file and then parse it with foreign::read.dbf, an extra disk round trip and a slower generic parser.

## What it costs

- Needs a Rust toolchain to build from source
- Different post-processing conventions from microdatasus

## Problems with the evidence

- First-party run on one unnamed macOS arm64 machine
- Peak memory is up to 19% higher than healthbR's on the smaller files
- The speedup is modest; downloads from the DATASUS FTP usually dominate end-to-end time

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Both decompress the `.dbc` to a temporary `.dbf` and parse it with `foreign::read.dbf()`. `datasusr` decompresses and parses in one pass over a stream, in compiled code.
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> Reading a whole file, every column (median of three runs, each in a fresh R process; macOS arm64, R 4.6.0; datasusr 0.2.1, healthbR 0.4.0, microdatasus 3.0.0):
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> | `RDPE2401.dbc` (SIH) | 50,175 × 113 | seconds | **0.27** | 0.38 | 0.51 |
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> | `PFPE2402.dbc` (CNES) | 207,921 × 40 | seconds | **0.68** | 1.11 | 1.21 |
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> | `DOSP2022.dbc` (SIM) | 354,056 × 87 | seconds | **1.70** | 2.50 | 2.88 |
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> | `SPPE2601.dbc` (SIH) | 792,024 × 37 | seconds | **1.05** | 2.45 | 2.56 |
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> | `PAPE2401.dbc` (SIA) | 1,281,691 × 60 | seconds | **2.86** | 6.61 | 6.79 |
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> `datasusr` is 1.4 to 2.3 times faster than `healthbR` and 1.7 to 2.4 times faster than `microdatasus`; the gap grows with the file. Its peak memory is up to 19% above `healthbR`'s on the three smaller files and slightly below on the two larger.
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> Reading three of the 60 columns of the largest file with `select` takes 0.8 s and peaks at 159 MB, because columns that are not selected are never built.
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/README.md)

> datasus-core = "=0.3.0"
>
> — [github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad8…](https://github.com/StrategicProjects/datasusr/blob/ddf4f7abca93de983b977ad86e26d1115672da26/src/rust/Cargo.toml)

</details>
