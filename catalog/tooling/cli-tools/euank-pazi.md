# pazi

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Autojump ("z") replacement in Rust; its benchmarks show jumps in about 2 ms against 31-56 ms for fasd and autojump.

| | |
|---|---|
| **Beats** | Other autojump tools: autojump (Python), fasd (shell/awk) and z (shell) |
| **Claimed result** | Jump: 1.993 ms (pazi, bash) vs 55.875 ms (autojump), 31.463 ms (fasd), 4.126 ms (z); 1000-entry database: 17.763 ms vs 17.811 ms for z; "Both `autojump` and `fasd` end up over 10 times slower" |
| **Workload** | Time from typing a jump command to the shell's working directory changing, and per-cd bookkeeping cost, in bash and zsh |
| **Metric** | Milliseconds per jump or per cd |
| **Hardware** | Intel Core i5-4670K, Samsung 850 EVO SSD |
| **OS** | Linux (bash 4.4.12, zsh 5.5.1) |
| **Toolchain** | rust 1.29.0-nightly (cargo bench --features=nightly,cgroups2) |
| **Measured** | 2018 |
| **Last commit** | 2026-08-09 |
| **Platforms** | Linux and macOS shells (bash, zsh, fish) |
| **Install** | cargo install pazi |
| **Links** | [repository](https://github.com/euank/pazi) · [benchmark](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md) |

## Verdict

On a small database pazi jumped in 1.993 ms against 55.875 ms for autojump, 31.463 ms for fasd and 4.126 ms for z under bash, and it is fastest once background work is counted. But with a 1000-entry database z matched it (17.811 vs 17.763 ms), the numbers date from 2018 on Rust 1.29 nightly, and the README itself says zoxide is comparable or faster.

**Why tier A:** Benchmark harness in the repository (tests/), exact cargo bench command, CPU, SSD, shell versions, tool commits and rustc version all stated.

## Use it when

- You use autojump or fasd and notice the delay on every cd or jump

## Skip it when

- You already use z or zoxide: the README says zoxide is comparable or faster, and z ties pazi on a large database

## How it is fast

A single native binary reads its frecency database and answers directly, without starting a Python interpreter (autojump) or running an awk program over the database (fasd), and it does its bookkeeping synchronously instead of forking background processes.

## What it costs

- GPL-3.0 license
- Still described as a work in progress before 1.0

## Problems with the evidence

- Benchmarks are from 2018 (Rust 1.29 nightly) against tool versions of that time
- With 1000 database entries pazi and z are level
- z could not be benchmarked under zsh because of bugs

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> These benchmarks were all run on a machine with an i5-4670K and a Samsung 850 EVO SSD.
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | rust | 1.29.0-nightly |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `autojump` | `bash` | 18 | 55.875 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `fasd` | `bash` | 32 | 31.463 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `pazi` | `bash` | 502 | 1.993 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `z` | `bash` | 242 | 4.126 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> Both `autojump` and `fasd` end up over 10 times slower.
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `pazi` | `bash` | 49 | 17.763 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> | `z` | `bash` | 40 | 17.811 |
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

> It's worth specifically noting that [zoxide](https://github.com/ajeetdsouza/zoxide) is another autojumper written in Rust, which has comparable performance <sup><sub>(better performance for some benchmarks currently!)</sub></sup>.
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/README.md)

> The `jump_large_db` benchmark measures the same thing as the previous jump benchmark, but after filling the database with 1000 entries.
>
> — [github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251…](https://github.com/euank/pazi/blob/670abc37f832cc5ab9a87b306fb74990102ef251/docs/Benchmarks.md)

</details>
