# grip-grab (gg, recursive regex search, against ripgrep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> ripgrep-like search that beats rg 1.2-2.2x on small repos on an 8-core Mac, mostly by using 4 threads instead of all cores.

| | |
|---|---|
| **Beats** | ripgrep (rg) with its default settings on the same pattern and directory, plus GNU grep -r |
| **Claimed result** | M3 MacBook Pro: curl regex 18.5 ms vs rg 37.0 ms (2.00 ± 0.26 times faster); curl plaintext 22.3 ms vs 49.7 ms (2.23 ± 0.16); tokio regex 7.4 ms vs 8.8 ms (1.19 ± 0.15); neovim regex 19.0 ms vs 36.0 ms (1.89 ± 0.29) |
| **Workload** | Recursive regex and plain-text searches over checkouts of curl (~0.5M lines), tokio (~160k lines) and neovim (~1.3M lines) |
| **Metric** | wall time per command (hyperfine mean) |
| **Hardware** | M3 MacBook Pro, 16 GB RAM, 8 logical CPUs |
| **OS** | macOS |
| **Last commit** | 2024-11-09 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install grip-grab |
| **Links** | [repository](https://github.com/alexpasmantier/grip-grab) · [documentation](https://docs.rs/crate/grip-grab) · [benchmark](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md) |

## Verdict

On an 8-logical-CPU M3 MacBook Pro, gg beat rg by 1.19-2.23x on curl, tokio and neovim checkouts (e.g. curl regex 18.5 ms vs 37.0 ms), but every run is a 7-50 ms whole-process timing, and the README itself credits the gap to gg's 'default thread heuristic': gg defaults to 4 threads while rg uses every core, and rg's system time (200-298 ms vs 48-54 ms) shows that oversubscription, not search speed, is what separates them. The author also says rg 'will typically be faster out of the box on larger corpora' and on machines with more CPUs. The last commit is from November 2024.

**Why tier C:** First-party hyperfine runs with the exact commands and corpora named; machine stated, but no tool versions and no runs on other hardware are tabulated.

## Use it when

- Interactive searches of small to medium repositories on laptops with mixed performance/efficiency cores

## Skip it when

- Large corpora such as the Linux kernel or many-core machines, where the author says rg is faster
- You need ripgrep's full flag set; rg -j4 gives the same thread setting

## How it is fast

Built on ripgrep's own grep and ignore crates; the main difference is a fixed default of 4 search threads, which avoids rg's thread start-up and contention on short runs.

## What it costs

- Fewer options than ripgrep

## Problems with the evidence

- The gain is a thread-count default, reproducible with rg -j
- All timings are under 70 ms, so process start and thread spawn dominate
- No tool versions or benchmark date stated

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> With default settings for both tools, `gg` will typically be faster than `rg` on small to moderatly sized codebases (<= a couple milion lines) running on everyday machines because of its default thread heuristic. `rg` will typically be faster out of the box on larger corpora (think a checkout of the linux kernel) and machines with more logical cpus.
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> The following benchmarks were run on an M3 Macbook Pro with 16GB of RAM and 8 logical CPUs.
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Benchmark 1: gg '[A-Z]+_NOBODY' .   Time (mean ± σ):      18.5 ms ±   0.7 ms    [User: 10.5 ms, System: 47.9 ms]
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Benchmark 2: rg '[A-Z]+_NOBODY' .   Time (mean ± σ):      37.0 ms ±   4.6 ms    [User: 15.1 ms, System: 201.0 ms]
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> 2.00 ± 0.26 times faster than rg '[A-Z]+_NOBODY' .
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Benchmark 1: gg 'test'   Time (mean ± σ):      22.3 ms ±   1.1 ms    [User: 16.5 ms, System: 51.0 ms]
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Benchmark 2: rg 'test'   Time (mean ± σ):      49.7 ms ±   2.7 ms    [User: 23.4 ms, System: 298.3 ms]
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> 2.23 ± 0.16 times faster than rg 'test'
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Time (mean ± σ):       7.4 ms ±   0.7 ms
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Time (mean ± σ):       8.8 ms ±   0.8 ms
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> 1.19 ± 0.15 times faster than rg 'in<\w, W>'
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Time (mean ± σ):      19.0 ms ±   1.2 ms
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> Time (mean ± σ):      36.0 ms ±   4.9 ms
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> 1.89 ± 0.29 times faster than rg '[a-z]+_buf\b'
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/README.md)

> #[clap(short = 'T', long, default_value_t = 4)]
>
> — [github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3…](https://github.com/alexpasmantier/grip-grab/blob/831a5646dd030785b6ea32c1c3ceb0f33b989779/src/cli.rs)

</details>
