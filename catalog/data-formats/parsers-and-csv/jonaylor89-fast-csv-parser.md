# fast-csv-parser (Rust N-API drop-in for the csv-parser npm package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> A Rust drop-in for csv-parser that is about 1.25x faster on files over 1,000 rows and about 0.6x on tiny files, by its own README.

| | |
|---|---|
| **Beats** | csv-parser 3.2 (mafintosh's streaming CSV parser, a common pure-JavaScript choice), which it mirrors API for API |
| **Claimed result** | large-dataset.csv (7,268 rows, 1.1MB): 47ms against csv-parser's 59ms (1.26x); option-maxRowBytes.csv (4,577 rows, 700KB): 29ms against 36ms (1.24x); files under 100 rows ~0.6x (0.1ms to 0.2ms) |
| **Workload** | Streaming-parsing CSV test fixtures (large-dataset.csv, option-maxRowBytes.csv and files under 100 rows) |
| **Metric** | wall time per file |
| **Hardware** | not stated |
| **Toolchain** | napi-rs addon; csv-parser ^3.2.0 as the baseline; Node.js version not stated |
| **Measured** | 2025-06-21 |
| **Last commit** | 2025-07-03 |
| **Platforms** | Prebuilt napi-rs binaries for Windows, macOS, Linux (glibc and musl, x64/arm/riscv64), FreeBSD and Android |
| **Install** | npm install fast-csv-parser |
| **Links** | [repository](https://github.com/jonaylor89/fast-csv-parser) · [documentation](https://www.npmjs.com/package/fast-csv-parser) · [benchmark](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md) |

## Verdict

The claim is small and the README backs it: 47ms against 59ms on a 7,268-row, 1.1MB file (1.26x) and 29ms against 36ms on 700KB (1.24x). It is equally clear that small files run at about 0.6x because of the Node.js-Rust boundary. A useful data point that moving a streaming CSV parser into Rust buys about a quarter on large inputs.

**Why tier D:** Two first-party timings with no hardware, Node.js version or run counts; a comparison script is committed (benchmark-comparison.js).

## Use it when

- You already use csv-parser on large files and want a no-code-change 20-25% gain

## Skip it when

- Your files are small (under about 10KB, per the README's own recommendation)
- You want large CSV speedups: a parser that avoids per-row JavaScript objects is needed for that

## How it is fast

Row splitting and field decoding (including UTF-16 BOM handling) run in Rust behind the same streaming API, but each chunk still crosses the N-API boundary and rows are materialized as JavaScript objects, which caps the gain and costs about 0.1 ms per file on small inputs.

## What it costs

- A native addon per platform
- About 0.1 ms fixed overhead per file

## Problems with the evidence

- No hardware, Node.js version or run counts
- Only two large-file data points
- Version 0.0.4

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> 🚀 **A high-performance, drop-in replacement for [csv-parser](https://github.com/mafintosh/csv-parser) powered by Rust**
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md)

> ⚡️ **Up to 1.3x faster** on large datasets (7K+ rows)
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md)

> | large-dataset.csv | 7,268 | 1.1MB | 59ms | 47ms | **🚀 1.26x faster** | | option-maxRowBytes.csv | 4,577 | 700KB | 36ms | 29ms | **🚀 1.24x faster** |
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md)

> - Files <100 rows: ~0.6x performance (0.1ms → 0.2ms) - The overhead is constant (~0.1ms) regardless of file size
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md)

> **💡 Recommendation**: Use `fast-csv-parser` for files >10KB or high-throughput scenarios.
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/README.md)

> "csv-parser": "^3.2.0"
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/package.json)

> "license": "MIT",
>
> — [github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be4407455…](https://github.com/jonaylor89/fast-csv-parser/blob/b399397a6fe27b5be44074556e0c7a90b780ea21/package.json)

</details>
