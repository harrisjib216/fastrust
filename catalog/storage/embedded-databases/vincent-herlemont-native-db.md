# Native DB (typed embedded database with secondary indexes on redb)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Typed Rust embedded database on redb; its 'Fast' claim links to benchmarks where SQLite wins most rows, by up to 148x.

| | |
|---|---|
| **Beats** | SQLite through rusqlite 0.32 (bundled, default pragmas) with an index per secondary key, and redb 2.4 (its own backend) |
| **Claimed result** | Native DB vs SQLite: insert, 1 secondary key, 1 op per transaction 33.43 us vs 47.86 us (1.43x slower for SQLite); get, 1 key 960.70 ns vs 1.99 us (2.07x slower for SQLite). SQLite faster: insert 1 key, n ops per transaction 5.36 vs 1.68 us (3.19x faster); insert 100 keys 916.36 vs 98.20 us (9.33x); get 100 keys 241.06 vs 49.21 us (4.90x); range 1 key 1.88 ms vs 706.00 us (2.66x); delete 100 keys, n ops per transaction 349.38 vs 2.36 us (148.25x). redb alone: insert 1.09 us, get 492.15 ns (1.95x faster than Native DB). |
| **Workload** | Criterion benchmarks of insert, get, secondary-key range select and delete with 1 to 100 secondary keys per record, one operation per transaction (1:T) or all operations in one transaction (n:T); serialization overhead excluded. |
| **Metric** | latency (time per operation) |
| **Measured** | 2025-01-08 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Any Rust target redb supports |
| **Install** | cargo add native_db native_model |
| **Links** | [repository](https://github.com/vincent-herlemont/native_db) · [documentation](https://docs.rs/native_db) · [benchmark](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md) |

## Verdict

The README's 'Fast' links to a comparison in which SQLite wins most rows. Native DB beats SQLite only with one secondary key and one operation per transaction (1.43x on inserts, 2.07x on gets, 1.53x on deletes). SQLite wins most other rows, by 1.5x to 148x with batched transactions or many indexes (Native DB keeps a small lead on range scans with 100 indexes), and redb alone is about 2x to 5x faster than Native DB on top of it.

**Why tier C:** First-party Criterion suite with public code, but no hardware, OS or toolchain stated, and the author calls it an initial version.

## Use it when

- Small apps with one or two indexes doing single-record reads and commits, where it beat SQLite by 1.4x to 2.1x
- You want typed models with automatic migration and no SQL

## Skip it when

- Records with many secondary keys: SQLite was 3x to 9x faster on inserts and gets with 10 to 100 indexes
- Bulk work inside one transaction: the README flags a large Native DB overhead there (deletes up to 148x slower than SQLite)
- You need raw speed with no secondary indexes: use redb directly, about 2x faster on gets and inserts

## How it is fast

It stores serialized structs in redb's copy-on-write B+trees and keeps each secondary key as another redb table, with no SQL parsing or planning. That is cheap for a single keyed read or write, but each extra secondary key adds a separate table update, which is where SQLite's indexes pull ahead.

## What it costs

- Single-file redb backend: one writer at a time
- No query language; range queries only on declared keys

## Problems with the evidence

- First-party benchmark with no hardware or toolchain stated; the author calls it an initial version
- Results date from January 2025 with redb 2.4 and rusqlite 0.32; the crate now depends on redb 3.0
- SQLite ran with default pragmas (rollback journal, synchronous FULL), as Native DB ran with redb's durable defaults
- The competing Factomic database's README (Ryzen 7 9800X3D, Windows 11, Samsung 990 PRO, native_db 0.8.2 on redb with Immediate durability against rusqlite 0.43 in WAL with synchronous=FULL) found the same pattern with current versions: native_db read one key 3.1x faster than SQLite (824 ns vs 2.565 µs) but committed 100 writes slightly slower (3.058 vs 2.849 ms) and read 100-key ranges 1.8x slower (15.41 vs 8.70 µs), and plain redb beat native_db on every row.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> - Fast, see `sqlite` vs `redb` vs `native_db` benchmarks.
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/README.md)

