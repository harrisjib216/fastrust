# uindex (in-memory PEG-structured index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0+` · 🔴 abandoned

> Experimental in-memory index over PEG-parsed facts that beat in-memory SQLite driven from Python on simple inserts and lookups, but not on a join.

| | |
|---|---|
| **Beats** | In-memory SQLite driven from Python's sqlite3 module |
| **Claimed result** | Simple triples: insert 4.36 vs 12.52 μs, query 4.00 vs 7.94 μs; two-row intersection query 9.69 vs 21.79 μs; three-table schema: insert 10.25 vs 47.56 μs (SQLite also checked for duplicates), query 16.94 vs 12.82 μs (SQLite faster). |
| **Workload** | Up to 10,000,000 triples (or 1,000,000 rows per table) held in memory; single-answer and join queries |
| **Metric** | μs per operation |
| **Measured** | 2021-05 |
| **Last commit** | 2021-05-23 |
| **Platforms** | Any Rust target |
| **Install** | cargo add uindex |
| **Links** | [documentation](https://docs.rs/uindex) · [benchmark](https://static.crates.io/readmes/uindex/uindex-0.1.1.html) |

## Verdict

The README reports uindex inserting a triple in 4.36 µs against SQLite's 12.52 µs and answering a single-row query in 4.00 µs against 7.94 µs, but SQLite was driven from Python, so every SQLite operation also pays interpreter and driver overhead that the Rust side does not; on a three-table join query SQLite was faster (12.82 µs vs 16.94 µs). uindex has no persistence and uses 2 to 3 times SQLite's memory, the author says it is not an SQLite alternative, and the source repository is no longer reachable.

**Why tier C:** First-party numbers in the crate README; no hardware or versions stated, and the linked benchmark code is gone with the repository.

## Use it when

- Research or prototypes that query tree-structured facts with variables, where SQL schemas are awkward

## Skip it when

- Anything needing persistence, transactions or a maintained engine
- Join-style relational queries, where SQLite was faster

## How it is fast

Facts are parsed by a user-supplied PEG grammar into paths of a tree index, so a fully specified query is a path lookup that does not depend on database size, and everything stays in Rust memory with no SQL layer.

## What it costs

- 2 to 3 times SQLite's memory for the same data
- No persistence

## Problems with the evidence

- SQLite was measured through Python, adding interpreter and driver overhead to every operation
- No hardware or versions stated; benchmark code links point to a repository that no longer exists
- Version 0.1, in memory only

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Here we compare the performance of uindex with the performance of in memory SQLite (driven from python). This is not to say that uindex can be considered an alternative to SQLite,
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> Typically, a uindex db would take between 2 and 3 times the memory of a SQLite db with the same data.
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> insert 4.36 +/- 0.45 μs 12.52 +/- 1.26 μs query 4.00 +/- 0.53 μs 7.94 +/- 0.91 μs
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> query 9.69 +/- 0.73 μs 21.79 +/- 2.55 μs
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> insert 10.25 +/- 0.86 μs 47.56 +/- 8.01 μs query 16.94 +/- 1.06 μs 12.82 +/- 0.75 μs
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> Note that for SQLite, in this case we wanted to check for duplicates before inserting, affecting the performance.
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> We added up to 10.000.000 entries,
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

> At the moment uindex does not even have persistence;
>
> — [static.crates.io/readmes/uindex/uindex-0.1.1.html](https://static.crates.io/readmes/uindex/uindex-0.1.1.html)

</details>
