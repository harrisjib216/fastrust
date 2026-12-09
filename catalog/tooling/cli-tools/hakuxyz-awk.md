# awk (POSIX awk with GNU extensions in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust awk billed as fast that its own benchmarks show 3x to 8x slower than gawk on record processing.

| | |
|---|---|
| **Beats** | gawk 5.4.1 (GNU awk) |
| **Claimed result** | One warm run, ms, awk vs gawk: sum 3M records 3170 vs 622; print two fields of 3M records 3152 vs 705; regex filter 1M records 4159 vs 517; regex FS 1065 vs 975; gsub 1976 vs 381; string FS 838 vs 257; startup x1000 1466 vs 1878 |
| **Workload** | Seven awk jobs over generated records (sums, field printing, regex filters, gsub, field splitting) plus 1000 start-ups on /etc/passwd. |
| **Metric** | wall time (ms, one warm run) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Any Rust target (Rust 1.88+) |
| **Install** | cargo install awk |
| **Links** | [repository](https://github.com/hakuxyz/awk) · [documentation](https://docs.rs/awk) · [benchmark](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md) |

## Verdict

Billed as a fast awk that is competitive on text processing, its own benchmark table has it 3x to 8x slower than gawk on every record-processing workload (summing 3M records 3170 ms against 622 ms, a regex filter 4159 against 517 ms, string field splitting 838 against 257 ms), level only on regex field splitting, and ahead only on start-up (1466 against 1878 ms for 1000 runs).

**Why tier C:** First-party; the benchmark script is in the repository, but each figure is one warm run and no machine or toolchain is stated.

## Skip it when

- Any record-heavy awk job: gawk (or the Rust frawk) is several times faster

## How it is fast

A tree-walking interpreter with fast process start-up; it has no compiled or bytecode fast path for record loops.

## Problems with the evidence

- One warm run per workload, machine unstated
- Its own summary says gawk is still several times faster on record-heavy numeric loops

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> A fast `awk` written in Rust. It is a drop-in replacement for the system `awk`,
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> It starts faster than gawk and is competitive on text processing, while gawk still leads on numeric-heavy loops
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> `tools/bench.sh` compares against gawk 5.4.1 on the same machine (one warm run per workload, milliseconds):
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | sum 3M records               | 3170  | 622   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | print `$1 $3`, 3M records    | 3152  | 705   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | regex filter 1M records      | 4159  | 517   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | regex FS, 1M records         | 1065  | 975   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | gsub, 1M records             | 1976  | 381   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | string FS, 1M records        | 838   | 257   |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> | startup x1000 (`/etc/passwd`)| 1466  | 1878  |
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

> The honest summary: startup and small jobs are faster here, and regex field splitting is on par, but gawk's C interpreter is still several times faster on record-heavy numeric loops.
>
> — [github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e2985684…](https://github.com/hakuxyz/awk/blob/bd08df5a4fd01f2393e58b904416ab4e29856846/README.md)

</details>
