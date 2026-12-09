# heca

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Hebrew calendar CLI that listed 17,000 years of holidays 1.2-1.6x faster than hebcal on one core.

| | |
|---|---|
| **Beats** | hebcal (the C command-line Hebrew calendar) |
| **Claimed result** | 17,000 years from 3766: heca regular output 0.826 s (sorted) and 0.631 s (--no-sort) on 1 core, 0.474 s on 4 cores; JSON 1.268 s on 1 core; hebcal 1.012 s |
| **Workload** | Print Hebrew calendar holidays for 17,000 years starting in year 3766, pinned to one or four cores with taskset |
| **Metric** | time (hyperfine mean) |
| **OS** | Linux |
| **Toolchain** | cargo build --release |
| **Measured** | 2020-01 |
| **Last commit** | 2020-04-12 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo install heca |
| **Links** | [repository](https://github.com/heca-project/heca) · [documentation](https://docs.rs/crate/heca) · [benchmark](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md) |

## Verdict

Listing 17,000 years of holidays on one core, heca took 0.826 s sorted and 0.631 s unsorted against 1.012 s for hebcal (1.2x and 1.6x, derived from page data), and 0.474 s with four cores; with JSON output on one core it was slower than hebcal (1.268 s). The author calls the runs 'totally not scientific', heca lists a different set of events than hebcal's default output, and the table mixes seconds and milliseconds in its Min and Max columns. The project has had no commits since 2020.

**Why tier C:** First-party hyperfine table with the script in the repository; hardware and hebcal version aren't stated.

## Use it when

- You generate holiday lists for very long ranges and want JSON output

## Skip it when

- You need hebcal's full feature set (zmanim, candle lighting) or a maintained tool; hebcal itself has moved to Go

## How it is fast

It computes each year's holidays independently and spreads years across threads with rayon, with an option to skip sorting the output; hebcal walks the calendar on one thread.

## What it costs

- Fewer features than hebcal

## Problems with the evidence

- Output sets differ between the two commands
- JSON output on one core was slower than hebcal
- Units in the Min/Max columns are inconsistent
- Hardware and hebcal version not stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> In my _totally not scientific benchmarks_:
>
> — [github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d2987…](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md)

> | `taskset -ac 0-3 /tmp/heca/release/heca --print=regular list 3766 --years 17000 --show yom-tov,minor-holidays,chol,special-parshas --no-sort` | 0.474 | 0.471 | 0.483 | 1.00 |
>
> — [github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d2987…](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md)

> | `taskset -ac 1 /tmp/heca/release/heca --print=regular list 3766 --years 17000 --show yom-tov,minor-holidays,chol,special-parshas --no-sort` | 0.631 | 0.627 | 0.637 | 1.33 ± 0.01 | | `taskset -ac 1 /tmp/heca/release/heca --print=regular list 3766 --years 17000 --show yom-tov,minor-holidays,chol,special-parshas` | 0.826 | 0.820 | 0.839 | 1.48 |
>
> — [github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d2987…](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md)

> | `taskset -ac 1 /tmp/heca/release/heca --print=json list 3766 --years 17000 --show yom-tov,minor-holidays,chol,special-parshas` | 1.268 | 1260.8 | 1276.0 | 1.27 ± 0.01 |
>
> — [github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d2987…](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md)

> | `taskset -ac 1 hebcal 3766 --years 17000` | 1.012 | 1.008 | 1.030 | 1.00 |
>
> — [github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d2987…](https://github.com/heca-project/heca/blob/08a284e0e762664d1b46effc6d65d29876dd89f4/README.md)

</details>
