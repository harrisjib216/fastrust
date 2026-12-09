# uroman-rs (universal romanizer, against uroman.py)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust reimplementation of the uroman romanizer whose 188x over Python is start-up time on a 32-line file; no throughput figure is published.

| | |
|---|---|
| **Beats** | uroman.py 1.3.1.1, the original Python universal romanizer |
| **Claimed result** | multi-script.txt (32 lines): uroman-rs 7.5 ms vs uroman.py 1407 ms (188x faster), start-up dominated; one line 0.87 ms vs 1.34 s |
| **Workload** | Romanizing the 32-line multi-script.txt test file from the original repository, end to end as a process |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | Intel Core i7-14700 |
| **OS** | Ubuntu 26.04 |
| **Toolchain** | uroman.py 1.3.1.1 via uv run |
| **Last commit** | 2026-11-15 |
| **Platforms** | Any Rust target; CLI and library |
| **Install** | cargo install uroman (or cargo add uroman) |
| **Links** | [repository](https://github.com/stellanomia/uroman-rs) · [documentation](https://docs.rs/uroman) · [benchmark](https://github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b398953f43e9a5/README.md) |

## Verdict

The 188x (7.5 ms vs 1407 ms, hyperfine) is a 32-line file, which the README itself says is dominated by start-up: uroman.py parses its dictionaries on every run while uroman-rs loads a precompiled archive. The author publishes no sustained-throughput number, noting the ratio on large inputs is smaller and corpus-dependent. Output is byte-identical on the test file.

**Why tier C:** First-party hyperfine run with CPU, OS and the Python version stated, but only a start-up-dominated input is measured and no rustc version is given.

## Use it when

- Romanizing many small inputs as separate process invocations, where start-up dominates

## Skip it when

- Long-running batch jobs where uroman.py's start-up is amortised; measure first

## How it is fast

Dictionaries are deserialized from a precompiled rkyv archive instead of being parsed from text on every start, and the native binary avoids Python interpreter start-up; --use-parallel spreads lines across cores.

## What it costs

- Ships a precompiled dictionary archive

## Problems with the evidence

- The headline ratio is mostly start-up
- Deliberate differences from the original in two edge cases

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> - Test File: `multi-script.txt` from the original `uroman` repository (32 lines). - Environment: Intel Core i7-14700, Ubuntu 26.04, `uroman.py` 1.3.1.1 via `uv run`.
>
> — [github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b39…](https://github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b398953f43e9a5/README.md)

> | `uroman-rs`                | 7.5 ms ± 1.1 ms  | 188x faster | | `uroman.py` (via `uv run`) | 1407 ms ± 9 ms   | Baseline    |
>
> — [github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b39…](https://github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b398953f43e9a5/README.md)

> On a file this size the figure is dominated by start-up, which is where the gap is widest: romanizing a single line takes `uroman-rs` 0.87 ms against 1.34 s for `uroman.py`, because the dictionaries are read from a precompiled archive rather than parsed on every run.
>
> — [github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b39…](https://github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b398953f43e9a5/README.md)

> For sustained throughput on large inputs the ratio is smaller and depends on the corpus, so no single number is quoted here.
>
> — [github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b39…](https://github.com/stellanomia/uroman-rs/blob/90924d53ab665fed7fcc4c7e98b398953f43e9a5/README.md)

</details>
