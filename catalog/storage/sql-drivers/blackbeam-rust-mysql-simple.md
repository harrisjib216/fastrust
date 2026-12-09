# mysql (synchronous MySQL driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Blocking MySQL driver; 1.6x faster than sqlx on 10,000-row selects and 1.3x on one-row selects in Diesel's suite, level on inserts.

| | |
|---|---|
| **Beats** | sqlx 0.9.1 MySQL driver (query_as! macro and query_as with FromRow) on a current-thread Tokio runtime |
| **Claimed result** | Trivial select, median: 10000 rows 3,589.01 us (mysql_by_name) vs 5,890.53 us (sqlx query_as!) and 6,012.54 us (sqlx FromRow), 1.64x and 1.68x; 1000 rows 450.94 us vs 704.31 us, 1.56x; 1 row 47.70 us vs 63.60 us, 1.33x. Medium-complex join, 10000 rows: 6,739.09 us vs 8,374.92 us, 1.24x. Insert of 100 rows: 1,112.95 us vs 1,166.43 us (level) (ratios derived from page data). |
| **Workload** | Diesel benchmark suite against MySQL on localhost over TCP: 'trivial query' selects 1 to 10,000 user rows (id, name, hair_color) into structs with a statement prepared once; 'medium complex query' left-joins users to posts filtered by hair colour; 'insert' writes 1 to 100 users in one statement. |
| **Metric** | latency |
| **Hardware** | GitHub Actions ubuntu-latest runner (shared VM, CPU not recorded) |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest image), MySQL from the runner image on localhost |
| **Toolchain** | rustc stable via rustup on the run date, RUSTFLAGS=-C target-cpu=native, cargo bench; mysql 26.x, sqlx 0.9.1 |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-09-21 |
| **Platforms** | Any std target; MySQL and MariaDB over TCP or Unix socket; TLS through native-tls or rustls |
| **Install** | cargo add mysql |
| **Links** | [repository](https://github.com/blackbeam/rust-mysql-simple) · [documentation](https://docs.rs/mysql) · [benchmark](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html) |

## Verdict

In Diesel's nightly suite the blocking mysql crate loads 10,000-row results 1.64x faster than sqlx's macro path and 1.68x faster than its FromRow path, and one-row selects 1.33x faster. The lead narrows to 1.24x on a join and disappears on inserts, where the two are level. The mysql crate makes no speed claim of its own; this records an independent measurement.

**Why tier A:** Public suite run nightly in CI by the Diesel project, independent of both drivers, with the workflow, RUSTFLAGS and crate versions in the repository.

## Use it when

- Synchronous code (CLI tools, batch jobs, threads) that reads many rows from MySQL
- You want a plain driver rather than compile-time checked SQL or an ORM

## Skip it when

- Your application is async: blocking calls stall a Tokio worker, and the same author's async driver, mysql_async, is not measured directly in this suite
- Writes dominate: inserts were level with sqlx

## How it is fast

The crate speaks the MySQL binary protocol over a plain blocking socket and maps each row with a caller-supplied closure (exec_map), taking values out of the row by index or name. sqlx runs the same query through an async connection on a Tokio runtime and its own row and type-decoding layer, a cost that grows with the number of rows.

## What it costs

- Blocking API; needs a thread pool or spawn_blocking inside async code
- No compile-time query checking and no query builder; row mapping is written by hand

## Problems with the evidence

- Shared CI VM; numbers move from run to run (this record uses the 2026-12-07 run). The 10,000-row ratio has stayed roughly between 1.5x and 2.3x across the past year of nightly runs in the repository's aggregated data
- The comparison is blocking against async: sqlx pays for a block_on per iteration on a current-thread runtime, which weighs most on one-row queries
- The suite pins mysql 26.x while 28.0 is current
- diesel-async's MySQL backend, which is built on mysql_async, was slower than sqlx at 10,000 rows (6,465.82 us) though faster at 1 row (43.34 us), so the async sibling should not be assumed to share the sync crate's lead
- zero-mysql was level with the mysql crate in the same run (3,603.62 us at 10,000 rows)

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> Trivial query (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 2026-12-07 04:36:28 (9cc0d6147768ebeaf3af0cf13eeee8b064808e50)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 10000
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 3,589.01
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 5,890.53
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 6,012.54
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 1000
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 450.94
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 704.31
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 47.70
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 63.60
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 6,465.82
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 43.34
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 3,603.62
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> Medium complex query (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> 6,739.09
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> 8,374.92
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> Insert (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> 1,112.95
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> 1,166.43
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> RUSTFLAGS: "-C target-cpu=native"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/.github/workflows/metrics.yml)

> sudo systemctl start mysql.service
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/.github/workflows/metrics.yml)

> rust_mysql = { version = "26.0", optional = true, package = "mysql" }
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/Cargo.toml)

> sqlx = { version = "0.9.1"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/Cargo.toml)

> OptsBuilder::from_opts(Opts::from_url(&connection_url).unwrap()).prefer_socket(false);
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/benches/mysql_benches.rs)

> let query = conn.prep(TRIVIAL_QUERY).unwrap();
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/benches/mysql_benches.rs)

> tokio::runtime::Builder::new_current_thread()
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/benches/sqlx_benches.rs)

> mysql_async = { version = "0.37"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_async/Cargo.toml)

</details>
