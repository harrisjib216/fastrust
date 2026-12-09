# FEnum (Rust NIF replacement for Enum on integer lists)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Rustler NIF) with an Elixir wrapper` · `MIT` · 🟢 active

> A drop-in Enum replacement that sends sort, uniq and frequencies on integer lists to Rust, 4-19x faster on a million elements, and forwards everything else to Enum.

| | |
|---|---|
| **Beats** | Elixir's Enum module on lists of integers |
| **Claimed result** | 1M random integers, list input: sort 9.61 vs 54.39 ips (5.66x), uniq 4.08 vs 78.11 (19.14x), frequencies 2.90 vs 12.03 (4.15x); reverse, dedup, sum, min, max, member? =Enum. Packed binary input vs Enum on a list: uniq 38.88x, sum 18.36x, sort 9.33x. Chains: sort + uniq + sum 348.8 ms vs 27.5 ms (12.70x) |
| **Workload** | Single Enum-style calls and short pipelines over 1,000,000 random integers |
| **Metric** | iterations per second |
| **Hardware** | not stated |
| **Toolchain** | release profile lto = "fat"; rustler 0.37 |
| **Last commit** | 2026-04-24 |
| **Platforms** | Elixir on the BEAM (NIF built per platform) |
| **Install** | {:f_enum, "~> 0.1.0"} in mix.exs |
| **Links** | [repository](https://github.com/pjullrich/f_enum) · [documentation](https://hex.pm/packages/f_enum) · [benchmark](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md) |

## Verdict

On 1M random integers sort is 5.66x, uniq 19.14x and frequencies 4.15x faster than Enum, matching the "up to 20x" claim; the README itself shows every other list function forwards to Enum (=Enum), and the larger figures need input already packed as a binary of 64-bit integers.

**Why tier C:** First-party; the Benchee script is in the repository, but no hardware, OTP or Elixir version or date is given.

## Use it when

- Sorting, deduplicating or counting large integer lists
- Pipelines that can stay in chain mode or work on packed binaries

## Skip it when

- Non-integer data (maps, floats, strings), which is forwarded to Enum
- Functions other than sort, uniq and frequencies on lists, which gain nothing
- Small lists where the NIF call and copying dominate

## How it is fast

The list is copied once into a Rust Vec<i64>, sorted with sort_unstable or deduplicated and counted with FxHash sets and maps, and copied back; chain mode keeps the data in Rust between steps, and packed binaries skip the list conversion entirely.

## What it costs

- A native NIF dependency
- Integer lists only (i64)

## Problems with the evidence

- No hardware or runtime versions are published
- The binary-input rows compare FEnum on pre-packed binaries against Enum on lists
- Large NIF calls on 1M elements can block a scheduler

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A drop-in replacement for `Enum` backed by Rust NIFs. Simply rename `Enum` to `FEnum` and your integer-list code gets up to 20x faster. For chained operations, you can get even bigger speedups.
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> All benchmarks use 1,000,000 random integers. Run them yourself with `mix run bench/fenum_bench.exs`.
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> | Function | Enum ips | FEnum ips | Speedup | Avg time | |---|---|---|---|---| | sort | 9.61 | 54.39 | 5.66x | 18.4 ms | | sort :desc | 9.54 | 54.30 | 5.69x | 18.4 ms | | uniq | 4.08 | 78.11 | 19.14x | 12.8 ms | | frequencies | 2.90 | 12.03 | 4.15x | 83.1 ms | | reverse | 893.89 | 877.78 | =Enum | 1.14 ms | | dedup | 131.75 | 131.31 | =Enum | 7.62 ms | | sum | 614.94 | 615.51 | =Enum | 1.62 ms | |…
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> | Function | Enum ips | FEnum ips | Speedup | Avg time | |---|---|---|---|---| | sort | 9.61 | 89.68 | 9.33x | 11.2 ms | | sort :desc | 9.54 | 90.33 | 9.47x | 11.1 ms | | reverse | 893.89 | 2,432.77 | 2.72x | 0.41 ms | | dedup | 131.75 | 391.13 | 2.97x | 2.56 ms | | uniq | 4.08 | 158.62 | 38.88x | 6.30 ms | | sum | 614.94 | 11,291.10 | 18.36x | 0.089 ms | | min | 628.59 | 6,581.04 | 10.47x | 0.152…
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> | sort + uniq + sum | 2.87 | 36.43 | 12.70x | 348.8 ms | 27.5 ms |
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> **For list input**, only these four go through a NIF:
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

> - **Integer lists only** (`i64`). Float support may come later.
>
> — [github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7…](https://github.com/PJUllrich/f_enum/blob/c38226c36d0b6cd50428b03c966430afb7f8db4c/README.md)

</details>
