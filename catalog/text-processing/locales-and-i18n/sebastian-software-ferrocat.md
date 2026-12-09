# Ferrocat (Gettext PO and ICU catalog toolkit in Rust, with Node.js bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Locales and internationalization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with napi-rs Node.js bindings (npm ferrocat) and a CLI` · `MIT OR Apache-2.0` · 🟢 active

> A Rust Gettext/ICU catalog library that parses PO files about 8x faster than pofile-ts and 500x faster than npm pofile, and updates catalogs about 85x faster than GNU msgmerge.

| | |
|---|---|
| **Beats** | GNU gettext msgmerge for catalog updates; pofile and gettext-parser (npm), pofile-ts, polib and Babel (Python) and gettext/gettext (PHP) for parsing and merging |
| **Claimed result** | README (10k-message gettext catalog, Apple M1 Ultra, median throughput): Parse 1218 MiB/s vs pofile-ts 155, gettext/gettext (PHP) 56, polib 22; Update with new strings 410 MiB/s vs pofile-ts 43, PHP 17, polib 7.2, GNU msgmerge 4.8; Full catalog update 204 MiB/s vs pofile-ts 43, Babel 8.1, polib 7.2, msgmerge 4.7; 'about 4.7x ahead of the fastest non-Ferrocat workflow update and roughly 43x ahead of GNU msgmerge'. Report: npm pofile parse 2.395 MiB/s. |
| **Workload** | File-to-file Gettext catalog workloads on checked-in 10,000-message fixtures (German UI catalog): parse, merge an existing catalog with freshly extracted strings and serialize, and a full update with ICU analysis; median throughput over repeated runs. |
| **Metric** | throughput (MiB/s, median) |
| **Hardware** | Apple M1 Ultra, 64 GB RAM |
| **OS** | macOS arm64 |
| **Toolchain** | rustc 1.99.0 (2026-09-28); Node v24.22.3; Python 3.14.10 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; Node.js through prebuilt bindings |
| **Install** | cargo add ferrocat, or npm install ferrocat |
| **Links** | [repository](https://github.com/sebastian-software/ferrocat) · [documentation](https://ferrocat.dev/performance) · [benchmark](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/README.md) |

## Verdict

On a 10,000-message catalog Ferrocat parsed at 1218 MiB/s against 155 for pofile-ts (the fastest JavaScript parser), 22 for polib and 2.395 for the widely used npm pofile, and updated a catalog with new strings at 410 MiB/s against GNU msgmerge's 4.8 (about 85x, derived from page data). The reports are checked into the repository with rustc, Node, Python and msgmerge versions, and a script ties every README number to a report.

**Why tier A:** Public benchmark harness and committed JSON reports recording the machine (Apple M1 Ultra, 64 GB), rustc 1.99.0, Node v24.22.3, Python 3.14.10 and adapter versions; first-party.

## Use it when

- Build or CI steps parse, merge or update large PO catalogs
- You are on npm pofile or gettext-parser, which are one to two orders of magnitude slower

## Skip it when

- You need msgmerge's fuzzy matching of changed strings, which was switched off for the comparison
- Your catalogs are small, where any of these tools finishes in milliseconds

## How it is fast

PO files are scanned as bytes with a borrowed parser that slices strings out of the input instead of copying them, and merges match messages by exact identity and move them between catalogs rather than cloning them (msgmerge is run with --no-fuzzy-matching, so both do exact merges).

## What it costs

- Native library or addon instead of a pure-JS/Python package
- Its own catalog model and conflict policy differ from GNU gettext tools

## Problems with the evidence

- First-party benchmarks on one machine (Apple M1 Ultra)
- msgmerge runs as a separate process per iteration, so its numbers include process start-up
- README numbers come from the Rust API; the Node bindings add marshaling cost

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The published table below uses the 10k-message gettext catalog from the checked-in benchmark reports (Apple M1 Ultra, median throughput):
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/README.md)

> | Parse | **1218 MiB/s** | 155 | 56 | - | 22 | - | | Update with new strings | **410 MiB/s** | 43 | 17 | - | 7.2 | 4.8 | | Full catalog update | **204 MiB/s** | 43 | - | 8.1 | 7.2 | 4.7 |
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/README.md)

> Ferrocat's full update runs about 4.7x ahead of the fastest non-Ferrocat workflow update and roughly 43x ahead of GNU `msgmerge`.
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/README.md)

> "system_label": "Apple M1 Ultra (64 GB RAM, macOS arm64)",
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/benchmark/results/gettext-official-v1-1aee601.json)

> "rustc_version": "rustc 1.99.0 (b940084d7 2026-09-28)",     "node_version": "v24.22.3",     "python_version": "Python 3.14.10",
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/benchmark/results/gettext-official-v1-1aee601.json)

> "id": "po-parse/gettext-ui-de-10000/pofile",
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/benchmark/results/gettext-official-v1-1aee601.json)

> "median_mib_per_sec": 2.395009470166435,
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/benchmark/results/gettext-official-v1-1aee601.json)

> "generated_at": "2026-11-26T06:13:35.488213Z",
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/benchmark/results/gettext-official-v1-1aee601.json)

> .arg("--no-fuzzy-matching")
>
> — [github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d…](https://github.com/sebastian-software/ferrocat/blob/2cee46a8c654943f474df1d44546ffe9c2de88b9/crates/ferrocat-bench/src/compare/operations.rs)

</details>
