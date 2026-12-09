# sqloxide (SQL parsing for Python via sqlparser-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core (PyO3, sqlparser-rs) with a Python API` · `MIT` · 🟢 active

> sqlparser-rs for Python; 2.5-5.5x faster than pure-Python sqlglot and 22-95x faster than sqlparse today, but level with sqlglot[c], not the 12x its 2022 README table shows.

| | |
|---|---|
| **Beats** | sqlglot (pure Python, and its mypyc-compiled sqlglot[c] build) and sqlparse |
| **Claimed result** | sqloxide README, mean time in us: sqloxide 30.6219, sqlglot 377.2422 (12.32), sqlparse 1,651.5547 (53.93). sqlglot README, seconds per parse with ratios to pure-Python sqlglot: tpch sqloxide 0.000655 (0.24), sqlglot[c] 0.000740 (0.27), sqlparse 0.014152 (5.22); short 0.000041 (0.18) vs sqlglot[c] 0.000075 (0.33); large_in 0.147765 (0.36) vs sqlglot[c] 0.101644 (0.25); deep_arithmetic 0.003117 (0.40) vs sqlglot[c] 0.002015 (0.26) |
| **Workload** | Parse SQL to an AST: in sqloxide's benchmark one 3-table join; in sqlglot's, 16 generated query shapes (TPC-H, many joins, huge IN lists and VALUES, deep nesting, long CASE). |
| **Metric** | latency |
| **Toolchain** | Python 3.14.3 (sqlglot benchmark) |
| **Last commit** | 2026-11-12 |
| **Platforms** | CPython 3.9-3.14 wheels (including free-threaded 3.13t/3.14t) for Linux, macOS and Windows |
| **Install** | pip install sqloxide |
| **Links** | [repository](https://github.com/wseaton/sqloxide) · [documentation](https://pypi.org/project/sqloxide/) · [benchmark](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md) |

## Verdict

sqloxide's README table (mean 30.6 us vs 377 us for sqlglot, 12.3x; 53.9x vs sqlparse) dates from 2022 and states no hardware or versions. sqlglot's current benchmark, run on Python 3.14.3 over 16 query shapes, puts sqloxide 2.5x-5.5x ahead of pure-Python sqlglot and still 22-95x ahead of sqlparse, but roughly level with sqlglot[c]: from 1.8x faster on a short query to 1.5x slower on huge IN lists and deep arithmetic. The 12x headline against sqlglot no longer holds.

**Why tier B:** The current numbers come from sqlglot's own benchmark (a competitor, independent of sqloxide's author) with public code and the Python version stated but no hardware; sqloxide's own table is first-party, undated on the page and without hardware.

## Use it when

- You need a fast parse of many SQL files into a plain AST (lineage, dependency graphs) and sqlparser-rs's dialects cover yours
- You want to parse from several threads on free-threaded Python

## Skip it when

- You need transpilation, optimization or a rich expression tree: sqlglot[c] parses about as fast and does far more
- You need sqlparse's lossless token stream for formatting

## How it is fast

sqlparser-rs tokenizes and parses in Rust and the AST is converted to Python dicts and lists through serde in one call; sqlparse and pure-Python sqlglot run their tokenizers and parsers in the interpreter. sqlglot[c] compiles the same Python code with mypyc, which closes most of the gap.

## What it costs

- AST shape follows sqlparser-rs and changes with its releases
- A compiled dependency

## Problems with the evidence

- sqloxide's own table was last updated in 2022 (per the repository history) against sqlglot and sqlparse versions of that time
- The output is sqlparser-rs's serde-shaped AST as nested dicts, not a typed tree

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> test_sqloxide 29.6800 (1.0) 50.4300 (1.0) 30.6219 (1.0)
>
> — [github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce055…](https://github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce0555c5983/readme.md)

> test_sqlglot 365.8420 (12.33) 692.8950 (13.74) 377.2422 (12.32)
>
> — [github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce055…](https://github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce0555c5983/readme.md)

> test_sqlparser 1,577.7720 (53.16) 9,751.9699 (193.38) 1,651.5547 (53.93)
>
> — [github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce055…](https://github.com/wseaton/sqloxide/blob/8d805961fecaea7918ecdbec553ccce0555c5983/readme.md)

> [Benchmarks](https://github.com/tobymao/sqlglot/blob/main/benchmarks/parse.py) run on Python 3.14.3 in seconds.
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | Query | sqlglot | sqlglot[c] | sqltree | sqlparse | sqlfluff | sqloxide | polyglot-sql |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | tpch | 0.002709 (1.00) | 0.000740 (0.27) | 0.002172 (0.80) | 0.014152 (5.22) | 0.241027 (88.97) | 0.000655 (0.24) | 0.000698 (0.26) |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | short | 0.000226 (1.00) | 0.000075 (0.33) | 0.000184 (0.81) | 0.000938 (4.15) | 0.031542 (139.47) | 0.000041 (0.18) | 0.000174 (0.77) |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | deep_arithmetic | 0.007760 (1.00) | 0.002015 (0.26) | 0.005927 (0.76) | N/A | 1.359824 (175.22) | 0.003117 (0.40) | 0.002964 (0.38) |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | large_in | 0.407987 (1.00) | 0.101644 (0.25) | 0.467943 (1.15) | N/A | N/A | 0.147765 (0.36) | 0.105854 (0.26) |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> | many_columns | 0.011821 (1.00) | 0.002825 (0.24) | 0.012722 (1.08) | 0.238510 (20.18) | 1.050386 (88.86) | 0.002515 (0.21) | 0.003765 (0.32) |
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/README.md)

> sqloxide.parse_sql(sql, dialect="ansi")
>
> — [github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a0…](https://github.com/tobymao/sqlglot/blob/dcbcd067c8ff0e67add94e9e594ea2d63a043ba0/benchmarks/parse.py)

</details>
