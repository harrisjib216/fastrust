# sqlite-zstd (transparent row-level zstd compression for SQLite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-2.0-or-later` · 🟢 active

> SQLite extension that compresses chosen columns row by row with trained zstd dictionaries behind a view, cutting a JSON-heavy database by 75% while making most operations somewhat slower.

| | |
|---|---|
| **Beats** | The same SQLite table stored uncompressed (and per-row compression in application code) |
| **Claimed result** | Size: 'reduces the size by 75%' (2130 MB to 553 MB); random reads on SSD: 2543 it/s (dictionary-based) vs 1900 uncompressed, HDD 127 vs 86; slower elsewhere: sequential reads 245724 vs 313228, inserts 104604 vs 136876, random updates 1519 vs 6058 it/s on SSD |
| **Workload** | 9 million IMDb title.basics rows stored as one JSON column (average 215 bytes), zstd level 19 with four trained dictionaries; batches of 1000 sequential selects, random-ID selects, inserts and updates, with the OS cache cleared before each run |
| **Metric** | iterations per second (batches of 1000 operations); database file size |
| **Hardware** | AMD Ryzen 9 3900X; RAM, SSD and HDD storage |
| **OS** | Arch Linux |
| **Measured** | 2022-07-31 |
| **Last commit** | 2025-06-30 |
| **Platforms** | Loadable SQLite extension (Linux, macOS, Windows) or a Rust library for rusqlite |
| **Install** | cargo add sqlite-zstd (or load the libsqlite_zstd extension) |
| **Links** | [repository](https://github.com/phiresky/sqlite-zstd) · [documentation](https://docs.rs/sqlite-zstd) · [benchmark](https://phiresky.github.io/blog/2022/sqlite-zstd/) |

## Verdict

The size claim holds on the author's IMDb test (2130 MB to 553 MB) and random-ID reads were slightly faster than uncompressed (2543 vs 1900 iterations/s on SSD with dictionaries) after the OS cache was cleared, but every other operation got slower: sequential reads 245724 vs 313228 it/s, inserts 104604 vs 136876, and random-row updates 1519 vs 6058 (about 4x slower, derived from page data). It is a space-for-speed trade with one favourable read pattern, not a speedup.

**Why tier C:** First-party; benchmark code is in the repository and CPU and OS are given, but no rustc or SQLite version, and only one data set.

## Use it when

- Large SQLite tables of redundant text or JSON where disk size matters more than write speed
- Read-mostly data with cold, random point lookups

## Skip it when

- Update-heavy tables: random updates ran about 4x slower in the author's test
- Queries that need indexes on the compressed column: the view hides them from the planner

## How it is fast

Smaller rows mean a smaller B-tree, so cold random lookups read fewer pages; zstd dictionaries trained per partition make small rows compressible and quick to decompress. Writes go through INSTEAD OF triggers and compression happens later in a maintenance call.

## What it costs

- Writes go through triggers and are slower
- Indexes on the compressed column are not used through the view
- Requires loading a native extension

## Problems with the evidence

- One data set, one machine; no SQLite or rustc version
- Random-read gain is small (about 1.3x on SSD) and depends on the number of dictionaries
- Newly inserted rows stay uncompressed until zstd_incremental_maintenance runs

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> My sqlite extension reduces the size by _75%_ without modification to the application code and while retaining all normal querying capabilities.
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> Uncompressed DB: 2130
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> sqlite-zstd transparent compression: 553
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> - name: SSD       sqlite-zstd (no dict): 1976       sqlite-zstd (dictionary-based): 2543       uncompressed: 1900     - name: HDD       sqlite-zstd (no dict): 92       sqlite-zstd (dictionary-based): 127       uncompressed: 86
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> This is a bit surprising: When data is selected randomly, the performance of sqlite-zstd is actually better than the uncompressed database.
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> - name: SSD       sqlite-zstd (no dict): 180897       sqlite-zstd (dictionary-based): 245724       uncompressed: 313228
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> - name: SSD       sqlite-zstd (no dict): 105460       sqlite-zstd (dictionary-based): 104604       uncompressed: 136876
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> - name: SSD       sqlite-zstd (no dict): 1286       sqlite-zstd (dictionary-based): 1519       uncompressed: 6058
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

> Before every benchmark, the operating system cache is cleared. I ran the benchmarks on Arch Linux with Ryzen 3900X CPU.
>
> — [github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76…](https://github.com/phiresky/blog/blob/76f9c01482dd118b4004a903c44caf25c9c76472/posts/2022/sqlite-zstd.md)

</details>
