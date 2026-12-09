# polars_excel_writer (Polars dataframe to xlsx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Writes Rust Polars dataframes to Excel through rust_xlsxwriter, 1.22 s against 6.49 s for Python Polars write_excel on a million cells.

| | |
|---|---|
| **Beats** | Python Polars DataFrame.write_excel() (which writes through the Python XlsxWriter) and pandas to_excel() |
| **Claimed result** | Python Polars 6.49 s (100%), pandas 10.92 s (168%), polars_excel_writer 1.22 s (19%), with the zlib feature 1.08 s (17%); README: "typically 5x faster than Polars" |
| **Workload** | Writing a 250,000-row dataframe of int, float, date and string columns (1,000,000 cells) to an xlsx file; dataframe creation excluded |
| **Metric** | write time |
| **Last commit** | 2026-08-15 |
| **Platforms** | Any Rust target supported by Polars and rust_xlsxwriter |
| **Install** | cargo add polars_excel_writer |
| **Links** | [repository](https://github.com/jmcnamara/polars_excel_writer) · [documentation](https://docs.rs/polars_excel_writer) · [benchmark](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md) |

## Verdict

Writing the same 250,000-row, 1,000,000-cell dataframe takes 1.22 s with polars_excel_writer against 6.49 s for Python Polars write_excel and 10.92 s for pandas, about 5.3x faster than Polars (derived from page data), matching the "typically 5x faster" claim. Both test scripts are in the repository, but no machine is named.

**Why tier C:** First-party; perf_test.rs and perf_test.py are public, but no hardware, OS, toolchain or date is given.

## Use it when

- Exporting large Polars dataframes to Excel from Rust
- Replacing a Python write_excel step in a pipeline already in Rust

## Skip it when

- Your pipeline is in Python and the export is small: the gain is mostly Rust vs Python serialization

## How it is fast

Native Rust xlsx serialization (rust_xlsxwriter) straight from Polars columns, with an optional C zlib backend for the zip step, instead of Python XlsxWriter writing cell by cell.

## What it costs

- Supports a subset of write_excel options

## Problems with the evidence

- Compares Rust code with Python libraries, not like for like
- No hardware or date; the table has not been refreshed as Polars and XlsxWriter released new versions
- One synthetic dataframe shape

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> typically 5x faster than Polars when exporting large dataframes to Excel.
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md)

> | `Polars`                      |     6.49 |         100% |
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md)

> | `Pandas`                      |    10.92 |         168% |
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md)

> | `polars_excel_writer`         |     1.22 |          19% |
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md)

> | `polars_excel_writer` + `zlib`|     1.08 |          17% |
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/README.md)

> `Polars`: The dataframe was created in Python Polars and written using the
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/src/lib.rs)

> **Note**: The performance was tested for the dataframe writing code only.
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/src/lib.rs)

> "Int": range(250_000),
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/examples/perf_test.py)

> # Quickly spin-up a 1,000,000 element DataFrame.
>
> — [github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1…](https://github.com/jmcnamara/polars_excel_writer/blob/e0b615974a11fe87053b1b62f93c8471d251f6f8/examples/perf_test.py)

</details>
