# venndb (append-only in-memory table with bitmap-indexed flag columns, against SQLite and a linear scan)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Derive-macro in-memory table with a bitmap per flag and label value; a random row matching several filters took about 0.2-29 µs where SQLite took milliseconds, and roaring gets close on some.

| | |
|---|---|
| **Beats** | An in-memory SQLite table (sqlite crate 0.37.4) with an index per filter column, and a plain Vec scanned per query; a hand-written roaring-bitmap index alongside |
| **Claimed result** | Median times, 1_000_000 records, venn vs roaring vs sqlite vs naive: 3 bool filters 198.8 ns vs 14.55 µs vs 43.48 ms vs 7.307 ms; tcp + country 1.871 µs vs 17.38 µs vs 5.985 ms vs 8.876 ms; tcp + 5 cities 2.348 µs vs 50.71 µs vs 7.121 ms vs 10.33 ms; build 113.7 ms vs 367.6 ms vs 3.785 s. 100_000 records: 2 bool + 2 maps 2.303 µs vs 3.505 µs vs 157.6 µs vs 713.4 µs |
| **Workload** | A rama-style proxy table with 7 boolean properties and 5 label columns (state, city and ASN with up to 1,000, 10,000 and 5,000 values) at 100,000 and 1,000,000 rows: building, lookup by key, and picking a random row matching combinations of filters |
| **Metric** | median time per operation |
| **Hardware** | Apple M4 Max, 64 GB (16-inch MacBook Pro, 2024) |
| **OS** | macOS Tahoe 26.5.2 |
| **Toolchain** | just bench-full; sqlite crate 0.37.4, roaring 0.12.0; rustc version not stated (MSRV 1.96) |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any Rust target (std) |
| **Install** | cargo add venndb |
| **Links** | [repository](https://github.com/plabayo/venndb) · [documentation](https://docs.rs/venndb) · [benchmark](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md) |

## Verdict

On a 1-million-row proxy table on an M4 Max, picking a random row matching 3 boolean filters took 198.8 ns in venndb against 43.48 ms in SQLite and 7.307 ms for a Vec scan, and mixed flag-and-label queries took 1.9-28.8 µs against 1.9-11.6 ms in SQLite. A hand-written roaring-bitmap index came within 1.1x-1.5x of venndb on three of the plain filter queries, so most of the gain is bitmap indexing, which venndb generates from a derive macro.

**Why tier C:** First-party Criterion-style medians with the benchmark code and command in the repository and the machine stated, but no compiler version, and SQLite is driven through SQL text prepared on every call.

## Use it when

- Mostly static data loaded at startup and queried constantly by flags and a few categorical columns, such as proxy or server pools
- You need a random row among the matches, fast, in-process

## Skip it when

- Data changes or rows are deleted often: venndb is append-only
- You need ranges, joins, ordering or ad-hoc queries; the README says not to replace a database with it

## How it is fast

The derive macro generates one bitmap per boolean column and per distinct value of each filter-map column, so a query is a few bitwise ANDs over machine words followed by picking a set bit at random; there is no SQL parsing, planning or row decoding, and rows are never deleted so the bitmaps stay dense.

## What it costs

- Append-only; schema fixed at compile time by the derive
- Memory per distinct label value (61.79 MB of index at 1M rows)

## Problems with the evidence

- SQLite is queried with SQL strings built and prepared on each call (ORDER BY RANDOM() LIMIT 1), which inflates its small-query times
- One synthetic table shape on one machine
- Against the hand-written roaring index the gain on plain filter queries ranges from 1.1x to 73x rather than thousands (derived from page data)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Macbook Pro — 16 inch (2024), OS: Tahoe 26.5.2 Chip: Apple M4 Max, Memory: 64 GB
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> The benchmarks test 4 different implementations of a proxy database, shaped like the one of [`rama`](https://ramaproxy.org): 7 `bool` properties and 5 filter maps, of which the state, city and ASN have up to 1 000, 10 000 and 5 000 distinct values.
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> Database with `100_000` records:
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> | 2 `bool` filters, 2 filter maps: `tcp + datacenter + country + city` | 2.303 µs | 3.505 µs | 157.6 µs | 713.4 µs |
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> Database with `1_000_000` records:
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> | create the database (`from_rows`) | 113.7 ms | 367.6 ms | 3.785 s | - |
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> | 3 `bool` filters: `tcp + socks5 + datacenter` | 198.8 ns | 14.55 µs | 43.48 ms | 7.307 ms | | 1 `bool` filter, 1 filter map: `tcp + country` | 1.871 µs | 17.38 µs | 5.985 ms | 8.876 ms | | 2 `bool` filters, 2 filter maps: `tcp + datacenter + country + city` | 25.34 µs | 28.39 µs | 1.854 ms | 8.631 ms | | 1 `bool` filter, 2 filter maps: `mobile + pool + 3 countries` | 28.84 µs | 99.71 µs | 11.57 …
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> | memory of the index, at its peak | 61.79 MB | 59.49 MB | - | - |
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

> "SELECT id FROM proxies WHERE {} ORDER BY RANDOM() LIMIT 1",
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/benches/proxies/mod.rs)

> Do not try to replace your usual database needs with it.
>
> — [github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e83…](https://github.com/plabayo/venndb/blob/c2beee500125a5a8100c39bfce5e28076e8389c7/README.md)

</details>
