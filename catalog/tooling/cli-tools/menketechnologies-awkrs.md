# awkrs (awk implementation with a bytecode VM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> awk/gawk/mawk-compatible interpreter with a fused bytecode VM; 2-31x faster than gawk on nine of ten 1M-line benchmarks, tied on associative arrays.

| | |
|---|---|
| **Beats** | GNU gawk 5.4.0 (also mawk 1.3.4 and macOS's BSD awk) |
| **Claimed result** | Apple M5 Max, 1M lines, hyperfine means (BSD awk / gawk / mawk / awkrs bytecode): { print $1 } 195.0 / 100.8 / 66.2 / 16.1 ms; { s += $1 } 158.5 / 62.9 / 37.5 / 12.9 ms; { print $1, $3, $5 } 647.6 / 266.1 / 156.6 / 55.8 ms; /alpha/ no matches 191.8 / 351.4 / 19.3 / 11.1 ms; a[$5] += 1 826.2 / 342.4 / 610.0 / 343.7 ms; BEGIN loop 15.8 / 20.7 / 9.7 / 9.6 ms; gsub no match 291.5 / 436.3 / 74.3 / 13.9 ms |
| **Workload** | Ten awk programs (field printing, summing, regex filter, associative array, conditional print, field arithmetic, string concatenation, gsub, a BEGIN loop) over 1M-line inputs generated with seq and awk; awkrs single-threaded (-j 1 default) |
| **Metric** | Wall time (hyperfine mean) |
| **Hardware** | Apple M5 Max |
| **OS** | macOS (Darwin 25.4.0, arm64) |
| **Toolchain** | awkrs 0.1.18 release build; gawk 5.4.0 and mawk 1.3.4 from Homebrew |
| **Measured** | 2026-04-10 |
| **Last commit** | 2026-11-30 |
| **Platforms** | macOS and Linux (Unix-specific features such as poll-based read timeouts) |
| **Install** | cargo install awkrs |
| **Links** | [repository](https://github.com/MenkeTechnologies/awkrs) · [documentation](https://docs.rs/awkrs) · [benchmark](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/benchmarks/benchmark-results.md) |

## Verdict

In one hyperfine run per workload on an Apple M5 Max, single-threaded awkrs beat gawk on nine of ten programs and mawk on all ten, one of them by 0.1 ms: { print $1 } over 1M lines took 16.1 ms against gawk's 100.8 ms (6.3x) and mawk's 66.2 ms, summing a column 12.9 ms against 62.9 ms, and a no-match gsub 13.9 ms against 436.3 ms. The associative-array test is a tie with gawk (343.7 vs 342.4 ms) and the CPU-bound BEGIN loop is level with mawk (9.6 vs 9.7 ms); against gawk the other gains run from 2.2x to 31x (derived from page data). Several wins come from special-cased fast paths on mmap'd regular files (raw byte field parsing, a memmem scan when a gsub literal is absent), on synthetic numeric input from seq.

**Why tier C:** First-party, but the script, generated results file, machine and all four engines' versions are published; the Rust toolchain is not stated and the numbers are from awkrs 0.1.18, eight months and many releases before the current 0.5.11.

## Use it when

- Large log or column files processed with simple field, sum and filter programs
- Replacing gawk in pipelines where its gawk-extension coverage is enough

## Skip it when

- Programs dominated by associative arrays, where it ties gawk
- Scripts relying on gawk features it documents as gaps, such as the interactive debugger or arbitrary .so extensions

## How it is fast

Programs compile to a bytecode VM with fused superinstructions; regular files are memory-mapped and common shapes take special paths (the Nth whitespace field parsed straight from the buffer, numeric fields parsed in one scan, a memmem pre-check that skips gsub when the literal is absent); numeric hot loops can be JIT-compiled through fusevm/Cranelift, and parallel-safe programs can run records across rayon threads with -j.

## What it costs

- A large, fast-moving codebase with awkrs-only extensions; compatibility gaps are documented in its compatibility matrix

## Problems with the evidence

- Results are from awkrs 0.1.18 (April 2026) and its since-removed JIT; the README says to re-run the script
- Synthetic numeric input from seq; regex and gsub tests have no matches, which the fast paths short-circuit
- Single machine, one hyperfine invocation per table

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> Performance goal: beat `awk`/`mawk`/`gawk` on supported workloads
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> Default `-j`/`--threads` is **1**.
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> **Caveat (2026-06-01):** the `awkrs (JIT)` rows below were generated against awkrs's *former* in-tree Cranelift module (`src/jit.rs`), which has since been removed
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> - **Generated at (UTC):** 2026-04-10 08:41:27 - **uname:** `Darwin 25.4.0 arm64` - **CPU (macOS sysctl):** Apple M5 Max
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/benchmarks/benchmark-results.md)

> (`GNU Awk 5.4.0, API 4.1, PMA Avon 8-g1, (GNU MPFR 4.2.2, GNU MP 6.3.0)`)
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/benchmarks/benchmark-results.md)

