# rrubocop (Ruby linter, against RuboCop)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Rust reimplementation of RuboCop with the same CLI, configuration and offenses; 6x-22x faster in wall time than single-process RuboCop on Rails codebases, about 2x-3x in CPU time.

| | |
|---|---|
| **Beats** | RuboCop 1.79-1.90 run with bundle exec --cache false and without its --parallel option |
| **Claimed result** | rails/rails main, RuboCop 1.79.2: 67.254 s vs 5.668 s wall (≈12×), RuboCop user time 66.9s against 20.2s of rrubocop CPU; private Rails app (~3.8k files): 2:36.64 vs 7.005 s (≈22×), 155s vs 71s CPU; activerecord 29.611s vs 2.780s (≈10.7×); activesupport 11.566s vs 1.872s (≈6.2×); fresh rails new app 0.722s vs 0.593s. CPU-time ratios of 3.3x and 2.2x (derived from page data) |
| **Workload** | Cold lint (--cache false) of rails/rails main, Active Support and Active Record at main and v8.1.3.1, a private Rails codebase, and a generated rails new app, with offense-set parity checked |
| **Metric** | wall-clock time (one or two runs), CPU time |
| **Hardware** | Unnamed host, 4 cores (rails/rails runs) |
| **Toolchain** | rustc version and build flags not stated; RuboCop 1.79.2 and 1.90.0 via bundle exec |
| **Last commit** | 2026-12-08 |
| **Platforms** | Native binary built with cargo (MSRV 1.88); complex ERB configuration still needs Ruby |
| **Install** | cargo install rrubocop |
| **Links** | [repository](https://github.com/adrianov/rrubocop) · [documentation](https://docs.rs/rrubocop) · [benchmark](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md) |

## Verdict

Cold lints of rails/rails were 12x faster in wall time (67.254 s vs 5.668 s) and a private 3.8k-file app 22x faster, but RuboCop ran on one core while rrubocop used every core; by the README's own CPU times rrubocop needed 3.3x and 2.2x less CPU, and on a fresh rails new app it was only 1.2x faster. Comparing with RuboCop's own parallel mode would be the fair test.

**Why tier C:** First-party hand-timed runs with versions and file counts stated, but only 'same host (4 cores)' for hardware, two runs averaged at most, no published benchmark script, and the large-app run's ~1040% CPU does not fit a 4-core host.

## Use it when

- Large Rails codebases where cold RuboCop runs in CI take minutes
- Editor or pre-commit linting where you want RuboCop's output without a Ruby environment

## Skip it when

- Small apps: on a fresh rails new app it was 0.722 s vs 0.593 s
- You depend on RuboCop extensions or custom cops it does not implement, or on complex ERB configs that still need Ruby

## How it is fast

Cops run as compiled Rust over a native Ruby parse, with no Ruby VM start-up or gem loading, and files are linted in parallel across all cores. Most of the wall-clock gap on big trees is that parallelism: RuboCop was run in a single process.

## What it costs

- A reimplementation that must track RuboCop's cops and defaults
- GPL-3.0-or-later license

## Problems with the evidence

- RuboCop was not run with --parallel; the per-CPU-time advantage is 2.2x-3.3x
- The large-app row reports ~1040% CPU on what the next section calls a 4-core host; the hosts may differ
- rails/rails counts differ (3543 files linted by RuboCop, 3446 by rrubocop)
- At most two runs per measurement and no benchmark script in the repository
- The headline '10x' sits between the measured 6x and 22x and is not tied to one run

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **10x faster RuboCop drop-in**
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> Cold lint (cache off) on a large Rails codebase (~3.8k Ruby files), same host:
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> | `bundle exec rubocop --cache false` | **2m 37s** (`2:36.64`) | 0 offenses | ~99% CPU (mostly single-core) | | `rrubocop --cache false` | **7.0s** (`7.005`) | 0 offenses | ~1040% CPU (parallel) |
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> rrubocop is ≈ **22×** faster wall clock than RuboCop (`156.6s / 7.0s`) on the same clean result. RuboCop user time was 155s; rrubocop used 71s of CPU across cores.
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> Cold lint (cache off) on [rails/rails](https://github.com/rails/rails) (`main`, RuboCop 1.79.2 via `bundle exec`), same host (4 cores), both clean (0 offenses).
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> | `bundle exec rubocop --cache false` | **1m 7s** (`67.254`) | ~99% CPU (mostly single-core); 3543 files | | `rrubocop --cache false` | **5.7s** (`5.668`) | ~357% CPU (parallel); 3446 files |
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> ≈ **12×** faster wall clock (`67.254s / 5.668s`). RuboCop user time was 66.9s; rrubocop used 20.2s of CPU across cores.
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> | `activesupport` (rails `main`) | 11.566s (531 files) | 1.872s | ≈6.2× | | `activerecord` (rails `main`) | 29.611s (1162 files) | 2.780s | ≈10.7× |
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

> | `bundle exec rubocop --cache false` | **0.722s** | | `rrubocop --cache false` | **0.593s** |
>
> — [github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dc…](https://github.com/adrianov/rrubocop/blob/465ddfefaf4d427315ddb59bbd26785dcb134f34/README.md)

</details>
