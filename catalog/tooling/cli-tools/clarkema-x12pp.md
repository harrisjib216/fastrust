# x12pp

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🔴 abandoned

> X12 EDI pretty-printer that splits a 1.3 GB file into segments in 1.3 s against 7.6 s for sed and 8.5 s for perl.

| | |
|---|---|
| **Beats** | GNU sed 4.7 and perl 5.28.2 one-liners that put each X12 segment on its own line |
| **Claimed result** | 1.3G X12 file: x12pp 1.3s vs GNU sed 4.7 7.6s, perl 5.28.2 8.5s and edicat 7m41s |
| **Workload** | Pretty-print (one segment per line) a 1.3 GB X12 EDI file from a RAM disk to /dev/null |
| **Metric** | time (wall clock, single run) |
| **Hardware** | Intel Core i9-7940X |
| **Measured** | 2019-04 |
| **Last commit** | 2020-12-06 |
| **Platforms** | Linux, macOS and other Unix-like systems |
| **Install** | cargo install x12pp |
| **Links** | [repository](https://github.com/clarkema/x12pp) · [documentation](https://docs.rs/crate/x12pp) · [benchmark](https://github.com/clarkema/x12pp/blob/e3c17699a25b3be7299b9b1de7c7e97c63cc64db/README.md) |

## Verdict

On a 1.3 GB X12 file on a RAM disk, x12pp took 1.3s against 7.6s for GNU sed 4.7 and 8.5s for perl 5.28.2 (5.8x and 6.5x, derived from page data), while also reading the segment terminator from the ISA header, handling pre-wrapped input and stopping early on SIGPIPE, which the one-liners don't. Each figure is a single `time` run, but the gap is large and sed's line-oriented model has no reason to have caught up.

**Why tier C:** First-party single runs with the CPU, file size and exact commands stated; the test file isn't published and no toolchain is given.

## Use it when

- You inspect or grep large X12 files and want one segment per line, including partial output piped to head

## Skip it when

- Your files are small, where any of the one-liners is fast enough

## How it is fast

It streams the input through a large buffer, reads the segment terminator once from the ISA header and scans for it with memchr-style byte search, writing segments without regex substitution; sed and perl apply a regex to what is usually one enormous line.

## What it costs

- GPL-3.0 license
- X12 only

## Problems with the evidence

- Single runs timed with time
- Test file not published
- The sed and perl one-liners assume '~' as the terminator and don't handle pre-wrapped input

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> All tests were performed on an Intel Core i9-7940X, using a 1.3G X12 test file located on a RAM disk.
>
> — [github.com/clarkema/x12pp/blob/e3c17699a25b3be7299b9b1de7c7e97c63cc…](https://github.com/clarkema/x12pp/blob/e3c17699a25b3be7299b9b1de7c7e97c63cc64db/README.md)

> | x12pp       | `x12pp`                       | ✓                    | ✓            | ✓        | 1.3s  | | GNU sed 4.7 | `sed -e 's/~/~\n/g'`          | ✗                    | ✗            | ✗        | 7.6s  | | perl 5.28.2 | `perl -pe 's/~[\r\n]*/~\n/g'` | ✗                    | ✓ but slower | ✗        | 8.5s  | | edicat      | `edicat`                      | ✓                    | ✓            |…
>
> — [github.com/clarkema/x12pp/blob/e3c17699a25b3be7299b9b1de7c7e97c63cc…](https://github.com/clarkema/x12pp/blob/e3c17699a25b3be7299b9b1de7c7e97c63cc64db/README.md)

</details>
