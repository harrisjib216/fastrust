# parallel_task

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Small work-stealing parallel-iterator crate that runs within a few percent of Rayon on uneven micro-jobs; a lighter alternative, not a faster one.

| | |
|---|---|
| **Beats** | Rayon's par_iter (and sequential iteration) |
| **Claimed result** | Owned items: 47.701 ms vs Rayon 49.129 ms and sequential 321.38 ms; borrowed (&iter): 46.503 ms vs Rayon 43.536 ms and sequential 321.65 ms |
| **Workload** | Parallel map over micro-jobs, 90% taking 50-500 µs and 10% 500-1000 µs |
| **Metric** | time |
| **Toolchain** | Criterion |
| **Last commit** | 2025-10-27 |
| **Platforms** | portable |
| **Install** | cargo add parallel_task |
| **Links** | [repository](https://github.com/jravz/parallel_tasker) · [documentation](https://docs.rs/parallel_task) · [benchmark](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md) |

## Verdict

It claims parity, not a win, and its own run mostly shows that: 47.701 ms vs Rayon's 49.129 ms over owned items, both about 6.7x faster than sequential. Over borrowed items Rayon was faster, 43.536 vs 46.503 ms, which is about 7% and slightly outside the README's 'within ~5%'.

**Why tier C:** First-party Criterion output pasted in the README with the workload described and the bench in the repository, but no hardware, core count, compiler or date.

## Use it when

- You want Rayon-like parallel map over uneven jobs with a smaller dependency

## Skip it when

- You already use Rayon: it was as fast or faster and is far more widely tested
- You need parallel sort, join or scoped parallelism beyond map/for_each

## How it is fast

Each worker owns a queue that only it and one controller can access; the controller redistributes remaining tasks once the main queue drains, using atomics rather than locks.

## What it costs

- Much narrower API and user base than Rayon

## Problems with the evidence

- No hardware or core count is given, so the 6.7x over sequential can't be put in context
- One synthetic workload

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks show that it performs within ~5% of Rayon for mid to large workloads, such as Monte Carlo simulations with 100,000 iterations, while maintaining a simple scheduling logic.
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> The create_micro_jobs function creates a distribution where 90% of jobs run 50-500 microseconds and 10% run 500-1000 microseconds.
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> Normal (owned)          time:   [321.10 ms 321.38 ms 321.75 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> Rayon (owned)           time:   [47.934 ms 49.129 ms 50.438 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> PT (owned)              time:   [47.055 ms 47.701 ms 48.436 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> Normal (&iter)          time:   [321.21 ms 321.65 ms 322.21 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> Rayon (&iter)           time:   [43.297 ms 43.536 ms 43.788 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

> PT (&iter)              time:   [45.483 ms 46.503 ms 47.860 ms]
>
> — [github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f0…](https://github.com/jravz/parallel_tasker/blob/dae871b0ce42185a5a204dfb1b6f07bd1e92ba6d/README.md)

</details>
