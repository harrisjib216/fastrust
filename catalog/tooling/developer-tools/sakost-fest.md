# fest (mutation testing for Python, Rust core on ruff's parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (CLI with a pytest plugin)` · `MIT OR Apache-2.0` · 🟢 active

> Rust mutation tester for Python; its ~25x over cosmic-ray comes from 24 parallel workers and coverage-guided test selection against a sequential baseline.

| | |
|---|---|
| **Beats** | cosmic-ray 8.4.4 with its local (sequential) distributor |
| **Claimed result** | 17.4 vs 0.7 mutants/s (~25x); full run 4 min 6 sec for fest vs ~366 min estimated for cosmic-ray, on 4,290 vs 15,356 mutants. Per tested mutant per worker, about 0.47/s for fest vs 0.7/s (derived from page data) |
| **Workload** | Mutation testing python-ecdsa (~17,800 source lines, 1,477 tests) with pytest |
| **Metric** | Mutants per second and wall time |
| **Hardware** | Intel Core i9-14900KF (32 logical cores), 64 GB DDR5 |
| **OS** | Linux 6.19.5 (NixOS) |
| **Toolchain** | Rust 1.93.1, Python 3.13.11, fest 0.1.0, cosmic-ray 8.4.4 |
| **Measured** | 2026-03-06 |
| **Last commit** | 2026-09-20 |
| **Platforms** | Python 3.9+ projects; built with Rust 1.93+ |
| **Install** | pip install fest-mutate |
| **Links** | [repository](https://github.com/sakost/fest) · [documentation](https://pypi.org/project/fest-mutate/) · [benchmark](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md) |

## Verdict

The ~25x is throughput, 17.4 against 0.7 mutants/s, but the two runs do different work. fest used 24 parallel workers and coverage-guided test selection, while cosmic-ray ran one mutant at a time with the full suite; cosmic-ray generated 15,356 mutants to fest's 4,290 and its 6-hour total is extrapolated from a 10-minute, 420-mutant sample. The 17.4/s also counts the 1,383 mutants fest skipped for lack of coverage: tested mutants come to about 11.4/s, or about 0.47/s per worker, below cosmic-ray's single-process 0.7/s (derived from page data). The gain is real for wall time on a big machine, but it comes from parallelism and test selection, not from Rust.

**Why tier A:** First-party, with exact versions, commits, commands, CPU, OS, Python and Rust versions; cosmic-ray's total is extrapolated.

## Use it when

- You want mutation testing on a Python project with per-test coverage data and many CPU cores

## Skip it when

- Your code uses `from module import func` patterns that the in-process plugin cannot patch (the slower subprocess backend is sequential)

## How it is fast

Mutants are generated from ruff's Python parser, run in parallel across a pool of long-lived pytest workers that patch modules in-process, and each mutant runs only the tests whose coverage context touches the mutated line.

## What it costs

- Fewer, coarser mutation operators than cosmic-ray
- Needs a pytest-cov run with per-test contexts first

## Problems with the evidence

- cosmic-ray was run sequentially and extrapolated from 420 of 15,356 mutants
- Mutant counts and operator sets differ (14 vs 213 operators), so kill rates are not comparable
- Throughput includes 1,383 untested mutants with no coverage

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> **~25× faster** than [cosmic-ray](https://github.com/sixty-north/cosmic-ray) on real-world projects
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/README.md)

> | **Throughput** | 17.4 mut/s | 0.7 mut/s | **~25x faster** |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **Mutant count** | 4,290 | 15,356 | CR generates ~3.6x more mutants (213 operators vs 14) |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | Mutants tested | 2,803 (1,383 had no coverage) |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **Wall time** | **4 min 6 sec** |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **Wall time (10 min sample)** | **10 min → ~366 min estimated total** |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> ### fest (plugin backend, 24 workers)
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> cosmic-ray's `local` distributor runs mutants sequentially.
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> fest only runs tests that cover the    mutated line, typically a small subset. cosmic-ray runs the full test suite    for every mutant.
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **CPU** | Intel Core i9-14900KF (32 logical cores) |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **OS** | Linux 6.19.5 (NixOS) |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **Python** | 3.13.11 |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

> | **Rust** | 1.93.1 |
>
> — [github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c…](https://github.com/sakost/fest/blob/680707ab33656931a378d21e8ea4fc1c928e67c5/docs/benchmark-2026-03-06.md)

</details>
