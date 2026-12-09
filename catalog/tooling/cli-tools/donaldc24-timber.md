# Timberjack (log analysis CLI, against jq and grep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Log-analysis CLI whose '70-90x faster than jq' compares jq printing every match against timber printing at most 10,000; slower than grep on large files.

| | |
|---|---|
| **Beats** | jq select(...) filters for JSON logs; grep and ripgrep for text patterns |
| **Claimed result** | JSON vs jq: 10K lines 0.074s vs 0.814s (11x), 100K 0.156s vs 7.149s (46x), 1M 0.967s vs 69.529s (72x); pattern matching 1M lines 0.405s vs grep 0.128s |
| **Workload** | Filtering generated JSON log files of 10k-1M lines by level=ERROR, and counting regex matches in plaintext logs |
| **Metric** | wall time (Python subprocess timing) |
| **Measured** | 2025-03 |
| **Last commit** | 2025-03-31 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install timberjack |
| **Links** | [repository](https://github.com/donaldc24/timber) · [documentation](https://docs.rs/timberjack) · [benchmark](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/README.md) |

## Verdict

The README's '70-90x faster than jq' rests on 0.967 s vs 69.529 s for 1M JSON lines, but the two commands do different work: jq parses every record and pretty-prints each match, while timber stores and prints at most 10,000 matching lines (MAX_UNIQUE_LINES) plus a count. With roughly 15% of lines at ERROR, jq writes on the order of 150k objects, so the ratio overstates the speed of equivalent filtering. Its own table also shows pattern matching slower than grep on large files (0.405 s vs 0.128 s on 1M lines), and the feature list's figures (70-90x, 57%) exceed the table's 72x and 58%.

**Why tier C:** First-party; the benchmark script (benchmark/run_benchmarks.sh) and log generator are public, but no hardware, jq version or run counts are stated in the README.

## Use it when

- Quick summaries of log levels, error types and time trends from JSON or text logs

## Skip it when

- You need every matching JSON record: output is capped at 10,000 lines
- Plain pattern counting, where grep was faster in its own table

## How it is fast

Memory-maps files, pre-filters lines with memchr/SIMD substring search before JSON parsing, and splits large files across rayon threads with --parallel.

## What it costs

- Fixed analysis features rather than a general query language like jq

## Problems with the evidence

- jq and timber produce different output volumes in the JSON benchmark
- No hardware or tool versions stated
- Beta release, no commits since March 2025

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **Fast JSON Processing**: 70-90x faster than jq for large JSON logs
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/README.md)

> | 10K lines | 0.074s | 0.814s | **11x faster** | | 100K lines | 0.156s | 7.149s | **46x faster** | | 1M lines | 0.967s | 69.529s | **72x faster** |
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/README.md)

> | 1M lines | 0.405s | 0.128s | 0.140s |
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/README.md)

> benchmark "json" "jq-simple" "jq \"select(.level==\\\"ERROR\\\")\" $json_file > /dev/null" "$json_file"
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/benchmark/run_benchmarks.sh)

> benchmark "json" "timber-json-level" "$TIMBER_PATH --format json -f level=ERROR $json_file" "$json_file"
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/benchmark/run_benchmarks.sh)

> const MAX_UNIQUE_LINES: usize = 10000; // Maximum unique lines to store
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/src/analyzer.rs)

> if result.matched_lines.len() < MAX_UNIQUE_LINES {                     result.matched_lines.push(matched_line.clone());
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/src/analyzer.rs)

> level = "ERROR" if random.random() < 0.15 else random.choice(levels)
>
> — [github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e91…](https://github.com/donaldc24/timber/blob/01e84d473a56952fae68994d5b30bf7e919677fe/benchmark/create_json_logs.py)

</details>
