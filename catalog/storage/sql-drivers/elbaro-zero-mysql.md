# zero-mysql (sync and async MySQL client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BlueOak-1.0.0` · 🟢 active

> Young MySQL client with sync and async APIs; 1.5x to 1.6x faster than sqlx on 10,000-row selects in Diesel's suite, but level with the mysql crate.

| | |
|---|---|
| **Beats** | sqlx 0.9.1 MySQL driver (query_as! macro); the blocking mysql crate 26.x in the same runs |
| **Claimed result** | Trivial select, median: 10000 rows 3,603.62 us (zero_mysql_by_id) and 3,848.87 us (async) vs 5,890.53 us for sqlx query_as!, 1.63x and 1.53x, and 3,589.01 us for the mysql crate; 1 row 46.60 us vs 63.60 us sqlx (1.36x) and 47.70 us mysql. Medium-complex join, 10000 rows: 6,749.10 us vs 8,374.92 us sqlx (1.24x) and 6,739.09 us mysql. Insert of 100 rows: 1,105.36 us vs 1,166.43 us sqlx and 1,112.95 us mysql (ratios derived from page data). |
| **Workload** | Diesel benchmark suite against MySQL on localhost over TCP: 'trivial query' selects 1 to 10,000 user rows (id, name, hair_color) into structs with a prepared statement; 'medium complex query' left-joins users to posts; 'insert' writes 1 to 100 users in one statement. |
| **Metric** | latency |
| **Hardware** | GitHub Actions ubuntu-latest runner (shared VM, CPU not recorded) |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest image), MySQL from the runner image on localhost |
| **Toolchain** | rustc stable via rustup on the run date, RUSTFLAGS=-C target-cpu=native, cargo bench; zero-mysql 0.5.0, sqlx 0.9.1, mysql 26.x |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Any std target; blocking API, Tokio, and experimental compio; MySQL and MariaDB over TCP or Unix socket; TLS through rustls (experimental) |
| **Install** | cargo add zero-mysql |
| **Links** | [repository](https://github.com/elbaro/zero-mysql) · [documentation](https://docs.rs/zero-mysql) · [benchmark](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html) |

## Verdict

The README calls it high-performance but publishes no numbers. In Diesel's independent nightly suite it loads 10,000-row results 1.63x faster than sqlx (1.53x for its async API) and one-row selects 1.36x faster, but it is level with the long-standing mysql crate on every select and with both on inserts.

**Why tier A:** Public suite run nightly in CI by the Diesel project, independent of the drivers, with the workflow, RUSTFLAGS and pinned crate versions in the repository.

## Use it when

- You want one driver with both blocking and Tokio APIs that reads large results faster than sqlx
- Local MySQL or MariaDB where the default Unix-socket upgrade applies (not measured here)

## Skip it when

- You already use the mysql crate for blocking code: it was as fast in every select and insert group
- You need a mature driver: first release December 2025, TLS still marked experimental

## How it is fast

It parses the MySQL binary protocol into borrowed row payloads and decodes values straight into the caller's types (derived FromRow, or zero-copy RefFromRow), avoiding an intermediate row object. By default it also upgrades a localhost TCP connection to the server's Unix socket, which Diesel's suite switches off.

## What it costs

- No compile-time checked queries or query builder; Diesel support is experimental
- Small project with frequent breaking releases

## Problems with the evidence

- Only independent numbers; the project itself publishes none
- Diesel's suite pins zero-mysql 0.5.0 while 0.7.0 is current
- The suite sets upgrade_to_unix_socket = false, so the driver's default localhost socket upgrade, which its docs recommend for speed, is not measured
- Shared CI VM; numbers move from run to run (this record uses the 2026-12-07 run)
- The async zero-mysql benchmark uses a multi-threaded Tokio runtime and sqlx a current-thread one; at one row the async API (61.37 us) was level with sqlx
- Relicensed from MIT to the Blue Oak Model License 1.0.0 in 0.7.0

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-08</summary>

> A high-performance MySQL client library for Rust.
>
> — [github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731…](https://github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731a491347/README.md)

> - Prefer UnixSocket to TCP
>
> — [github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731…](https://github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731a491347/README.md)

> If the connection is made via TCP to localhost, the driver queries `SELECT @@socket` to get the Unix socket path, then reconnects using the socket for better performance.
>
> — [github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731…](https://github.com/elbaro/zero-mysql/blob/b26be5baa87cdc803831af3d08bffd731a491347/book/src/conn.md)

> Trivial query (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 2026-12-07 04:36:28 (9cc0d6147768ebeaf3af0cf13eeee8b064808e50)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 10000
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 3,603.62
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 3,848.87
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 5,890.53
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 3,589.01
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 46.60
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 63.60
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 47.70
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> 61.37
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_trivial_query_mysql.html)

> Medium complex query (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> 6,749.10
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> 8,374.92
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> 6,739.09
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_medium_complex_query_mysql.html)

> Insert (mysql)
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> 1,105.36
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> 1,166.43
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> 1,112.95
>
> — [github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a…](https://github.com/diesel-rs/metrics/blob/32bacd538746ef2619593fc5ddd06be5a2978949/plots/table_bench_insert_mysql.html)

> zero-mysql = { optional = true, version = "=0.5.0"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/Cargo.toml)

> sqlx = { version = "0.9.1"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/Cargo.toml)

> opts.upgrade_to_unix_socket = false;
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/benches/zero_mysql_benches.rs)

> let runtime = Runtime::new().unwrap();
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/diesel_bench/benches/zero_mysql_async_benches.rs)

> RUSTFLAGS: "-C target-cpu=native"
>
> — [github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064…](https://github.com/diesel-rs/diesel/blob/9cc0d6147768ebeaf3af0cf13eeee8b064808e50/.github/workflows/metrics.yml)

</details>
