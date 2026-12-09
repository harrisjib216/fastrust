# pgpq (Arrow/Parquet to Postgres binary COPY encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust encoder that streams Arrow/Parquet data into Postgres's binary COPY format, loading 2.46M taxi rows in 2.47-3.39 s against 6.10 s for psql's CSV COPY.

| | |
|---|---|
| **Beats** | PostgreSQL COPY ... FORMAT CSV through psql \copy from a CSV file; DuckDB's postgres extension also measured |
| **Claimed result** | COPY 2463931 rows into Postgres: Binary (python) 2.47 s and Binary (psql) 3.39 s vs CSV (psql) 6.10 s and DuckDB (python) 2.92 s; encoding about 1M rows takes 0.3498361110687256 s (less than 1 second) |
| **Workload** | Bulk-loading the NYC Yellow Cab trip data for January 2022 (Parquet, 2,463,931 rows) into a fresh Postgres table, truncated and vacuumed between methods |
| **Metric** | wall time of one load (seconds) |
| **Hardware** | M1 Max MacBook Pro; Postgres in Docker Desktop with 10 CPUs and 8 GB RAM |
| **OS** | macOS (Postgres in a Linux container) |
| **Measured** | 2024-03-12 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Python wheels (pip install pgpq) on Linux, macOS and Windows; Rust core crate |
| **Install** | pip install pgpq |
| **Links** | [repository](https://github.com/adriangb/pgpq) · [benchmark](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb) |

## Verdict

Loading the 2,463,931-row January 2022 NYC taxi Parquet file, encoding to Postgres binary with pgpq and copying through psql took 3.39 s against 6.10 s for psql's CSV COPY, and streaming binary from Python took 2.47 s including the Parquet read, ahead of DuckDB's postgres extension at 2.92 s. Encoding alone handles about 1M rows in 0.35 s. These are single timings on one laptop, but the margin is large and the CSV path is given the advantage of a pre-exported file.

**Why tier C:** First-party Jupyter notebooks with the code and outputs in the repository and the machine stated, but each figure is a single run and no toolchain is given.

## Use it when

- Loading Parquet or other Arrow data into Postgres without an intermediate CSV
- You need typed, null-safe bulk loads that CSV handles poorly

## Skip it when

- Data already sits in clean CSV and Postgres-side parsing is not the bottleneck
- You need nested list types, which the encoder forbids

## How it is fast

Converts Arrow record batches column-wise into Postgres's binary COPY wire format in Rust, so Postgres skips text parsing and type inference, and no intermediate CSV has to be written.

## What it costs

- Postgres binary COPY is version- and type-strict: column types must match the encoder's schema

## Problems with the evidence

- Each method was timed once, on a laptop with Postgres in Docker
- The CSV timing excludes exporting the Parquet file to CSV, which the README notes favours CSV
- First-party benchmark

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> # on an M1 Max MacBook Pro
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> # with 10 CPU and 8GB of RAM as per Docker Desktop settings
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> DuckDB (python): 2.92
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> CSV (psql): 6.10
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> Binary (psql): 3.39
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> Binary (python): 2.47
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> COPY 2463931
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> # psql is the "gold standard" so it's worth comparing to it
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> # read the table to be fair to the other methods which are reading from disk
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/copy.ipynb)

> Benchmarks using the NYC Yellow Cab dataset show that it takes `pgpq` less than 1 second to encode 1M rows and that the cost of encoding + binary copy is lower than the cost of a native CSV copy (which ignores the cost of a CSV export if the data was a Parquet file in the first place).
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/README.md)

> 0.3498361110687256
>
> — [github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aae…](https://github.com/adriangb/pgpq/blob/e247457fad8b6ea089bc783e4ca752e246aaedc4/py/benches/encode.ipynb)

</details>