> (`mawk 1.3.4 20260302`)
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/benchmarks/benchmark-results.md)

> (`awkrs 0.1.18`)
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/benchmarks/benchmark-results.md)

> | BSD awk | 195.0 ms | 179.8 ms | 221.6 ms | 12.43× | | gawk | 100.8 ms | 92.8 ms | 115.8 ms | 6.42× | | mawk | 66.2 ms | 61.9 ms | 78.4 ms | 4.22× | | awkrs (JIT) | 15.7 ms | 13.3 ms | 19.6 ms | **1.00×** | | awkrs (bytecode) | 16.1 ms | 13.1 ms | 20.2 ms | 1.03× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 158.5 ms | 147.0 ms | 172.7 ms | 12.27× | | gawk | 62.9 ms | 58.4 ms | 68.9 ms | 4.87× | | mawk | 37.5 ms | 33.7 ms | 39.9 ms | 2.90× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | awkrs (bytecode) | 12.9 ms | 11.5 ms | 16.1 ms | **1.00×** |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 647.6 ms | 623.5 ms | 686.3 ms | 11.60× | | gawk | 266.1 ms | 257.4 ms | 301.8 ms | 4.77× | | mawk | 156.6 ms | 149.8 ms | 170.7 ms | 2.81× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | awkrs (bytecode) | 55.8 ms | 53.4 ms | 61.6 ms | **1.00×** |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 191.8 ms | 180.1 ms | 208.9 ms | 17.31× | | gawk | 351.4 ms | 342.7 ms | 363.3 ms | 31.72× | | mawk | 19.3 ms | 17.5 ms | 21.8 ms | 1.74× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | awkrs (bytecode) | 11.1 ms | 9.5 ms | 14.6 ms | 1.00× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 826.2 ms | 792.2 ms | 896.0 ms | 2.43× | | gawk | 342.4 ms | 330.6 ms | 362.5 ms | 1.01× | | mawk | 610.0 ms | 588.9 ms | 648.7 ms | 1.79× | | awkrs (JIT) | 340.0 ms | 324.2 ms | 377.7 ms | **1.00×** | | awkrs (bytecode) | 343.7 ms | 323.5 ms | 356.7 ms | 1.01× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 15.8 ms | 14.0 ms | 18.6 ms | 1.71× | | gawk | 20.7 ms | 18.8 ms | 22.9 ms | 2.24× | | mawk | 9.7 ms | 8.3 ms | 11.4 ms | 1.06× | | awkrs (JIT) | 9.2 ms | 8.4 ms | 12.0 ms | **1.00×** | | awkrs (bytecode) | 9.6 ms | 8.2 ms | 12.0 ms | 1.04× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> | BSD awk | 291.5 ms | 282.3 ms | 300.4 ms | 21.15× | | gawk | 436.3 ms | 425.7 ms | 459.3 ms | 31.66× | | mawk | 74.3 ms | 68.8 ms | 84.2 ms | 5.39× | | awkrs (JIT) | 13.8 ms | 12.8 ms | 16.2 ms | **1.00×** | | awkrs (bytecode) | 13.9 ms | 12.7 ms | 17.6 ms | 1.01× |
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> On regular-file input, awkrs uses a **slurp inline** path: byte `memmem` scan + `print` with no VM or per-line `set_field_sep_split` when the literal is absent.
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/README.md)

> command seq 1 "$LINES" >"$TMP1"
>
> — [github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034cc…](https://github.com/MenkeTechnologies/awkrs/blob/bc34c71d5e47d50e3408a6034ccb56ffa0749407/scripts/benchmark-vs-awk.sh)

</details>
