# rscsv (CSV reading and writing for Ruby on the csv crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Ruby extension through magnus)` · `MIT` · 🟢 active

> Arrays-of-arrays CSV read/write for Ruby on the Rust csv crate; its '~3x faster than CSV' line dates from 2017 and comes with no published numbers.

| | |
|---|---|
| **Beats** | Ruby's bundled csv library (CSV.parse and CSV.generate) |
| **Claimed result** | README: 'This is ~3x faster than using native Ruby `CSV.generate` or `CSV.parse`.' No measured figures published |
| **Workload** | Unstated in the README; the current bin/benchmark parses and generates 1,000 rows of 10 random hex strings with benchmark-ips under YJIT. |
| **Metric** | time |
| **Measured** | 2017-05 |
| **Last commit** | 2026-04-25 |
| **Platforms** | CRuby 3.0+, precompiled gems for common platforms |
| **Install** | gem 'rscsv' (then Rscsv::Reader.parse(string), Rscsv::Writer.generate_lines(rows)) |
| **Links** | [repository](https://github.com/lautis/rscsv) · [documentation](https://rubygems.org/gems/rscsv) · [benchmark](https://github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac00f/README.md) |

## Verdict

The README's only performance statement, '~3x faster than using native Ruby CSV.generate or CSV.parse', has no published numbers behind it and dates from May 2017 (first written for CSV.generate on 10 May, extended to CSV.parse on 25 May), when the csv library was the slow pre-3.0 version; csv 3.x was substantially rewritten for speed afterwards. The repository's benchmark script (1,000 rows of random hex, with YJIT) only reports to a CI job summary and a 30-day build artifact, not to any published page. The claim may still be roughly right, but it is unsupported and nine years old.

**Why tier D:** A single first-party sentence with no figures, hardware, Ruby version or date; the benchmark harness exists but its results are not published.

## Use it when

- You only need strings in and arrays of arrays out, and have measured CSV parsing or generation as a bottleneck

## Skip it when

- You need headers, converters, CSV::Row/Table or the csv library's options
- You need a quantified speedup before adding a native dependency: none is published

## How it is fast

Parsing and generation run in BurntSushi's csv crate and cross into Ruby once per row (or once per document), rather than tokenising and quoting field by field in Ruby code.

## What it costs

- A minimal API: no headers, converters or Row/Table objects

## Problems with the evidence

- The ~3x figure has been in the README unchanged since 25 May 2017 (commit 0d04cc7) and has no numbers behind it
- The current benchmark script reports only to CI (job summary and an artifact kept 30 days)
- Ruby's csv gem has been rewritten for speed since 2017, so the gap may have changed

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> This is ~3x faster than using native Ruby `CSV.generate` or `CSV.parse`.
>
> — [github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac0…](https://github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac00f/README.md)

> This is ~3x faster than using native Ruby `CSV.generate` or `CSV.parse`.
>
> — [github.com/lautis/rscsv/blob/0d04cc73f6284ab9a52542c2a7991427e81c56…](https://github.com/lautis/rscsv/blob/0d04cc73f6284ab9a52542c2a7991427e81c56ff/README.md)

> This gem requires Rust (~> 1.17) and Cargo to be installed.
>
> — [github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac0…](https://github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac00f/README.md)

> rows = (0...1000).map do   (0...10).map { SecureRandom.hex } end
>
> — [github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac0…](https://github.com/lautis/rscsv/blob/0d51bcedc65f5901358b6ff1ebd0c75de3cac00f/bin/benchmark)

</details>
