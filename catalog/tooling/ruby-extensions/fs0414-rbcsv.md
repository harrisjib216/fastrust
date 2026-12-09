# RbCsv (CSV parse/read/write for Ruby on the csv crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Ruby extension through magnus)` · `MIT` · 🟡 stale

> Rust-backed CSV parse/read/write for Ruby; about 3x faster parsing than CSV.parse on a small file, but its '140x faster' typed-conversion figure times an empty loop.

| | |
|---|---|
| **Beats** | Ruby's bundled csv library (CSV.parse, CSV.read, CSV.open for writing) |
| **Claimed result** | README: '2.4 to 3.8 times faster processing for parse operations' and typed conversion 'approximately 140 times faster'. 1,000 iterations, real seconds: CSV.parse 0.261500 vs RbCsv.parse 0.085403; CSV.read 0.398752 vs RbCsv.read 0.169075; CSV.open (write) 1.894642 vs RbCsv.write 1.595586; manual conversion 6.104026 vs 'automatic conversion (RbCsv typed)' 0.000041. Parse about 3.1x, read about 2.4x, write about 1.2x faster (derived from page data) |
| **Workload** | Parse and read a 16,457-byte, 100-record sample CSV 1,000 times with CSV.parse/CSV.read and RbCsv.parse/RbCsv.read; write 101 rows 1,000 times; compare typed parsing with hand-written conversion. |
| **Metric** | time |
| **Toolchain** | rbcsv 0.2.0 (csv crate via magnus) |
| **Measured** | 2025-10-04 |
| **Last commit** | 2025-10-04 |
| **Platforms** | CRuby; compiled from source at install (Rust toolchain needed) |
| **Install** | gem 'rbcsv' (then RbCsv.parse(string) or RbCsv.read(path)) |
| **Links** | [repository](https://github.com/fs0414/rbcsv) · [documentation](https://rubygems.org/gems/rbcsv) · [benchmark](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md) |

## Verdict

The parsing claim holds on the README's own run: RbCsv.parse takes 0.0854 s for 1,000 parses of a 16 KB file against 0.2615 s for CSV.parse (about 3.1x), and reads are about 2.4x faster. Writing is only about 1.2x faster (1.60 vs 1.89 s). The 'approximately 140 times faster' typed-conversion claim does not hold: the timed 'Automatic conversion' loop only slices an array that was converted before the timer started, so it measures nothing (0.000041 s for 1,000 iterations), while the 'manual' rows include Time.parse on date columns that parse_typed never converts.

**Why tier C:** First-party; raw Benchmark.bm output and the script are in the repository, but no hardware, OS or Ruby version is given, and each figure is a single run.

## Use it when

- You read many small-to-medium CSV files into arrays of strings and don't need CSV::Row, converters or streaming

## Skip it when

- You need CSV's options (headers, converters, quote settings) or row-by-row streaming
- Writing is the bottleneck: the measured gain was about 1.2x

## How it is fast

The whole string or file is handed to the Rust csv crate, which splits records in a byte-level state machine and returns an Array of Arrays of Strings in one native call, instead of Ruby's CSV tokenising field by field in Ruby code.

## What it costs

- A much smaller API than the csv library: no headers, converters or Row/Table objects
- Native extension compiled at install

## Problems with the evidence

- No hardware or Ruby version; a single Benchmark.bm run on a 16 KB file
- The 'approximately 140 times faster' claim comes from a timed loop that only slices an already-converted array
- The 'manual conversion' baseline parses four date columns with Time.parse, which parse_typed does not do
- The README quotes '2.4 to 3.8 times'; 3.8x compares CSV.parse with headers: true against RbCsv.parse without headers

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Currently, we achieve 2.4 to 3.8 times faster processing for parse operations, with even greater speed improvements for type conversion.
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Compared to casting to arbitrary forms using Ruby methods, parse_typed with pre-defined type conversion delivers approximately 140 times faster results.
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> file size: 16457 bytes
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> parse (1000 times)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Ruby CSV.parse                             0.258438   0.002993   0.261431 (  0.261500)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Ruby CSV.parse (headers: true)             0.329098   0.001348   0.330446 (  0.330398)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> RbCsv.parse                                0.085052   0.000358   0.085410 (  0.085403)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Ruby CSV.read                              0.273029   0.030768   0.303797 (  0.398752)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> RbCsv.read                                 0.088287   0.021659   0.109946 (  0.169075)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Ruby CSV.open (write)                      0.409897   0.355344   0.765241 (  1.894642)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> RbCsv.write                                0.097875   0.505652   0.603527 (  1.595586)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Manual conversion (CSV)                    6.093143   0.011365   6.104508 (  6.104026)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> Automatic conversion (RbCsv typed)         0.000041   0.000001   0.000042 (  0.000041)
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/README.md)

> rbcsv_typed_data[1..-1]  # すでに型変換済み
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/examples/benchmarks/benchmark.rb)

> Time.parse(row[6]), # start_date to time
>
> — [github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40a…](https://github.com/fs0414/rbcsv/blob/20c4955860d1494a75ee7509a3248e8a2fc40af9/examples/benchmarks/benchmark.rb)

</details>