> Native DB will be further improved in the future as performance issues have not yet been addressed.
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> ### Insert
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`1:SK with n:T`**   | `5.36 us` (✅ **1.00x**)   | `5.42 us` (✅ **1.01x slower**)      | `5.37 us` (✅ **1.00x slower**)   | `1.09 us` (🚀 **4.90x faster**)  | `1.68 us` (🚀 **3.19x faster**)   |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`1:SK with 1:T`**   | `33.43 us` (✅ **1.00x**)  | `428.91 us` (❌ *12.83x slower*)     | `33.31 us` (✅ **1.00x faster**)  | `15.66 us` (🚀 **2.13x faster**) | `47.86 us` (❌ *1.43x slower*)    |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`100:SK with 1:T`** | `916.36 us` (✅ **1.00x**) | `1.23 ms` (❌ *1.34x slower*)        | `923.44 us` (✅ **1.01x slower**) | `N/A`                           | `98.20 us` (🚀 **9.33x faster**)  |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`1:SK`**   | `960.70 ns` (✅ **1.00x**) | `960.34 ns` (✅ **1.00x faster**)    | `957.75 ns` (✅ **1.00x faster**) | `492.15 ns` (🚀 **1.95x faster**) | `1.99 us` (❌ *2.07x slower*)     |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`100:SK`** | `241.06 us` (✅ **1.00x**) | `265.73 us` (✅ **1.10x slower**)    | `246.91 us` (✅ **1.02x slower**) | `N/A`                            | `49.21 us` (🚀 **4.90x faster**)  |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`1:SK value range`**    | `1.88 ms` (✅ **1.00x**) | `1.88 ms` (✅ **1.00x faster**)      | `1.91 ms` (✅ **1.02x slower**)   | `706.00 us` (🚀 **2.66x faster**)  |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`100:SK with n:T`** | `349.38 us` (✅ **1.00x**) | `350.17 us` (✅ **1.00x slower**)    | `349.73 us` (✅ **1.00x slower**) | `N/A`                           | `2.36 us` (🚀 **148.25x faster**)  |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> | **`1:SK with 1:T`**   | `30.76 us` (✅ **1.00x**)  | `30.75 us` (✅ **1.00x faster**)     | `31.38 us` (✅ **1.02x slower**)  | `14.65 us` (🚀 **2.10x faster**) | `46.96 us` (❌ *1.53x slower*)     |
>
> — [github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338…](https://github.com/vincent-herlemont/native_db/blob/fd610369afeb86ccffdd338ad07bf7639c447198/benches/README.md)

> redb = "2.4.0"
>
> — [github.com/vincent-herlemont/native_db/blob/0074e6825f31646ecf329a6…](https://github.com/vincent-herlemont/native_db/blob/0074e6825f31646ecf329a69cea29b27f0b54abc/Cargo.toml)

> rusqlite = { version = "0.32.1", features = ["bundled"] }
>
> — [github.com/vincent-herlemont/native_db/blob/0074e6825f31646ecf329a6…](https://github.com/vincent-herlemont/native_db/blob/0074e6825f31646ecf329a69cea29b27f0b54abc/Cargo.toml)

> Specs: AMD Ryzen 7 9800X3D, 94 GiB RAM, Windows 11 Home 26200, Samsung SSD 990 PRO 1TB.
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> - native_db 0.8.2
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> | Benchmark | Factomic | fjall | redb | rusqlite | heed | native_db |
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> | `commit_100` | 1.577 ms | 1.769 ms | 2.872 ms | 2.849 ms | 273.2 µs | 3.058 ms |
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> | `point_read` | 785 ns | 314 ns | 755 ns | 2.565 µs | 149 ns | 824 ns |
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> | `range_read_100` | 18.13 µs | 14.51 µs | 8.78 µs | 8.70 µs | 5.03 µs | 15.41 µs |
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

> Comparisons use fjall `SyncAll`, redb/native_db `Immediate`, SQLite WAL with `synchronous=FULL`, and normal durable LMDB commits.
>
> — [github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0…](https://github.com/Monitor221hz/factomic/blob/726347eaad62eb4693d34ae9a7cd0ff5fc8887af/README.md)

</details>
