# packmem (compressed columnar record lists for Python and Node, Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 and napi-rs bindings)` · `Apache-2.0` · 🟢 active

> Keeps a list of JSON-like records as encoded columns: 20-35x less memory than a list of dicts, with fast filters and aggregates, but slower row-by-row iteration.

| | |
|---|---|
| **Beats** | A Python list of dicts (json.loads per line); also pandas (Arrow-backed) and polars with default and tuned types |
| **Claimed result** | nycflights13 (336,776 rows, Apple M4 Pro): resident 712 MB → 20 MB; load 0.61 s → 0.25 s; count by carrier 30 ms → 0.57 ms; group by dest 59 ms → 0.14 ms; loop over rows 31 ms → 153 ms (24 with lazy rows). Tools: jello query 2.54 s to 0.57 s, sqlite-utils insert 4.85 s to 5.46 s with peak 604 MB to 67 MB |
| **Workload** | Loading 104 MB of JSON-lines flight records and running counts, group-bys and row loops; one-line swaps in sqlite-utils and jello |
| **Metric** | resident memory (MB) and wall time, median of five fresh processes |
| **Hardware** | Apple M4 Pro; also Ryzen 9 7950X3D (Ubuntu 24.04) |
| **OS** | macOS; Linux (Ubuntu 24.04) |
| **Last commit** | 2026-11-16 |
| **Platforms** | Python 3.10+, Node.js, Rust crate |
| **Install** | pip install packmem |
| **Links** | [repository](https://github.com/HamedMP/packmem) · [documentation](https://pypi.org/project/packmem/) · [benchmark](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md#results) |

## Verdict

The claim is mainly about memory and holds up with unusually candid comparisons: 336,776 flight records take 20 MB instead of 712 MB as a list of dicts, loading is faster (0.25 s vs 0.61 s) and count/group-by queries run on the encoded columns in well under a millisecond instead of tens of milliseconds. The README states where it loses: looping over rows is about 5x slower than the list (153 ms vs 31 ms) unless lazy rows are used, polars loads 4-5x faster, and tuned polars narrows the memory gap to 1.6-2.9x.

**Why tier C:** First-party; the scripts (bench.py, run_all.py) and per-machine results are public and the machines are named, but toolchain versions are not given and the README notes the timings were taken on a busy machine and are not final.

## Use it when

- Large in-memory lists of records shared by data-loader workers or long-lived services
- Code that keeps JSON lines as list-of-dicts mostly for counting and filtering

## Skip it when

- Hot code iterates rows one by one (about 5x slower than a list on macOS, 5.6x on Linux)
- You can already use a typed dataframe: polars loads 4-5x faster and filters 2-4x faster at millions of rows

## How it is fast

Each field is stored as a column with an encoding chosen from a sample (dictionary, narrow integers and the like), and filters and aggregates run directly on the encoded data in Rust, so a count or group-by scans a few bytes per row instead of visiting Python dicts.

## What it costs

- Building datasets with nested fields is 2-4x slower because nested values are stored as JSON text
- Alpha status

## Problems with the evidence

- Timings were taken under load and are described as not final
- pandas/polars defaults use inferred types; tuning them narrows the memory gap

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> 336,776 real flight records (nycflights13, 104 MB as JSON lines) on an Apple M4 Pro, median of five fresh processes at load average 4 to 5.
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

> | List of dicts | 712 | 0.61 | 30 | 59 | 31 | | packmem | 20 | 0.25 | 0.57 | 0.14 | 153 (24 with lazy rows) |
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

> So packmem holds 1.6 to 2.9 times less than tuned polars
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

> In return polars loads 4 to 5 times faster from JSON lines and far faster from parquet, and its filters are 2 to 4 times faster at millions of rows. These runs were taken on a busy machine; the memory figures are stable, the timings are not final.
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

> | sqlite-utils 4.2.1, insert a 104 MB JSON array | 4.85 s to 5.46 s | 604 MB to 67 MB | | jello 1.6.1, query 104 MB of JSON lines | 2.54 s to 0.57 s | 1,535 MB to 381 MB |
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

> On Linux (Ryzen 9 7950X3D, Ubuntu 24.04, load average about 1)
>
> — [github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d8…](https://github.com/HamedMP/packmem/blob/e4b814a02f54cc952713ccd42aa7a5785d803149/README.md)

</details>
