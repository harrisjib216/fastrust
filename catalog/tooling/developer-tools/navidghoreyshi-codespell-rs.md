# codespell-rs (spell checker for code, against Python codespell)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-2.0-only` · 🟢 active

> Rust port of codespell with byte-identical findings; 7x-9x faster on real source trees and 9x-20x faster to start than the Python tool.

| | |
|---|---|
| **Beats** | codespell 2.4.3 on Python 3.12, the common misspelling checker for source trees |
| **Claimed result** | hyperfine on an Intel Core i7-4500U, codespell 2.4.3 vs codespell-rs: Linux 6.12 tree (86,618 files) 3m 08.9s vs 20.44 s (9.24×); with -w 4m 03.2s vs 27.65 s (8.80×); option-heavy run 3m 21.3s vs 29.57 s (6.81×); codespell repository 409 ms vs 58 ms (7.04×); one small file 155 ms vs 8 ms (19.86×); --version 55 ms vs 6 ms (9.18×); 50 MB on stdin 24.93 s vs 4.45 s (5.61×) |
| **Workload** | Checking the Linux 6.12 source tree, the codespell repository, one small file and 50 MB piped on stdin, with default and option-heavy command lines and in write (-w) mode |
| **Metric** | wall time (hyperfine mean of 2-10 runs), peak RSS |
| **Hardware** | Intel Core i7-4500U @ 1.80GHz, 4 CPUs, 15 GiB |
| **OS** | Linux 7.0 (x86_64) |
| **Toolchain** | rustc 1.100.1, release profile at the time with overflow checks and debug assertions; codespell 2.4.3 on Python 3.12.10; hyperfine 1.19.0 |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Static Linux musl binary and cargo install on any Rust target |
| **Install** | cargo install codespell-rs |
| **Links** | [repository](https://github.com/NavidGhoreyshi/codespell-rs) · [documentation](https://docs.rs/codespell-rs) · [benchmark](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/BENCHMARKS.md) |

## Verdict

On a 4-core laptop, the port with byte-identical output scanned the Linux 6.12 tree 9.24x faster than codespell and the codespell repository 7.04x faster, with start-up 9x-20x faster; its own caveats show the smallest gains (5.6x-6.8x) on option-heavy and stdin runs. The Rust side was even measured with overflow checks and debug assertions still on.

**Why tier A:** First-party, but scripts/bench.sh and the raw hyperfine JSON are in the repository, tables are generated from them, and the CPU, kernel, Python, codespell, hyperfine and rustc versions and pinned corpora are recorded.

## Use it when

- You run codespell in CI or pre-commit and want identical results faster
- You check large trees such as a kernel or monorepo

## Skip it when

- You already use typos, a separate Rust spell checker with its own dictionaries and output format
- Your runs are dominated by many -L words and --ignore-regex options, where the gain is smallest

## How it is fast

The dictionaries are compiled into the binary instead of loaded and parsed at every start-up, words are matched without Python's per-line regex and dictionary overhead, and large files are streamed. Start-up drops from about 155 ms to 8 ms, and per-line work runs as compiled code.

## What it costs

- GPL-2.0-only, like codespell
- Must track codespell's dictionary releases to stay identical

## Problems with the evidence

- One old 4-core laptop CPU (i7-4500U, 2013)
- The Rust numbers were recorded with overflow checks and debug assertions on; the author's own A/B reruns of the shipped profile ranged from 1.10x to 1.31x faster again
- Memory can exceed the Python tool on dense -w runs (232.1 MiB vs 187.3 MiB on one fixture)
- Version 0.2 of a port first published to crates.io in December 2026

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | scenario | codespell 2.4.3 | codespell-rs | speedup | |---|---|---|---| | Startup: `--version` | 55 ms ± 9 ms (10 runs) | 6 ms ± 2 ms (10 runs) | **9.18×** | | Startup: one small file | 155 ms ± 9 ms (10 runs) | 8 ms ± 1 ms (10 runs) | **19.86×** | | Medium repo: the codespell tree | 409 ms ± 18 ms (10 runs) | 58 ms ± 4 ms (10 runs) | **7.04×** | | Large repo: Linux 6.12 (86,618 files) | 3m 08.9…
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/README.md)

> **Honest caveats.** The port is *not* faster in every scenario: the option-heavy and stdin runs gain the least (5.6-6.8x)
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/README.md)

> cpu: model name	: Intel(R) Core(TM) i7-4500U CPU @ 1.80GHz
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/BENCHMARKS.md)

> rustc: rustc 1.100.1 (20ddd0171 2026-11-25)
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/BENCHMARKS.md)

> > **Profile note.** The AFTER figures were recorded with the old `release` > profile, which still had overflow checks and debug assertions
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/BENCHMARKS.md)

> note: BEFORE and AFTER were both re-measured on 2026-12-01
>
> — [github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4…](https://github.com/NavidGhoreyshi/codespell-rs/blob/f48493a4b754e96f3a12ae4b3a644a78645b8d55/bench-results/after-provenance.txt)

</details>
