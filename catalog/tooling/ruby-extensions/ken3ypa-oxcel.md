# oxcel (Excel reader and writer for Ruby on calamine and rust_xlsxwriter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (calamine, rust_xlsxwriter, RustCrypto) with a Ruby API` · `MIT` · 🟢 active

> A Rust-backed Excel gem for Ruby replacing caxlsx and roo; 15.8x faster writes and 35.9x faster streaming reads on 100,000 rows with about a sixth of the memory.

| | |
|---|---|
| **Beats** | caxlsx 4.5 for writing .xlsx and roo 4.0 (each_row_streaming) for reading, the usual pure-Ruby gems |
| **Claimed result** | 100,000 rows x 6 columns on Ruby 4.0 (arm64-darwin): Oxcel.write 0.300s and 30.1 MB vs caxlsx 4.5 4.720s and 166.9 MB ('15.8x faster, 5.5x less RAM'); Oxcel::Exporter 0.364s (13.0x); Oxcel.each_row 0.155s and 30.6 MB vs roo 4.0 each_row_streaming 5.568s and 186.5 MB ('35.9x faster, 6.1x less RAM') |
| **Workload** | Write a 100,000-row, 6-column sheet (mixed Japanese and ASCII text, numbers, booleans, a bold header) to .xlsx, then stream every row back, each library in an isolated child process with wall time from a monotonic clock and peak RSS from getrusage. |
| **Metric** | time and peak memory |
| **Hardware** | Apple Silicon Mac (arm64-darwin; model not stated) |
| **OS** | macOS |
| **Toolchain** | Ruby 4.0; caxlsx 4.5, roo 4.0; oxcel on calamine and rust_xlsxwriter |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CRuby 3.3, 3.4 and 4.0; precompiled gems for arm64/x86_64 macOS, x86_64/aarch64 Linux (glibc and musl) and x64 Windows |
| **Install** | gem 'oxcel' (Oxcel.write(path) { \|wb\| ... }, Oxcel.each_row(path) { \|row\| ... }) |
| **Links** | [repository](https://github.com/ken3ypa/oxcel) · [documentation](https://rubygems.org/gems/oxcel) · [benchmark](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md) |

## Verdict

Writing 100,000 rows x 6 columns takes 0.300 s against caxlsx's 4.720 s (15.8x) with 30.1 MB peak RSS against 166.9 MB, and streaming the same file back takes 0.155 s against roo's 5.568 s (35.9x). The gap is large enough to survive the harness's weaknesses: one timed run per library, and the time to require caxlsx or roo counted inside the measurement while oxcel is loaded beforehand.

**Why tier C:** First-party; the script is in the repository and Ruby 4.0 is stated, but the machine is given only as arm64-darwin and each figure is a single run.

## Use it when

- Rails exports or imports of tens of thousands of rows with caxlsx or roo that are slow or memory-hungry
- Reading password-protected .xlsx/.xlsb uploads without external scripts

## Skip it when

- You need formula recalculation or arbitrary edits to existing workbooks (out of scope by design)
- Files are small enough that gem load time dominates

## How it is fast

caxlsx builds every cell as a Ruby object and serialises the XML in Ruby; roo parses the sheet XML with Nokogiri and wraps each cell in Ruby objects. oxcel hands rows to rust_xlsxwriter (in constant-memory mode it streams rows to the zip as they come) and reads with calamine, converting each row to plain Ruby values, with the GVL released during I/O and compression.

## What it costs

- Early 0.3 release; the README warns the API may change before 1.0
- Native gem in place of pure Ruby

## Problems with the evidence

- First-party single runs on one unnamed Apple Silicon machine
- require 'caxlsx' and require 'roo' happen inside the timed region while oxcel is required first, which slightly favours oxcel
- The read benchmark reads a file oxcel itself wrote

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> On 100,000 rows, it writes 15.8x faster than `caxlsx` in 30 MB peak RSS, reads 35.9x faster than `roo`
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md)

> 100,000 rows x 6 columns (mixed Japanese and ASCII text), measured in isolated child processes (OS max RSS via `getrusage`) on Ruby 4.0 (`arm64-darwin`).
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md)

> | Oxcel.write (constant memory) | 0.300s | 30.1 MB | 900k | 15.8x faster, 5.5x less RAM | | Oxcel::Exporter | 0.364s | 30.2 MB | 1.00M | 13.0x faster, 5.5x less RAM | | caxlsx 4.5 | 4.720s | 166.9 MB | 5.19M | baseline |
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md)

> | Oxcel.each_row (XLSX stream) | 0.155s | 30.6 MB | 400k | 35.9x faster, 6.1x less RAM | | roo 4.0 (each_row_streaming) | 5.568s | 186.5 MB | 19.96M | baseline |
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md)

> Early `v0.3` release. The public API may change before `1.0`.
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/README.md)

> when "roo_read"     require "roo"
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/bench/benchmark.rb)

> t0 = Process.clock_gettime(Process::CLOCK_MONOTONIC)
>
> — [github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3…](https://github.com/ken3ypa/oxcel/blob/2509ae28ef5ee8dc712195ec84aee8ea7f1c3406/bench/benchmark.rb)

</details>
