# oxlsx (openpyxl-style .xlsx reader/writer in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust .xlsx library with an openpyxl-shaped Python API; 4-11x faster than openpyxl on writes in its own benchmarks, but those time the Rust crate rather than the Python package.

| | |
|---|---|
| **Beats** | openpyxl 3.1.2 (default Workbook for writes; load_workbook, read_only and full, for reads) |
| **Claimed result** | '5–10x faster than openpyxl' on writes. Write: single cell 1.90ms vs 0.18ms (~10.8x); 1k rows × 5 cols 23.2ms vs 3.68ms (~6.3x); 10k rows 222.4ms vs 54.1ms (~4.1x); 3 sheets × 1k rows 35.9ms vs 6.80ms (~5.3x). Read 10k rows: metadata 1.47ms vs 0.072ms (~20x); open + iterate 151ms (read_only) / 216ms (full) vs 33.4ms (~4.5–6.5x); eager open() metadata 28ms. |
| **Workload** | Writing and reading a 10k-row, 5-column mixed-type workbook (and smaller variants) |
| **Metric** | Median time per operation (ms) |
| **Measured** | 2026-06-14 |
| **Last commit** | 2026-10-17 |
| **Platforms** | Rust crate; CPython wheels on PyPI |
| **Install** | pip install oxlsx (or cargo add oxlsx) |
| **Links** | [repository](https://github.com/alvaroroco/oxlsx) · [documentation](https://docs.rs/oxlsx) · [benchmark](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md) |

## Verdict

The ratios come from Rust criterion benchmarks of the oxlsx crate set against a Python script timing openpyxl, so they do not measure the PyO3 package Python users would install, and the binding's per-cell call overhead is left out. Even so, the '5-10x faster on write' headline is 4.1x on the 10k-row write, and the eager open() takes 28 ms for metadata against openpyxl read_only's 1.47 ms.

**Why tier C:** First-party Rust criterion and Python harnesses in the repository, with no hardware, Python or rustc versions given.

## Use it when

- Rust programs that need openpyxl-like formatting support
- Python scripts that write many workbooks and can live with a younger, partly compatible API

## Skip it when

- You need openpyxl's full feature surface (move_range translate, for example, raises NotImplementedError)
- Random-access reads of large files with eager open(), which is slower than openpyxl's read_only for metadata

## How it is fast

Cells live in compact Rust structures and the workbook XML is serialized natively, instead of openpyxl building a Python object per cell and writing through its own XML layer; open_readonly() streams the sheet lazily.

## What it costs

- Binary wheel dependency
- Smaller, partly compatible API surface

## Problems with the evidence

- oxlsx side measured with cargo bench in Rust, openpyxl side with a Python script; the Python binding was not benchmarked
- The 5-10x write headline drops to 4.1x at 10k rows
- No hardware or software versions given

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> > **5–10x faster than openpyxl** on write operations.
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> Measured against openpyxl 3.1.2 on a 10k-row file (5 columns, mixed types).
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> Reproduce with `cargo bench` + `python3 benches/openpyxl_comparison.py`.
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | Single cell | 1.90ms | 0.18ms | **~10.8x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | 1k rows × 5 cols | 23.2ms | 3.68ms | **~6.3x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | 10k rows × 5 cols (50k cells) | 222.4ms | 54.1ms | **~4.1x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | 3 sheets × 1k rows | 35.9ms | 6.80ms | **~5.3x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | Metadata only (`read_only` / `open_readonly()`) | 1.47ms | 0.072ms | **~20x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | Open + iterate all cells | 151ms (`read_only`) / 216ms (full) | 33.4ms | **~4.5–6.5x** |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> | Eager `open()` metadata, 10k | 1.47ms | 28ms |
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/README.md)

> Benchmark comparison: openpyxl vs oxlsx (Rust)
>
> — [github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c3…](https://github.com/alvaroroco/oxlsx/blob/fce97b249c6df12cd99c409a927bd236c33aff0e/benches/openpyxl_comparison.py)

</details>
