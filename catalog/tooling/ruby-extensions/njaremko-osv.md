# OSV (CSV reader for Ruby on the csv crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Ruby extension through magnus and rb-sys)` · `MIT` · 🟡 stale

> A read-only CSV parser for Ruby on BurntSushi's csv crate; about 8-9x faster than Ruby's CSV for array rows and about 4.7x for hash rows on a 1M-record file.

| | |
|---|---|
| **Beats** | Ruby's bundled csv library (CSV.new(...).each), Ruby 3.3.6 with YJIT |
| **Claimed result** | 3000001-line CSV, Ruby 3.3.6 + YJIT, seconds per pass: OSV array rows from StringIO 1.49 vs CSV 12.36, OSV array rows from a file 1.59 vs CSV 14.76, OSV hash rows 3.77 vs CSV 17.73; README comparison lists CSV hash output as 11.92x slower than OSV's fastest mode. Like for like: about 8.3x (StringIO), 9.3x (array from file) and 4.7x (hash rows) faster (derived from page data) |
| **Workload** | Read a generated 1,000,000-record CSV (18 columns, quoted fields with commas, quotes and embedded newlines) and sum one column, as arrays or hashes, from a StringIO or a file; benchmark-ips with 30 s runs. |
| **Metric** | time |
| **Hardware** | Apple Silicon Mac (arm64-darwin24; model not stated) |
| **OS** | macOS |
| **Toolchain** | Ruby 3.3.6 with YJIT; OSV 0.5.x on the csv crate 1.3 via magnus 0.7 |
| **Measured** | 2025-02-19 |
| **Last commit** | 2025-03-20 |
| **Platforms** | CRuby 3.1+; built from source at install, so a Rust toolchain is needed |
| **Install** | gem 'osv' (then OSV.for_each(path_or_io, result_type: :array) { \|row\| ... }) |
| **Links** | [repository](https://github.com/njaremko/osv) · [documentation](https://rubygems.org/gems/osv) · [benchmark](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md) |

## Verdict

On a 1,000,000-record (3,000,001-line) file with quoted fields and embedded newlines, OSV reads array rows in 1.49-1.59 s against CSV's 12.36-14.76 s, about 8-9x faster, and hash rows in 3.77 s against 17.73 s, about 4.7x (derived from page data). The README's comparison block lists CSV's hash mode as 11.92x slower, but that ratio is against OSV's fastest array mode, not its hash mode, so the like-for-like hash gain is smaller than it looks.

**Why tier C:** First-party; the benchmark script is in the repository and the Ruby version is stated, but the machine is given only as arm64-darwin24 and it is one benchmark-ips run the author calls unscientific.

## Use it when

- You read large CSV files or IO streams in Ruby and only need rows as arrays or string-keyed hashes
- Gzipped CSV input, which OSV reads directly from a .csv.gz path

## Skip it when

- You need to write CSV, or CSV's converters, header converters and CSV::Row/Table objects
- You can't build a native extension (no precompiled gems; a Rust toolchain is needed at install)

## How it is fast

Ruby's CSV library tokenises each line in Ruby code (regexes and String scanning, with extra work for quoted fields that span lines). OSV hands the IO to the Rust csv crate's byte-level state machine, buffers rows, and converts each record to a Ruby Array (or a Hash with shared header keys) in one native step, so per-field work never runs in the Ruby VM.

## What it costs

- Read-only, with a smaller option set than the csv library (no converters; values are strings or nil)
- A native extension compiled at install time

## Problems with the evidence

- First-party, single benchmark-ips run with 2-3 iterations per mode on an unnamed Apple Silicon machine
- The README's 11.92x figure compares CSV's hash mode with OSV's array mode; hash-to-hash it is about 4.7x (derived from page data)
- No commits since March 2025; the author's newer work is on the parquet gem

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> This library is faster than the standard Ruby CSV library. It's also faster than any other CSV gem I've been able to find.
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> Benchmarking with 3000001 lines of data
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> ruby 3.3.6 (2024-11-05 revision 75015d4c1f) +YJIT [arm64-darwin24]
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> CSV - StringIO      0.081 (± 0.0%) i/s    (12.36 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> OSV - StringIO      0.673 (± 0.0%) i/s     (1.49 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> CSV - Hash output      0.056 (± 0.0%) i/s    (17.73 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> OSV - Hash output      0.266 (± 0.0%) i/s     (3.77 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> CSV - Array output      0.068 (± 0.0%) i/s    (14.76 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> OSV - Array output      0.631 (± 0.0%) i/s     (1.59 s/i)
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> CSV - Hash output:        0.1 i/s - 11.92x  slower
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/README.md)

> File.open("benchmark/test.csv") { |f| CSV.new(f, headers: true).each { |row| count += row["age"].to_i } }
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/benchmark/comparison_benchmark.rb)

> # Address with embedded newlines and quotes
>
> — [github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b572…](https://github.com/njaremko/osv/blob/b0417cb6f8566d28a53a913be194a9cea4b5727c/benchmark/comparison_benchmark.rb)

</details>
