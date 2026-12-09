# loe (CRLF/LF line-ending converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Line-ending converter about 1.4x faster than dos2unix in its README, though the same table shows tr -d '\r' twice as fast as loe.

| | |
|---|---|
| **Beats** | dos2unix / unix2dos 7.4.0 (and tr -d '\r') |
| **Claimed result** | ~1.4 times faster than dos2unix: loe -e ascii 962.9 ms vs dos2unix -n 1358.8 ms; LF to CRLF 1105.6 ms vs unix2dos 1763.6 ms; in place 1086.4 ms vs 1354.0 ms; tr -d '\r' 472.4 ms |
| **Workload** | Converting a 144 MB, 200k-line ASCII file between CRLF and LF, page cache dropped before each run |
| **Metric** | time (hyperfine mean) |
| **Hardware** | Intel Core i5-4200M @ 2.50GHz, Samsung SSD 840 |
| **OS** | Arch Linux, kernel 4.20.5 |
| **Toolchain** | loe 0.2.0 (rustc version not stated) |
| **Measured** | 2019-02 |
| **Last commit** | 2022-05-28 |
| **Platforms** | Any |
| **Install** | cargo install loe |
| **Links** | [repository](https://github.com/pnevyk/loe) · [documentation](https://docs.rs/loe) · [benchmark](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md) |

## Verdict

On a 144 MB file loe is 1.25-1.6x faster than dos2unix/unix2dos, as claimed, but the same table shows plain `tr -d '\r'` converting CRLF to LF in 472.4 ms, about twice as fast as loe's 962.9 ms, so 'very fast' holds only against dos2unix. dos2unix also does more (binary detection, code pages).

**Why tier C:** First-party hyperfine runs with cold caches, CPU, disk, kernel and tool versions stated; no rustc version.

## Use it when

- You want a library function for CRLF/LF conversion inside a Rust program

## Skip it when

- You only need CRLF to LF on the command line: tr -d '\r' was faster in the author's own run
- You need dos2unix's code-page conversion or BOM handling

## How it is fast

Streams fixed-size byte buffers and rewrites \r\n/\n directly, with optional ASCII/UTF-8 validation, instead of dos2unix's per-character code-page and binary-file handling.

## What it costs

- Fewer features than dos2unix

## Problems with the evidence

- Cold-cache runs on a 2013 laptop CPU and SATA SSD; I/O is a large share of the time
- Benchmarked version 0.2.0, February 2019

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `loe -e ascii -o out.txt bench.txt` | 962.9 ± 14.2 | 950.3…996.6 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `dos2unix -n bench.txt out.txt` | 1358.8 ± 94.1 | 1214.3…1502.9 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `loe -e ascii -n crlf -o out.txt bench.txt` | 1105.6 ± 18.0 | 1077.4…1135.2 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `unix2dos -n bench.txt out.txt` | 1763.6 ± 118.5 | 1636.4…1985.2 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `loe -e ascii -o bench.txt bench.txt` | 1086.4 ± 20.3 | 1050.0…1129.2 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `dos2unix bench.txt` | 1354.0 ± 81.1 | 1246.4…1484.0 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | `tr -d '\r' < bench.txt > out.txt` | 472.4 ± 4.3 | 466.8…478.9 |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> On average, loe is ~1.4 times faster than dos2unix.
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

> | Processor | Intel(R) Core(TM) i5-4200M CPU @ 2.50GHz |
>
> — [github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a…](https://github.com/pnevyk/loe/blob/5977e4c20c63ce4828b1f897e2e26accef86987a/README.md)

</details>
