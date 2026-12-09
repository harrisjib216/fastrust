# rhuffle (external-memory line shuffler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Shuffles files larger than RAM 2.6-4.6x faster than terashuf, but GNU shuf was 2x faster on a 5.3 GB file that fit in memory.

| | |
|---|---|
| **Beats** | GNU shuf (in-memory), with terashuf (C++ external-memory shuffler) as the second comparison |
| **Claimed result** | 5.3GB, 55423856 lines: GNU shuf 0m59s, terashuf 5m06s, rhuffle 1m56s; 9.0GB, 21550072 lines: terashuf 8m12s, rhuffle 1m47s, GNU shuf not measurable |
| **Workload** | Shuffle all lines of a 5.3 GB CSV (NYC taxi fare Kaggle data) and a 9.0 GB custom file into a new file |
| **Metric** | Wall-clock time (time, single run) |
| **Hardware** | MacBook Pro 2017, Core i7 3.1GHz, RAM 16GB |
| **OS** | macOS (implied) |
| **Measured** | 2019-08 |
| **Last commit** | 2026-09-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo install rhuffle |
| **Links** | [repository](https://github.com/ctylim/rhuffle) · [documentation](https://docs.rs/rhuffle) · [benchmark](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md) |

## Verdict

'rhuffle works very fast' needs qualifying against its own table. On the 5.3 GB Kaggle file GNU shuf finished in 0m59s and rhuffle in 1m56s, so the default tool was twice as fast whenever the input fits in RAM. rhuffle's real win is over terashuf, the other external-memory shuffler: 2.6x on that file (5m06s) and 4.6x on a 9.0 GB file (8m12s vs 1m47s), where GNU shuf was too slow to measure on a 16 GB machine. The algorithm is a uniform chunk-shuffle-and-merge, so the output is a correct shuffle. These are single `time` runs from 2019 on a MacBook Pro.

**Why tier C:** First-party single runs with commands and machine stated; no tool versions or repetitions.

## Use it when

- The file is larger than available RAM and shuf thrashes
- You need to keep CSV header lines in place (--head)

## Skip it when

- The file fits in memory: GNU shuf was faster in the author's own run

## How it is fast

Reads the input in RAM-sized chunks, Fisher-Yates shuffles each chunk to a temp file, then merges by drawing each next line from a temp file with probability proportional to its remaining lines, giving a uniform shuffle with sequential I/O.

## What it costs

- Needs temporary disk space about the size of the input
- Merge step picks a temp file per line by a linear scan over files

## Problems with the evidence

- Single 2019 runs, no versions for shuf or terashuf
- GNU shuf's failure on the 9.0 GB file on a 16 GB machine is reported without numbers

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - rhuffle works very fast (see [benchmark results](#benchmarks).)
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md)

> Benchmarks are executed on MacBook Pro 2017, Core i7 3.1GHz, RAM 16GB. Execution time is measured by `time`.
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md)

> 5.3GB size, 55423856 lines  |Software|real|user|sys| |---|---|---|---| |GNU shuf|0m59s|0m34s|0m14s| |terashuf|5m06s|4m43s|0m14s| |rhuffle|1m56s|1m06s|0m40s|
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md)

> 9.0GB size, 21550072 lines  |Software|real|user|sys| |---|---|---|---| |GNU shuf|x|x|x| |terashuf|8m12s|7m16s|0m31s| |rhuffle|1m47s|0m39s|0m51s|
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md)

> GNU shuf was impossible to measure (very slow).
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/README.md)

> let shuf: Vec<usize> = fisher_yates_shuffle_n(rows.len());
>
> — [github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a0818893875…](https://github.com/ctylim/rhuffle/blob/ab4015ffb8fb1440d573a31b9a081889387549dd/src/shuffler/shuffle.rs)

</details>
