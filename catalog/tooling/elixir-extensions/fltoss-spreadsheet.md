# Spreadsheet (calamine spreadsheet reader NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust NIF (calamine via Rustler) with an Elixir API` · `MIT` · 🟢 active

> A calamine-backed spreadsheet reader NIF for Elixir (.xlsx, .xls, .xlsb, .ods); 10-19x faster than the pure-Elixir xlsx_reader and xlsx_parser in its own benchmark.

| | |
|---|---|
| **Beats** | The pure-Elixir XLSX readers xlsx_reader 0.8.8 and xlsx_parser 0.1.2 |
| **Claimed result** | README: '~11-12x faster' on 10 x 5 and '~10-20x faster' on 10,000 x 20. Results: small file spreadsheet 10715.02 ops/s (93.33 μs) vs xlsx_reader 911.37 (1.1 ms) and xlsx_parser 1037.58 (963.78 μs); large file 6.7 ops/s (149.31 ms) vs 0.66 (1.51 s) and 0.36 (2.81 s). Memory 3.21 MB vs 731.89 MB and 3800.93 MB, BEAM heap only |
| **Workload** | Benchee: parse a 10-row x 5-column and a 10,000-row x 20-column .xlsx file (mixed data types, written by xlsx_writer) into rows. |
| **Metric** | throughput |
| **Hardware** | 11th Gen Intel Core i5-11500H @ 2.90GHz, 4 cores available, 30.58 GB RAM |
| **OS** | Linux (kernel 6.17) |
| **Toolchain** | Elixir 1.19.1, Erlang/OTP 28; spreadsheet 0.3.0 (calamine) vs xlsx_reader 0.8.8 and xlsx_parser 0.1.2 |
| **Measured** | 2025-10-29 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Erlang/OTP with precompiled NIFs for Linux, macOS and Windows |
| **Install** | {:spreadsheet, "~> 0.7"} in mix.exs (Spreadsheet.parse(path)) |
| **Links** | [repository](https://github.com/fltoss/spreadsheet) · [documentation](https://hex.pm/packages/spreadsheet) · [benchmark](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md) |

## Verdict

Reading a 10-row sheet takes 93.33 µs against 1.1 ms for xlsx_reader and 963.78 µs for xlsx_parser, and a 10,000 x 20 sheet takes 149.31 ms against 1.51 s and 2.81 s, so 10x to 19x faster as the README says (derived from page data). The memory claim ('~200-1200x less') is not comparable: Benchee counts only the calling process's heap, and the README itself notes that memory used inside the NIF is left out.

**Why tier A:** First-party, but the Benchee script is in the repository and the results state the CPU, core count, RAM, OS kernel, Elixir/OTP versions, every library version and the date.

## Use it when

- Importing user-uploaded spreadsheets in Phoenix apps, especially thousands of rows
- You need .xls, .xlsb or .ods as well as .xlsx

## Skip it when

- Very large sheets on a memory budget: parsing isn't streamed, so each sheet is returned as one list
- You need to write spreadsheets (use xlsx_writer or elixlsx)

## How it is fast

calamine unzips the workbook and parses the sheet XML and shared strings with a streaming reader in Rust, then the NIF hands back plain Elixir rows. The pure-Elixir readers parse the same XML with Erlang XML parsers, building large intermediate term trees (hundreds of megabytes for 10,000 rows), so their time is dominated by allocation and garbage collection.

## What it costs

- A NIF dependency (precompiled) instead of pure Elixir
- Whole sheets are materialised; use :max_cells to bound memory

## Problems with the evidence

- First-party benchmark measured on spreadsheet 0.3.0; the current release is 0.7.x
- Memory numbers exclude NIF-side allocation, so the 'less memory' ratios overstate the difference
- xlsxir, another common pure-Elixir reader, is not in the comparison

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **~11-12x faster** than pure Elixir implementations
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/README.md)

> - **~10-20x faster** parsing
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/README.md)

> Memory figures come from Benchee and only count memory allocated by the calling Elixir process; memory used inside the NIF is not included.
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/README.md)

> **Date:** 2025-10-29
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

> | xlsx_reader | 911.37 | 1.1 ms | 442.33 KB | | xlsx_parser | 1037.58 | 963.78 μs | 1.61 MB | | spreadsheet | 10715.02 | 93.33 μs | 2.71 KB |
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

> | xlsx_reader | 0.66 | 1.51 s | 731.89 MB | | xlsx_parser | 0.36 | 2.81 s | 3800.93 MB | | spreadsheet | 6.7 | 149.31 ms | 3.21 MB |
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

> - **CPU**: 11th Gen Intel(R) Core(TM) i5-11500H @ 2.90GHz - **CPU Cores**: 4 cores available - **Memory**: 30.58 GB - **Elixir**: 1.19.1 - **Erlang/OTP**: 28
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

> - **spreadsheet** (v0.3.0) - Rust-powered parser using Calamine via NIFs
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

> 2. **Large file**: 10,000 rows × 20 columns (mixed data types)
>
> — [github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027…](https://github.com/fltoss/spreadsheet/blob/4d1cf570aa90aec3b48837588bbaf027fdcb5dba/benchmarks/RESULTS.md)

</details>
