# sqlite-fastrand (SQLite random-number extension)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> SQLite extension with fastrand-backed random functions, about 2.6x faster than SQLite's random() and 1.6x faster than randomblob().

| | |
|---|---|
| **Beats** | SQLite's built-in random() and randomblob() functions |
| **Claimed result** | fastrand_int64() about 2.6x faster than random(); fastrand_blob() about 1.6x faster than randomblob() |
| **Workload** | select count(random()) over generate_series of 1e6 rows vs the same with fastrand_int64(); 1e5 blobs of 1024 bytes with randomblob vs fastrand_blob, in the sqlite3 CLI |
| **Metric** | query wall time (hyperfine) |
| **Last commit** | 2023-11-27 |
| **Platforms** | Loadable SQLite extension for Linux x86_64, macOS and Windows; Python, Node, Deno and Datasette packages |
| **Install** | Load the fastrand0 extension (pip install sqlite-fastrand, npm install sqlite-fastrand, or cargo add sqlite-fastrand) |
| **Links** | [repository](https://github.com/asg017/sqlite-fastrand) · [documentation](https://docs.rs/sqlite-fastrand) · [benchmark](https://github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb0b36336cf12e/README.md) |

## Verdict

The README reports fastrand_int64() about 2.6x faster than random() and fastrand_blob() about 1.6x faster than randomblob(), from a public hyperfine script over a million calls; the gain is plausible because the extension uses the non-cryptographic fastrand (wyrand) generator, while SQLite's built-ins draw from its cryptographic-quality PRNG. Only rounded ratios are published.

**Why tier C:** First-party; bench.sh (hyperfine, 1e6 integers and 1e5 1 KiB blobs) is public, but only rounded ratios are published, with no machine, SQLite version or date.

## Use it when

- Generating large volumes of random test data inside SQLite
- You want ranges, seeds, booleans or characters without abs(random()) % n tricks

## Skip it when

- You need unpredictable values (tokens, IDs exposed to users): the output is not cryptographically secure

## How it is fast

Uses the small non-cryptographic wyrand generator from the fastrand crate instead of SQLite's cryptographic-quality PRNG.

## What it costs

- Not cryptographically secure

## Problems with the evidence

- Only rounded ratios, no absolute times or machine
- Pre-1.0 extension unchanged since 2023

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> According to my local benchmarks, `fastrand_int64()` is about 2.6x faster than SQLite's `random()`, and `fastrand_blob()` is about 1.6x faster than `randomblob()`.
>
> — [github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb…](https://github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb0b36336cf12e/README.md)

> However, it yields psuedo-random results and isn't "truly" random.
>
> — [github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb…](https://github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb0b36336cf12e/README.md)

> hyperfine --warmup=10 \   "sqlite3 :memory: 'select count(random()) from generate_series(1, $END);'"
>
> — [github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb…](https://github.com/asg017/sqlite-fastrand/blob/2fdf7ed5117bad3385d3b3c643bb0b36336cf12e/bench.sh)

</details>
